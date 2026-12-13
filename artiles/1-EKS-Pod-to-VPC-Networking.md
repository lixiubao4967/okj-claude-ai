EKS 如何把 Kubernetes 的 Pod 网络映射到 AWS VPC 网络。

它和普通 Kubernetes 集群有一个很大的区别：

在 EKS 默认网络模式下，Pod 不只是 Kubernetes 内部的一个虚拟地址，它通常会直接获得 AWS VPC 子网中的真实私有 IPv4 地址。

所以，EKS 的网络容量问题，本质上经常不是 CPU 或内存不够，而是：Subnet 里已经没有足够的 IP 可以分配给 Pod 了。

一、先理解 VPC CNI：Pod 的 IP 到底从哪里来？
EKS 默认使用 AWS VPC CNI 插件（Amazon VPC Container Network Interface）。

它负责把 Kubernetes Pod 网络接入 AWS VPC。

假设你的 EKS 架构如下：
VPC：10.54.0.0/16
Private Subnet：10.54.32.0/19
EC2 Worker Node：10.54.32.10

Node 的主网卡 ENI

Pod A
10.54.32.21
VPC 私有 IP


Pod B
10.54.32.22
VPC 私有 IP


Pod C
10.54.32.23
VPC 私有 IP


Pod D
10.54.32.24
VPC 私有 IP



示意图：Pod IP 与 Node IP 都来自 VPC 地址空间；实际 IP 分配由 CNI 和 ENI 配置决定。



1. 普通 Kubernetes 和 EKS 的区别
在很多自建 Kubernetes 集群中：
- Node 有自己的物理网络 IP。
- Pod 使用独立的 Pod CIDR。
- CNI 负责在 Node 之间建立 Pod 网络。
例如：
类型	IP
Node	192.168.1.10
Pod A	10.244.1.2
Pod B	10.244.1.3

Pod IP 可能并不是 VPC 子网中的地址。

但 EKS 默认 VPC CNI 不一样：
类型	IP
Node	10.54.32.10
Pod A	10.54.32.21
Pod B	10.54.32.22

Pod 直接使用 VPC 子网中的 IP。

因此，VPC 内其他资源，例如 EC2、RDS、ALB 所在的网络，都可以通过 VPC 路由与这些 Pod IP 通信。
2. VPC CNI 是如何分配 IP 的？
这里有一个关键角色：ENI。

ENI（Elastic Network Interface）是 AWS EC2 的弹性网络接口。

一个 EC2 Node 可以挂载多个 ENI，每个 ENI 可以拥有多个私有 IP。

VPC CNI 会从 ENI 上可用的 IP 地址中，为 Pod 分配 IP。

大致过程：
1. Node 启动。
2. VPC CNI 在 Node 上运行。
3. CNI 检查当前 ENI 和 IP 的可用情况。
4. IP 不够时，尝试向 EC2 请求新的 ENI 或 IP。
5. Pod 创建时，CNI 将可用 IP 分配给 Pod。
所以，Pod 能跑多少，不只是由 Node 的 CPU 和内存决定，还受到 ENI、IP 地址、实例类型等限制。
二、为什么 Pod 数量会受到 ENI 限制？
先看你在 AWS 上创建的 EC2 Node。

假设使用一台 m5.large，它的网络能力不是无限的：
- 最多可以挂载一定数量的 ENI。
- 每个 ENI 可以分配一定数量的私有 IP。
- Pod 需要占用这些可分配的 IP。
举个简化例子：
一台 EC2 Node
ENI 0（主网卡）
Node IP
Pod IP
Pod IP
Pod IP


ENI 1（辅助网卡）
Pod IP 1
Pod IP 2
Pod IP 3
Pod IP 4
Pod IP 5


ENI 2（辅助网卡）
Pod IP 6
Pod IP 7
Pod IP 8
Pod IP 9
Pod IP 10


仅用于理解 ENI 与 IP 的关系，实际数量取决于实例类型、CNI 模式及配置。

因此，Pod 数量受到两个方面的限制：
1. EC2 实例的 ENI / IP 上限：单个 Node 能获得多少网络地址。
2. Subnet 的可用 IP 数量：整个子网还能不能拿出足够的 IP。
这也解释了为什么增加 Node 有时能缓解单节点 Pod 密度问题，却可能让整个 Subnet 的 IP 更快耗尽。

AWS VPC CNI 实际上还会提前维护一部分空闲 IP（Warm Pool），避免每次创建 Pod 都要等待申请网络资源。
Amazon EKS+1

三、前缀委派（Prefix Delegation）：提高单个 Node 的 Pod 密度
这是第一个重点。
1. 传统模式：一个槽位一个 IP
传统 Secondary IP 模式下，ENI 上的每个 IP 槽位通常分配一个 IP。

例如：
ENI 1
├── 10.54.32.21
├── 10.54.32.22
├── 10.54.32.23
├── 10.54.32.24
└── ...


每个地址可以供一个 Pod 使用。

问题是：ENI 的 IP 槽位数量有上限。
2. Prefix Delegation：一个槽位分配一个 /28
前缀委派改变了分配方式：

以前 ENI 获得一个个 IP，现在可以让 ENI 获得一个 /28 网段前缀。

例如：
ENI 1
└── 10.54.32.16/28
    ├── 10.54.32.17
    ├── 10.54.32.18
    ├── 10.54.32.19
    ├── ...
    └── 10.54.32.30


一个 /28 一共包含：
\[
2^{32-28}=16
\]

也就是 16 个 IPv4 地址。

CNI 可以从这个前缀中给 Pod 分配 IP。
两种分配方式的区别
传统模式
1
每个 IP 槽位对应一个 IP


Prefix 模式
16
每个前缀槽位对应 16 个 IP



这是分配单位的对比，不代表每台机器的 Pod 数量一定恰好提高 16 倍。

启用方式的核心配置是：
ENABLE_PREFIX_DELEGATION=true


注意两个容易忽略的地方：
- /28 必须从 Subnet 中分配连续的 IP 地址。如果 Subnet 地址碎片化，可能无法分配前缀。
- 即使使用前缀委派，IP 仍然来自 Pod 所在的 Subnet，并没有创造新的 IP 地址空间。
所以它主要解决的是：

ENI 槽位利用率和单 Node Pod 密度问题，而不是整个 VPC 地址空间不足的问题。

AWS 官方建议在启用前缀委派之前检查连续地址块，也可以使用 Subnet CIDR Reservation 为前缀分配预留地址。
Amazon EKS+1

四、Custom Networking + Secondary CIDR：解决整个 VPC 的 IPv4 地址压力
这是第二个重点，也是你原始笔记里最值得理解的地方。

先看问题：

假设你的 EKS VPC：
VPC: 10.54.0.0/16

System Node Subnet:
10.54.0.0/24

Blockchain Node Subnet:
10.54.32.0/19


你的 EKS 运行越来越多的区块链节点，每个节点又运行多个 Pod。

Pod 和 Node 默认都从相应的 Node Subnet 获取 IP。

随着 Pod 增多，原来的 Subnet 可能不够用了。

这时有两种不同的操作：
1. 给 VPC 增加一个 Secondary CIDR
AWS VPC 支持关联多个 CIDR。

例如：
VPC：10.54.0.0/16 + 100.64.0.0/10
Primary CIDR
10.54.0.0/16
Node、RDS、ALB 等


Secondary CIDR
100.64.0.0/10
专门划分 Pod Subnet




新的 Pod Subnet 示例

100.64.0.0/19

示例地址规划；实际需要按 AZ 分配互不重叠的子网。

这里的 100.64.0.0/10 是一个特殊地址范围：
- RFC 6598 定义的 Shared Address Space。
- 常用于运营商级 NAT（CGNAT）。
- 不属于普通 RFC 1918 私有地址段。
- 可以用于 EKS Pod 网络，避免消耗原来的 RFC 1918 地址空间。
2. 但只增加 CIDR 还不够
这是关键！

VPC 增加了 100.64.0.0/10，并不代表 VPC CNI 会自动从这里分配 Pod IP。

默认情况下，VPC CNI 仍然会使用 Node 主 ENI 所在的 Subnet。

你还需要开启：

Custom Networking（自定义网络）

它的作用是：

让 Node 和 Pod 使用不同的 Subnet。

例如：
VPC
│
├── Primary CIDR: 10.54.0.0/16
│   │
│   ├── Node Subnet
│   │   └── EC2 Node
│   │       └── Primary ENI
│   │           └── Node IP: 10.54.32.10
│   │
│   └── RDS Subnet
│       └── RDS IP: 10.54.50.10
│
└── Secondary CIDR: 100.64.0.0/10
    │
    └── Pod Subnet
        └── Secondary ENI
            ├── Pod A: 100.64.0.10
            ├── Pod B: 100.64.0.11
            ├── Pod C: 100.64.0.12
            └── Pod D: 100.64.0.13


注意：
- Node 主 ENI 使用原来的 Node Subnet。
- CNI 创建的辅助 ENI 使用新的 Pod Subnet。
- Pod IP 从辅助 ENI 的地址中分配。
这就是 Custom Networking 的核心价值。
Amazon EKS+1

3. ENIConfig 是什么？
你可能会问：CNI 怎么知道应该去哪个 Subnet 创建辅助 ENI？

答案是通过一个 Kubernetes 自定义资源：ENIConfig。

例如：
apiVersion: crd.k8s.amazonaws.com/v1alpha1
kind: ENIConfig
metadata:
  name: ap-northeast-1a
spec:
  subnet: subnet-pod-az-a
  securityGroups:
    - sg-pod


它告诉 VPC CNI：
- Pod 网络应该使用哪个 Subnet。
- 辅助 ENI 应该关联哪个 Security Group。
每个 AZ 通常需要配置对应的 ENIConfig。

另外还要启用：
AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true


并配置 Node 的 AZ 与 ENIConfig 的对应关系。

如果使用 EKS Managed Add-on 管理 VPC CNI，应该通过 Add-on 配置管理这些参数，而不是直接修改 aws-node DaemonSet，否则 Add-on 更新时可能覆盖你的修改。
Amazon EKS

4. 为什么访问本地机房时，本地看不到 100.64？
这就涉及 SNAT 了。

假设：
- Pod IP：100.64.0.10
- Node IP：10.54.32.10
- 本地机房服务器：192.168.100.20
Pod 访问本地机房服务器时，可以配置 VPC CNI 对 VPC 外目标进行 SNAT。

数据包在 Node 上经过地址转换：
Pod 发起连接
Source：100.64.0.10

Destination：192.168.100.20

Node 执行 SNAT
Source：10.54.32.10

Destination：192.168.100.20

经过 DX / VPN 到本地机房
本地服务器看到的源 IP：10.54.32.10


因此，本地机房不需要知道 100.64.0.0/10 这个 Pod 地址段。

但这里有个前提：需要正确配置 VPC CNI 的 SNAT 行为，例如 AWS_VPC_K8S_CNI_EXTERNALSNAT=false，并保证本地机房能路由回 Node 的地址段。

如果你希望本地机房直接识别每个 Pod 的源 IP，则需要另一套路由和 SNAT 设计，不能直接套用这个方案。

五、IPv6 集群：从根本上缓解 IPv4 地址耗尽
第三个方案是 IPv6。

这和前面两个方案的思路不同。

前面：
- Prefix Delegation：提高 IPv4 地址分配效率。
- Custom Networking：增加可用 IPv4 地址空间。
IPv6 则是直接使用 IPv6 地址。

例如：
Pod A: 2600:1f18:xxxx::1
Pod B: 2600:1f18:xxxx::2
Pod C: 2600:1f18:xxxx::3


IPv6 的地址空间非常大，通常不需要像 IPv4 一样担心 Pod 数量不断增加导致地址耗尽。

EKS IPv6 网络有几个重要特点：
1. 集群创建时选择 IPv6 地址族。
2. VPC 需要配置 IPv6 CIDR。
3. Pod 使用 IPv6 地址。
4. VPC CNI 在 IPv6 模式下使用 /80 前缀委派。
5. 不能把一个已经创建好的 IPv4 集群直接原地切换成 IPv6 集群。
特别注意：IPv6 并不意味着所有 AWS 资源、外部系统都自动支持 IPv6。访问 IPv4-only 的外部系统时，需要设计 IPv4 出口，例如 EKS 支持的 IPv4 egress 方案。
Amazon EKS+1

六、Security Groups for Pods：给特定 Pod 单独绑定安全组
这个功能和你现在的 EKS 架构关系很大。

你之前在 EKS 里应该已经给 Node 配置过 Security Group。

例如：
Node Security Group
├── 允许访问集群 API
├── 允许节点之间通信
├── 允许访问内部服务
└── 允许出站访问


默认情况下，Pod 的网络流量使用 Node ENI 关联的 Security Group。

但假设现在有一个需求：
EKS 里面有 20 个 Pod，只有其中一个 Pod 可以访问 RDS MySQL 的 3306 端口。

如果只使用 Node Security Group，就比较麻烦：

因为同一 Node 上的其他 Pod 默认也使用 Node 的安全组规则。

你很难通过 Node Security Group 精确区分哪个 Pod 可以访问 RDS。
1. Security Groups for Pods 怎么解决？
AWS 提供了一个功能：

Security Groups for Pods

可以让指定 Pod 使用独立的 Security Group。

例如：
EKS Cluster
Worker Node
Node SG：sg-node
Pod A
sg-pod-rds
允许访问 RDS:3306


Pod B
sg-node
没有 RDS 专用访问权限




RDS MySQL

允许 sg-pod-rds 访问 TCP 3306

RDS Security Group 的入站规则引用 Pod SG。


这样：
- Pod A 使用自己的 Security Group。
- Pod B 仍然使用 Node 的 Security Group。
- RDS 只允许 sg-pod-rds 访问 3306。
2. 它是怎么实现的？
这里有个新的 AWS 网络概念：

Branch ENI（分支网络接口）

开启 Pod Security Groups 后，VPC CNI 可以使用 Trunk ENI / Branch ENI 机制，为 Pod 提供独立的网络身份和安全组。

你不需要手动为每个 Pod 创建 ENI，AWS VPC CNI 和相关控制器会负责管理。

配置上主要涉及两个东西：

第一，启用 VPC CNI 的 Pod ENI 功能：
ENABLE_POD_ENI=true


第二，创建 Kubernetes 的 SecurityGroupPolicy 资源，指定哪些 Pod 使用哪个 Security Group。

例如：
apiVersion: vpcresources.k8s.aws/v1beta1
kind: SecurityGroupPolicy
metadata:
  name: rds-access-policy
  namespace: okj-nodes
spec:
  podSelector:
    matchLabels:
      app: database-client
  securityGroups:
    groupIds:
      - sg-xxxxxxxx


它的意思是：

okj-nodes Namespace 中，带有 app: database-client 标签的 Pod 使用指定的 Security Group。

注意：需要支持的 EC2 实例类型和正确的 VPC CNI 配置；并不是所有实例类型都支持 Branch ENI。
Amazon EKS


七、NetworkPolicy：限制 Pod 与 Pod 之间的通信
最后一个概念。

它和 Security Groups for Pods 很容易混淆。

先看一个场景：

你的 EKS 里有三个服务：
Frontend Pod
    |
    v
Backend Pod
    |
    v
Database Pod


你希望：
- Frontend 可以访问 Backend。
- Frontend 不可以直接访问 Database。
- Backend 可以访问 Database。
- 其他 Namespace 的 Pod 不能随便访问 Backend。
这就属于 Kubernetes 的东西：

NetworkPolicy（网络策略）
1. NetworkPolicy 的工作方式
它通过 Kubernetes Label 选择 Pod，再定义允许的 Ingress（入站）和 Egress（出站）流量。

例如：
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
  namespace: okj-nodes
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080


意思是：

只有同一个 Namespace 中，带有 app: frontend 标签的 Pod，才允许访问 Backend 的 8080 端口。

其他不符合规则的入站流量会被拒绝（前提是已经启用 NetworkPolicy 执行机制）。
2. NetworkPolicy 和 Security Group 的区别
对比	NetworkPolicy	Security Groups for Pods
所属体系	Kubernetes	AWS VPC
管理对象	Pod	Pod 网络接口
选择方式	Label / Namespace	SecurityGroupPolicy
规则	Ingress / Egress	Inbound / Outbound
主要用途	控制集群内及其他网络的 Pod 流量	使用 AWS 安全组隔离 Pod 网络
AWS RDS 访问控制	可以限制 Pod 的出站范围	可以让 RDS SG 直接引用 Pod SG

这里纠正一下你原笔记中的一句话：
NetworkPolicy 管 Pod 到 Pod，安全组管 Pod 到 AWS 资源。

这个说法方便记忆，但不够严谨。

实际上：
- NetworkPolicy 可以控制 Pod 到其他 Pod，也可以控制 Pod 到外部 CIDR 的流量。
- Security Group 也不只管 AWS 资源，它是 AWS 网络层的有状态防火墙规则，可以控制符合条件的 Pod 网络接口流量。
另外，EKS 的 VPC CNI 现在已经支持 Kubernetes NetworkPolicy，不需要认为它一定要额外安装 Calico 才能使用。需要启用相应的 CNI Network Policy 功能，并满足版本和节点要求。
Amazon EKS+1


八、把这些知识放回你的 EKS 架构中
我把几个方案按解决的问题重新整理一下：
问题	对应方案	核心作用
单个 Node 的 Pod 密度不够	Prefix Delegation	一个 ENI 槽位分配 /28 前缀
整个 VPC 的 IPv4 不够	Secondary CIDR + Custom Networking	Node 和 Pod 使用不同地址空间
不想继续消耗 IPv4	IPv6 Cluster	Pod 使用 IPv6 地址
某个 Pod 需要单独访问 RDS	Security Groups for Pods	给 Pod 单独绑定 AWS SG
限制 Pod 之间互相访问	NetworkPolicy	按 Pod / Namespace 控制网络流量
