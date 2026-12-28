# LateralMovement Lab

A lab with four ARM64 VMs and two isolated networks, for practising network pivoting and lateral movement. This guide explains how to reproduce it on an Apple Silicon Mac.

> For educational use only. The credentials are fake and deliberately weak: do not reuse them anywhere else.

## 1. Images

The hypervisor is [UTM](https://mac.getutm.app/).

| Machine | Image | Download |
|---------|-------|----------|
| Server A, B, C | `debian-13.6.0-arm64-netinst.iso` | [cdimage.debian.org](https://cdimage.debian.org/debian-cd/current/arm64/iso-cd/) |
| Attacker | Parrot Security, UTM build for Apple Silicon | [parrotsec.org/download](https://parrotsec.org/download/) |

Parrot is used instead of Kali because Kali had problems on Apple Silicon.

## 2. Networks and machines

```mermaid
graph TB
    NET(("Internet"))
    subgraph RA["Network A · 10.10.10.0/24"]
        ATT["Attacker · Parrot<br/>10.10.10.20"]
        A1["Server A · pivot<br/>10.10.10.10"]
    end
    subgraph RB["Network B · 10.20.20.0/24"]
        A2["Server A · pivot<br/>10.20.20.10"]
        B["Server B · target<br/>10.20.20.20"]
        C["Server C · noise<br/>10.20.20.30"]
    end
    NET -. NAT .- ATT
    ATT --- A1
    A1 === A2
    A2 --- B
    A2 --- C
    B --- C
```

The two Server A nodes are the same machine, with one interface on each network.

| Network | Subnet | Machines |
|---------|--------|----------|
| A | `10.10.10.0/24` | Attacker, Server A |
| B | `10.20.20.0/24` | Server A, Server B, Server C |

| Machine | Role | Interface | Network | IP | RAM | CPU | Disk |
|---------|------|-----------|---------|----|-----|-----|------|
| Attacker | attacker | `enp0s1` | NAT (internet) | DHCP | 4 GB | 2 | from the image |
| | | `enp0s2` | A | `10.10.10.20` | | | |
| Server A | pivot | `enp0s1` | A | `10.10.10.10` | 1.5 GB | 2 | 12 GB |
| | | `enp0s2` | B | `10.20.20.10` | | | |
| Server B | target | `enp0s1` | B | `10.20.20.20` | 1.5 GB | 2 | 12 GB |
| Server C | noise generator | `enp0s1` | B | `10.20.20.30` | 1 GB | 1 | 12 GB |

Server A is the only machine on both networks, and it does not route traffic between them.

## 3. Credentials

| Machine | User | Password | Root password |
|---------|------|----------|---------------|
| Attacker | `parrot` | `parrot` | none, use `sudo` |
| Server A | `labuser` | `pizza123` | `Welcome2027!` |
| Server B | `svc-report` | `pizza123` | `Welcome2027!` |
| Server C | `noise` | `N0iseGen!2027` | `Welcome2027!` |

`labuser` and `svc-report` must share the **same password**: this is the lab's vulnerability.

**How to set them**

- **Attacker:** the credentials are already in the image.
- **Server A, B, C:** entered during the Debian installation (step 4).

To reset a password on a server, as root:

```bash
echo 'svc-report:pizza123' | chpasswd
```

## 4. Installing the servers

Repeat for Server A, Server B and Server C.

1. In UTM create a VM: **Virtualize → Linux**, without Apple Virtualization. Select the Debian ISO and use the RAM, CPU and disk from the table.
2. In **Settings → Network** choose **Shared Network**, which provides internet during installation.
3. Start the installer and enter:

   | Screen | Server A | Server B | Server C |
   |--------|----------|----------|----------|
   | Hostname | `server-a` | `server-b` | `server-c` |
   | Domain name | empty | empty | empty |
   | Root password | from the table | from the table | from the table |
   | User and password | `labuser` | `svc-report` | `noise` |
   | Partitioning | All files in one partition | same | same |
   | Software | SSH server and standard system utilities only | same | same |

4. On first boot, update and shut down:

   ```bash
   su -
   apt update && apt full-upgrade -y
   apt install -y sudo curl nftables
   systemctl poweroff
   ```

## 5. Network configuration

### Interfaces in UTM

With the VM off, in **Settings → Network → Show Advanced Settings**:

| Machine | Interface | Mode | Guest Network |
|---------|-----------|------|---------------|
| Server A | 1 | Host Only | `10.10.10.0/24` |
| Server A | 2 (to be added) | Host Only | `10.20.20.0/24` |
| Server B | 1 | Host Only | `10.20.20.0/24` |
| Server C | 1 | Host Only | `10.20.20.0/24` |

On **every** Host Only interface, turn off **Isolate Guest from Host**: if it stays on, VMs on the same network cannot reach each other.

### Server A

From the VM console, as root (`su -`):

```bash
cat > /etc/network/interfaces <<'CONF'
auto lo
iface lo inet loopback

auto enp0s1
iface enp0s1 inet static
    address 10.10.10.10/24

auto enp0s2
iface enp0s2 inet static
    address 10.20.20.10/24
CONF
systemctl restart networking
```

### Server B

```bash
cat > /etc/network/interfaces <<'CONF'
auto lo
iface lo inet loopback

auto enp0s1
iface enp0s1 inet static
    address 10.20.20.20/24
CONF
systemctl restart networking
```

### Server C

```bash
cat > /etc/network/interfaces <<'CONF'
auto lo
iface lo inet loopback

auto enp0s1
iface enp0s1 inet static
    address 10.20.20.30/24
CONF
systemctl restart networking
```

If the interface names are different (`ip -br link`), replace them in the commands.

### Attacker

1. Extract the Parrot image and drag the `.utm` file into the UTM window.
2. With the VM off, configure two interfaces:

   | Interface | Mode | Guest Network | Isolate Guest from Host |
   |-----------|------|---------------|-------------------------|
   | 1 | Shared Network | default | default |
   | 2 | Host Only | `10.10.10.0/24` | off |

3. Start the VM and assign the IP to the Network A interface:

   ```bash
   CON=$(nmcli -g GENERAL.CONNECTION device show enp0s2)
   sudo nmcli con mod "$CON" ipv4.addresses 10.10.10.20/24 ipv4.method manual ipv6.method disabled
   sudo nmcli con up "$CON"
   ```

## 6. Verification

With all VMs running:

| From | Command | Expected result |
|------|---------|-----------------|
| Server A | `ping -c3 10.20.20.20` | replies |
| Server A | `ping -c3 10.20.20.30` | replies |
| Server B | `ping -c3 10.20.20.30` | replies |
| Attacker | `ping -c3 10.10.10.10` | replies |
| Attacker | `ping -c3 10.20.20.20` | **no reply** |
| Attacker | `ping -c3 10.20.20.30` | **no reply** |
| Server A | `cat /proc/sys/net/ipv4/ip_forward` | `0` |

Run the two pings that must fail with the attacker's NAT disconnected, so the result depends only on the lab networks:

```bash
sudo nmcli device disconnect enp0s1    # disconnect the NAT
sudo nmcli device connect enp0s1       # reconnect it after the test
```
