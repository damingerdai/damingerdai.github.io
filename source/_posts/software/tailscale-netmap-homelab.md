---
title: 'Tailscale 子网路由遇到同网段冲突，用 NETMAP 给家里的设备换个访问地址'

date: 2026-12-20 20:30:00
categories: [软件]
tags:
  - Tailscale
  - Linux
  - iptables
  - NAT
  - macOS
description: '外面的 Wi-Fi 和家里都用同一个网段。我在 Linux 子网路由器上配了条 NETMAP 规则，顺手查出了网关绕路的原因。'
---

出门在外，我一般直接用内网 IP 连家里的服务器。家里有台 Linux 机器跑着 Tailscale，开了子网路由，其他机器不用单独装客户端。

有次在外面连上 Wi-Fi，用内网 IP 连不上家里的服务器，用 Tailscale 分配的地址却能 SSH 到家里的网关。

我在 Mac 上查了下去往服务器的路由。文里的地址和网卡名都换过，拿 `192.168.50.42` 举例。

```bash
route -n get 192.168.50.42
```

出口是 Mac 的 Wi-Fi 网卡。看了眼当前 Wi-Fi 分配的地址，跟家里一样，用的都是 `192.168.50.0/24`。

这就有点麻烦了。哪怕眼前这个局域网里压根没有 `.42`，Mac 也会在本地找它。


## 给几台机器加 /32，还是换个网段？

我在 Mac 上试过给单个 IP 加一条 /32 路由。再跑一次 `route -n get`，出口就从 Wi-Fi 网卡变成了 `utun`。这招管用，/32 比本地的 /24 匹配得更具体。

问题是，假如两个局域网里恰好都有一台 `.42`，我把它指向家里以后，想连本地的 `.42` 就得先把路由改回去。家里每多一台要访问的机器，还得多维护一条路由。

当时考虑过这几种做法。

| 方案 | 访问地址 | 改动位置 | 优点 | 局限 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| /32 主机路由 | `192.168.50.42` | 网关宣告单个地址并批准，或在客户端加主机路由 | 保留原 IP，无需配置 NAT | 同一个 IP 只能优先走一边，设备多了要逐个维护 | 固定访问几台服务器 |
| 1:1 NAT 网段映射 | `10.86.50.42` | 网关配置 NETMAP，宣告并批准映射网段 | 一条规则覆盖整个网段，两边同 IP 的设备可以同时访问 | 需要另选不冲突的网段，维护规则并处理持久化 | 家里设备较多，常用 IPv4 工具 |
| Tailscale 4via6 | 站点专属 IPv6 地址或名称 | 为站点分配 ID，生成、宣告并批准 IPv6 路由 | 官方原生支持重叠 IPv4 网段，不用手写 NAT 规则 | 客户端应用需要支持 IPv6，手输地址不方便 | 多个站点网段重复，习惯用域名访问 |
| Tailscale 直连或 SSH 转发 | 节点的 Tailscale 地址或 `127.0.0.1:端口` | 目标机安装 Tailscale，或通过可达的 SSH 跳板机转发 | 不用调整整个网段的路由 | 直连需要目标机入网，端口转发按服务配置 | 临时登录或访问少数服务 |

临时登一下网关，用它自己的 Tailscale 地址就够了。我平时还要连家里其他几台机器，SSH 以外的服务也要用。4via6 能解决这个问题，只是我习惯了直接敲 IPv4 地址，懒得再给每台机器起个别名。

最后我给家里的设备选了个映射段 `10.86.50.0/24`。在家敲 `192.168.50.42`，出门敲 `10.86.50.42`，末尾的 `42` 不变。

| 设备 | 家里的真实地址 | 在外面访问家里 |
| --- | --- | --- |
| Linux 网关 | `192.168.50.10` | `10.86.50.10` |
| 开发机 | `192.168.50.42` | `10.86.50.42` |
| 另一台服务器 | `192.168.50.73` | `10.86.50.73` |

家里的 DHCP 和各台机器的 IP 都没动。选映射段倒是得花点时间，除了平时连的 Wi-Fi，还要查一下 VPN、Docker 网桥和 Tailscale 已经在用的网段。挑到重复的，麻烦就搬到了另一个地址上。

## 网关怎么也走了 Tailscale？

折腾到一半，家里另外两台机器都 ping 不通网关的内网 IP 了。其中一台查邻居表，网关那条记录显示 `FAILED`。我手动绑了 MAC 地址，发了 5 个包，一个都没回来。

好在用 Tailscale 地址还能登录。我回到网关上，反过来查它怎么访问家里的开发机。

```bash
ip route get 192.168.50.42
ip rule show
ip route show table 52
```

第一条命令的结果就有点奇怪。

```text
192.168.50.42 dev tailscale0 table 52
```

两台机器明明连着家里的 Wi-Fi，网关却要把包发进隧道。再看策略路由，跟这次查询有关的有两条。

```text
5270:   from all lookup 52
32766:  from all lookup main
```

表 52 里正好有这么一条。

```text
192.168.50.0/24 dev tailscale0
```

我家有两台机器在做子网路由。这台网关开了 `--accept-routes`，把另一台宣告的家庭网段也收了进来。Linux 按优先级先查表 52，已经匹配上了，主路由表里那条 Wi-Fi 直连路由根本轮不到。

这台网关不需要访问其他节点宣告的子网，我就关掉了路由接收。

```bash
sudo tailscale set --accept-routes=false
ip route get 192.168.50.42
ping -c 5 192.168.50.42
```

这次出口回到了无线网卡，开发机也有了回应。

```text
192.168.50.42 dev wlan0 src 192.168.50.10
```

改完以后，开发机回包了。之前邻居表里的 `FAILED` 是怎么回事，单凭这次测试还解释不了。

我原来担心关掉 `--accept-routes`，这台机器就不能再当子网路由器了。实际关掉的是它从别处接收的路由，自己往外宣告哪些网段仍由 `--advertise-routes` 决定。如果还指望它访问另一个站点，关之前得把那边的路由也算进去。

## 网关上只加了一条 iptables 规则

以下操作都在家里的 Linux 网关上执行。我的环境已经启用了 IPv4 转发，也保留了 Tailscale 默认的子网 SNAT。

```bash
sysctl net.ipv4.ip_forward
sudo tailscale debug prefs | grep -E 'RouteAll|NoSNAT'
```

这里期望看到 `ip_forward = 1`、`RouteAll: false` 和 `NoSNAT: false`。如果转发还没开启，可以先执行 `sudo sysctl -w net.ipv4.ip_forward=1`，持久化配置放在后面。

### 添加目的地址映射

```bash
sudo iptables -t nat -A PREROUTING \
  -i tailscale0 \
  -d 10.86.50.0/24 \
  -j NETMAP --to 192.168.50.0/24
```

这条 `-A` 命令跑一次就行，重复执行会追加相同的规则。

拿 SSH 连开发机来说，网关从 `tailscale0` 收到包时，目的地址还是 `10.86.50.42`。在 PREROUTING 里，NETMAP 把前 24 位换掉，留下最后 8 位，目的地址就成了 `192.168.50.42`。

接下来正好用到前面查过的路由。网关得把这个包从 `wlan0` 发出去。如果还走表 52，地址改对了，包照样绕路。

回程沿用 Tailscale 默认的 SNAT。开发机看到的来源是网关的内网地址，回复也交给网关，连接跟踪负责反向转换。这样省了给家里每台机器配回程路由的工夫，代价是光看开发机的 SSH 日志，分不清连接来自哪台 Tailscale 客户端。

### 宣告映射网段

我保留了原来的家庭网段，同时加上新的映射网段。

```bash
sudo tailscale set \
  --advertise-routes=192.168.50.0/24,10.86.50.0/24 \
  --accept-routes=false
```

`--advertise-routes` 会替换完整列表。有其他宣告的网段时，记得一并写上。只需要映射地址时，也可以只宣告 `10.86.50.0/24`。

接着在 [Tailscale 管理后台](https://login.tailscale.com/admin/machines) 找到网关，批准新路由，并确认访问策略允许需要的用户访问映射后的目标和端口。原网段上的授权不要想当然地照搬到新地址。

如果还保留着原网段宣告或之前加过的 /32 路由，访问本地同名设备前也要检查原地址走哪边。映射给了家里设备一个新入口，原地址的路由优先级依然由客户端决定。

## SSH 认出了这台机器

回到 Mac 上试了一下。

```bash
route -n get 10.86.50.42
ssh user@10.86.50.42
```

这回出口是 `utun`。SSH 说没见过这个地址，紧接着又给了一条提示。

```text
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:…: 192.168.50.42
```

新地址头一次用，主机密钥和以前用内网 IP 登录时存下来的一样。核对过指纹，我用映射地址登上了家里的开发机。

后来我又从另一台 Linux 机器 ping 了三个映射地址。网关自己回的包 TTL 是 64，另外两台都是 63，和后两台多经过一次转发的情况吻合。

如果遇到访问超时，可以在网关上观察新连接有没有命中规则。

```bash
sudo iptables -t nat -L PREROUTING -n -v | grep NETMAP
```

- 新建 SSH 连接后计数仍为零，先查客户端出口、路由审批、访问策略，以及是否有另一台网关宣告了相同的映射网段。
- 计数增加但连不上，先从网关直连真实 IP，再检查转发链、SNAT 和回程路由。

NAT 表通常只处理一个连接的首包，计数不会随每个数据包增长。这次默认 SNAT 就够用了，我没有额外添加 MASQUERADE 或整段放行的 FORWARD 规则。

## 我没重启网关

SSH 登录时，Ubuntu 提示需要重启。可我人还在外面，万一重启后连网关都登不上，就只能等回家处理了。

手动加的 NETMAP 规则也得留到下次开机。网关上跑着 Docker，我不想把它和 Tailscale 动态生成的规则一块儿存下来，干脆写了个 systemd 服务，开机时只补这一条。

先确认 `command -v iptables` 的路径。下面的示例使用 Ubuntu 上的 `/usr/sbin/iptables`。

```bash
sudo tee /etc/systemd/system/tailscale-netmap.service >/dev/null <<'UNIT'
[Unit]
Description=Tailscale 1:1 NAT for Home Network
Wants=network-online.target tailscaled.service
After=network-online.target tailscaled.service docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/sh -ec '/usr/sbin/iptables -w 10 -t nat -C PREROUTING -i tailscale0 -d 10.86.50.0/24 -j NETMAP --to 192.168.50.0/24 || /usr/sbin/iptables -w 10 -t nat -A PREROUTING -i tailscale0 -d 10.86.50.0/24 -j NETMAP --to 192.168.50.0/24'
ExecStop=-/usr/sbin/iptables -w 10 -t nat -D PREROUTING -i tailscale0 -d 10.86.50.0/24 -j NETMAP --to 192.168.50.0/24

[Install]
WantedBy=multi-user.target
UNIT

echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale-netmap.conf
```

服务启动时先用 `-C` 检查规则，找不到才用 `-A` 添加。服务处于活动状态时，停止它会删除这条映射。它只在启动时检查一次，运行期间如果防火墙规则被清空，服务不会自动补回。

我当时人在外面，没法直接接触网关。当前规则已经生效，所以只检查服务文件并设置开机启动。

```bash
sudo systemd-analyze verify /etc/systemd/system/tailscale-netmap.service
sudo systemctl daemon-reload
sudo systemctl enable tailscale-netmap.service

systemctl is-enabled tailscale-netmap.service
sudo iptables -t nat -S PREROUTING | grep NETMAP
sysctl net.ipv4.ip_forward
```

最后查到服务是 `enabled`，PREROUTING 里只有一条 NETMAP，`ip_forward` 也是 1。我只跑了 `enable`，没加 `--now`。现在用的还是手动加的那条规则，服务本身还没跑过。

等回家重启网关，再查这两项。

```bash
journalctl -b -u tailscale-netmap.service --no-pager
sudo iptables -t nat -S PREROUTING | grep NETMAP
```

到时候还得从外面重新连一次 `ssh user@10.86.50.42`，才能确认开机后这条映射也能用。

## 参考资料

- [Tailscale 子网路由与高可用配置](https://tailscale.com/docs/features/subnet-routers)
- [Tailscale 4via6 与重叠网段](https://tailscale.com/docs/features/subnet-routers/4via6-subnets)
- [Tailscale 子网路由的默认 SNAT 行为](https://tailscale.com/docs/reference/troubleshooting/network-configuration/disable-subnet-route-masquerading)
- [iptables-extensions 手册中的 NETMAP](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html)
