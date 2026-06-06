# 开放性实验：管理网络服务

## 实验要求

1. 从 workstation 使用 SSH 连接到 servera，然后切换到 root 用户。
2. 在 servera 上，将 rsyslog 服务设置为已启用并在运行。
3. 查看 servera 上的 rsyslog 服务状态。
4. 在 servera 上，为 MAC 地址为 `52:54:00:01:fa:0a` 的网络接口创建一个名为 `lab_conn` 的 NetworkManager 连接。
5. 将静态 IPv4 网络地址 `192.168.0.1/24` 添加到 `lab_conn` 连接。存在一个现有的默认网关，因此不要将网关信息添加到该连接。对 `192.168.0.254` IP 地址发出 ping 命令，以测试您的配置。
6. 确保 workstation 和 `~/servicemgmt-review` 项目目录已配置为使用 Ansible 在 serverb 和 serverc 上配置网络接口。
   - 验证 `~/servicemgmt-review/inventory` 文件是否包含 servera、serverb、serverc 和 serverd 的 FQDN 条目。
   - 验证是否安装了 `rhel-system-roles` 软件包。
7. 创建名为 `playbook.yml` 的 playbook，用于在 serverb 和 serverc 上配置 NetworkManager 网络连接。该 playbook 应调用 `rhel-system-roles.network` 角色。
   - 在 `host_vars/serverb.lab.example.com` 文件中定义 serverb 的 `network_connections` 变量。
   - 在 `host_vars/serverc.lab.example.com` 文件中定义 serverc 的 `network_connections` 变量。
   - 文件名称必须与清单中显示的主机名匹配。
   - 参考下表中的值，以定义 `network_connections` 变量：

| 受管主机 | NM 连接名称 | MAC 地址 | IP 地址 |
| --- | --- | --- | --- |
| serverb | lab_conn | 52:54:00:01:fa:0b | 192.168.0.11/24 |
| serverc | lab_conn | 52:54:00:01:fa:0c | 192.168.0.12/24 |

8. 检查您的 playbook 的语法，然后运行它以应用系统更改。
9. 手动确认 serverb 和 serverc 上的网络接口的设置正确无误。

---

请根据上述步骤完成实验配置。

## 解答过程

### 1. 连接 servera 并切换到 root
- 从 workstation 登录 servera：
  - `ssh <username>@servera.lab.example.com`
  - `sudo -i`
- 如果已经登录，可直接使用 `sudo -i` 或 `su -` 切换到 root。

### 2. 启用并检查 rsyslog 服务
- 启用并启动服务：
  - `systemctl enable --now rsyslog`
- 查看服务状态：
  - `systemctl status rsyslog`
  - 或 `systemctl is-enabled rsyslog && systemctl is-active rsyslog`
- 期望输出：
  - `enabled`
  - `active (running)`

### 3. 在 servera 上创建 lab_conn 连接
- 先确认物理接口名称：
  - `nmcli device status`
- 创建连接并绑定 MAC 地址：
  - `nmcli connection add type ethernet con-name lab_conn ifname <interface> ethernet.cloned-mac-address 52:54:00:01:fa:0a`
- 配置静态 IPv4 地址，不设置网关：
  - `nmcli connection modify lab_conn ipv4.addresses 192.168.0.1/24 ipv4.method manual ipv4.gateway "" connection.autoconnect yes`
- 激活连接：
  - `nmcli connection up lab_conn`
- 验证连接信息：
  - `nmcli connection show lab_conn`
  - `nmcli device show <interface>`
- 测试连通性：
  - `ping -c 3 192.168.0.254`

### 4. 验证 Ansible inventory 和依赖角色
- 切换到 Ansible 项目目录：
  - `cd ~/servicemgmt-review`
- 验证 inventory 包含主机名称和 FQDN：
  - `cat inventory`
- 需要包含：
  - `servera.lab.example.com`
  - `serverb.lab.example.com`
  - `serverc.lab.example.com`
  - `serverd.lab.example.com`
- 检查 `rhel-system-roles` 软件包：
  - `rpm -q rhel-system-roles`
  - 如果未安装，运行：`dnf install -y rhel-system-roles`

### 5. 编写 playbook.yml
- 在 `~/servicemgmt-review` 中创建 `playbook.yml`：
```
- hosts: serverb,serverc
  become: yes
  roles:
    - role: rhel-system-roles.network
```

### 6. 定义 host_vars
- 在 `host_vars/serverb.lab.example.com` 文件中写入：
```
network_connections:
  - name: lab_conn
    type: ethernet
    state: up
    autoconnect: yes
    match:
      macaddress: 52:54:00:01:fa:0b
    ipv4:
      method: manual
      address:
        - ip: 192.168.0.11
          prefix: 24
```
- 在 `host_vars/serverc.lab.example.com` 文件中写入：
```
network_connections:
  - name: lab_conn
    type: ethernet
    state: up
    autoconnect: yes
    match:
      macaddress: 52:54:00:01:fa:0c
    ipv4:
      method: manual
      address:
        - ip: 192.168.0.12
          prefix: 24
```
- 注意：`match.macaddress` 应与题目中提供的 MAC 地址一致。

### 7. 语法检查并执行 playbook
- 检查 playbook 语法：
  - `ansible-playbook --syntax-check playbook.yml`
- 运行 playbook：
  - `ansible-playbook playbook.yml`

### 8. 验证 serverb 和 serverc 的网络配置
- 在每台受管主机上确认：
  - `nmcli connection show lab_conn`
  - `nmcli device show <interface>`
  - `ip addr show`
- 确认 IP 地址：
  - serverb: `192.168.0.11/24`
  - serverc: `192.168.0.12/24`
- 确认连接状态为 `activated` / `up`。

### 9. 说明与排错
- 如果 `nmcli connection up lab_conn` 失败，可先删除并重新创建连接。
- 如果无法 ping `192.168.0.254`，请检查：
  - 本机是否已有正确 IP
  - 目标网关是否在同一子网
  - 防火墙或路由配置是否允许 ICMP

以上内容即为“开放性实验：管理网络服务”的题目汇总与详细解答过程。