# 企业办公网络规划设计

为拥有 **1000 台 PC** 的中大型企业设计的一套完整办公网络方案，覆盖总部 7 个部门与 3 个跨省分公司的安全互联。本仓库是西华大学"数据通信与网络课程设计"作品的整理版。

## 项目简介

- **规模**：总部 1000 台 PC、7 个部门（行政、财务、研发、销售、人事、市场、运维 IT），3 个跨省分公司
- **需求**：部门间 VLAN 逻辑隔离与访问控制、总部与分公司安全互联、内外部服务分区部署、全网上网
- **预算**：全部主动网络设备、服务器、线缆约 **85 万元**（不含施工费），单台 PC 摊薄约 850 元

## 技术架构

经典三层网络架构（核心层 / 汇聚层 / 接入层），综合运用：

| 技术 | 作用 |
|---|---|
| VLAN (802.1Q) | 7 个部门独立广播域，逻辑隔离 |
| 三层交换 + SVI | VLAN 间受控路由（Catalyst 3560，硬件级转发） |
| IPSec VPN (IKEv1) | 总部与 3 个分公司加密隧道互联，替代 MPLS 专线 |
| DMZ + 防火墙 | 外部 Web/FTP/邮件服务器三区隔离，OA 部署内网 |
| NAT/PAT | 内网共享公网 IP 上网，隐藏内网拓扑 |
| ACL | 部门间精细化访问控制 |
| 双线接入 | 电信 + 联通双运营商，出口可用性提升至 99.97% |

## 设计要点

- 对比了**三层架构、扁平化两层、SDN** 三种方案，从技术成熟度、TCO、运维能力三维度论证三层架构的适用性
- 可行性分析覆盖技术、经济、安全三个维度，引用行业数据支撑
- 纵深防御体系：边界（防火墙+IDS/IPS+DMZ）、内网（VLAN+ACL+DHCP Snooping）、广域网（IPSec 加密隧道）

## 目录结构

```
enterprise-network-design/
├── enterprise-network.pkt   # Cisco Packet Tracer 完整拓扑（可打开复现）
├── docs/
│   └── design-doc.md        # 完整设计说明书（含 VLAN/IP 规划、设备配置、工程预算）
└── README.md
```

## 如何复现

1. 安装 [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer)
2. 用 Packet Tracer 打开 `enterprise-network.pkt`
3. 即可查看完整拓扑与各设备配置

## 技术栈

Cisco Packet Tracer · VLAN · 三层交换 · IPSec VPN · DMZ · NAT/PAT · ACL

## 许可

[MIT](LICENSE) © 2026 席浩田

> 本仓库为课程设计作品的整理与开源分享，用于学习交流。
