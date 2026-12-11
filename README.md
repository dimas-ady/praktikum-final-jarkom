# Praktikum Final Jaringan Komputer

## Persiapan
IP Address: 192.193.0.0/22

![Topologi jaringan GNS3](attachments/topologi-jaringan.png)

![Pemetaan ruang jaringan](attachments/pemetaan-ruang.png)
### Pemetaan Node
| Node         | Peran                                                                       | Implementasi                        | Di GNS3      |
| :----------- | :-------------------------------------------------------------------------- | :---------------------------------- | :----------- |
| R1, R2, R3   | Router MikroTik, masing-masing melayani satu ruang                          | MikroTik Routerboard                | MikroTik-CHR |
| SW-Backbone  | Switch jaringan backbone                                                    | Switch Mercusys                     | Switch       |
| RhodesIsland | Client Uji                                                                  | PC LP                               | netics-pc    |
| Laterano     | Client Uji                                                                  | PC LP                               | netics-pc    |
| Ursus        | Client Uji                                                                  | PC LP                               | netics-pc    |
| SRV-Yan      | Selalu memperoleh alamat tetap via DHCP static leaseDNS (named) dan NGINX | Laptop kelompok (VM Ubuntu bridged) | netics-pc    |
| Laptop       | Pengelolaan MikroTik                                                        | Laptop dari Kelompok                | \-           |
### Pemetaan Port
| Link             | Ujung 1                                                             | Ujung 2         |
| :--------------- | :------------------------------------------------------------------ | :-------------- |
| LAN RhodesIsland | R1 ether1                                                           | PC RhodesIsland |
| Link R1–R2       | R1 ether2                                                           | R2 ether2       |
| Link R1–R3       | R1 ether3                                                           | R3 ether3       |
| Link R2–R3       | R2 ether3                                                           | R3 ether2       |
| LAN Ursus        | R2 ether4                                                           | PC Ursus        |
| LAN SRV-Yan      | R3 ether1                                                           | SRV-Yan         |
| LAN Laterano     | R3 ether4                                                           | PC Laterano     |
| Backbone         | R1 ether5, R2 ether5, R3 ether5ke SW port bebas (unmanaged switch) | SW-Backbone     |
| NAT / WAN ITS    | R1 ether4                                                           | \-              |
### Pembagian Subnet
#### Template

| Segmen        | Kebutuhan Host                                         | Prefix | Network Address | Broadcast Address | Pool DHCP |
| :------------ | :----------------------------------------------------- | :----- | :-------------- | :---------------- | :-------- |
| Yan           | 20                                                     |        |                 |                   |           |
| Laterano      | 75                                                     |        |                 |                   |           |
| RhodesIsland  | 220                                                    |        |                 |                   |           |
| Ursus         | 150                                                    |        |                 |                   |           |
| Link R1 \- R3 | 2                                                      |        |                 |                   | \-        |
| Link R2 \- R3 | 2                                                      |        |                 |                   | \-        |
| Link R1 \- R2 | 2                                                      |        |                 |                   | \-        |
| Backbone      | ≥ 2^(n+1) interface,  n \= jumlah MikroTik di topologi |        |                 |                   | \-        |
#### Subnet

| Segmen        | Kebutuhan Host | Prefix | Network Address | Broadcast Address | Pool DHCP                   |
| :------------ | :------------- | :----- | :-------------- | :---------------- | :-------------------------- |
| RhodesIsland  | 220            | 24     | 192.193.0.0     | 192.193.0.255     | 192.193.0.11-192.193.0.231  |
| Ursus         | 150            | 24     | 192.193.1.0     | 192.193.1.255     | 192.193.1.11-192.193.1.161  |
| Laterano      | 75             | 25     | 192.193.2.0     | 192.193.2.127     | 192.193.2.11-192.193.2.86   |
| Yan           | 20             | 27     | 192.193.2.128   | 192.193.2.159     | 192.193.2.139-192.193.2.158 |
| Backbone      | ≥ 2^(3+1) = 16 | 27     | 192.193.2.160   | 192.193.2.191     | \-                          |
| Link R1 \- R3 | 2              | 30     | 192.193.2.192   | 192.193.2.195     | \-                          |
| Link R2 \- R3 | 2              | 30     | 192.193.2.196   | 192.193.2.199     | \-                          |
| Link R1 \- R2 | 2              | 30     | 192.193.2.200   | 192.193.2.203     | \-                          |
### Node IP Address

| Segment     | Node        | Interface | IP Address    | Comment             |
| ----------- | ----------- | --------- | ------------- | ------------------- |
| RhodeIsland | RhodeIsland | eth0      | 192.193.0.10  |                     |
| Ursus       | Ursus       | eth0      | 192.193.1.10  |                     |
| Laterano    | Laterano    | eth0      | 192.193.2.10  |                     |
| Yan         | Yan         | eth0      | 192.193.2.138 |                     |
| Routers     | R1          | ether1    | 192.193.0.1   | RhodeIsland Gateway |
|             |             | ether2    | 192.193.2.201 | R1-R2               |
|             |             | ether3    | 192.193.2.193 | R1-R3               |
|             |             | ether4    | NAT DHCP      |                     |
|             |             | ether5    | 192.193.2.161 | Backbone            |
|             | R2          | ether2    | 192.193.2.202 | R1-R2               |
|             |             | ether3    | 192.193.2.197 | R2-R3               |
|             |             | ether4    | 192.193.1.1   | Ursus Gateway       |
|             |             | ether5    | 192.193.2.162 | Backbone            |
|             | R3          | ether1    | 192.193.2.129 | Yan Gateway         |
|             |             | ether2    | 192.193.2.198 | R2-R3               |
|             |             | ether3    | 192.193.2.194 | R1-R3               |
|             |             | ether4    | 192.193.2.1   | Laterano Gateway    |
|             |             | ether5    | 192.193.2.163 | Backbone            |
## Konfigurasi
### Router IP
```
# R1
ip address add address=192.193.0.1/24 interface=ether1 comment="RhodeIsland Gateway"
ip address add address=192.193.2.201/30 interface=ether2 comment="R1-R2"
ip address add address=192.193.2.193/30 interface=ether3 comment="R1-R3"
ip address add address=192.193.2.161/27 interface=ether5 comment="Backbone"

# R2
ip address add address=192.193.1.1/24 interface=ether4 comment="Ursus Gateway"
ip address add address=192.193.2.202/30 interface=ether2 comment="R1-R2"
ip address add address=192.193.2.197/30 interface=ether3 comment="R2-R3"
ip address add address=192.193.2.162/27 interface=ether5 comment="Backbone"

# R3
ip address add address=192.193.2.129/27 interface=ether1 comment="Yan Gateway"
ip address add address=192.193.2.198/30 interface=ether2 comment="R2-R3"
ip address add address=192.193.2.194/30 interface=ether3 comment="R1-R3"
ip address add address=192.193.2.1/25 interface=ether4 comment="Laterano Gateway"
ip address add address=192.193.2.163/27 interface=ether5 comment="Backbone"
```
### Router DHCP  Server
```
# R1
ip pool add name=RhodeIsland ranges=192.193.0.11-192.193.0.231
ip dhcp-server network add address=192.193.0.0/24 gateway=192.193.0.1 comment="RhodeIsland"
ip dhcp-server network set [find] dns-server=192.193.2.138
ip dhcp-server add name=rhodeisland interface=ether1 lease-time=1h disabled=no
ip dhcp-server lease add mac-address=02:42:c7:eb:be:00 address=192.193.0.10 server=rhodeisland

# R2
ip pool add name=Ursus ranges=192.193.1.11-192.193.1.161
ip dhcp-server network add address=192.193.1.0/24 gateway=192.193.1.1 comment="Ursus"
ip dhcp-server network set [find] dns-server=192.193.2.138
ip dhcp-server add name=ursus interface=ether4 lease-time=1h disabled=no
ip dhcp-server lease add mac-address=02:42:b5:20:84:00 address=192.193.1.10 server=ursus

# R3
ip pool add name=Laterano ranges=192.193.2.11-192.193.2.86
ip dhcp-server network add address=192.193.2.0/25 gateway=192.193.2.1 comment="Laterano"
ip dhcp-server add name=laterano interface=ether4 lease-time=1h disabled=no
ip dhcp-server lease add mac-address=02:42:ee:e0:c5:00 address=192.193.2.10 server=laterano

ip pool add name=Yan ranges=192.193.2.139-192.193.2.158
ip dhcp-server network add address=192.193.2.128/27 gateway=192.193.2.129 comment="Yan"
ip dhcp-server add name=yan interface=ether1 lease-time=1h disabled=no
ip dhcp-server lease add mac-address=02:42:76:18:ec:00 address=192.193.2.138 server=yan
ip dhcp-server network set [find] dns-server=192.193.2.138
```
### OSPF
```
# R1
/routing ospf instance add name=ospf1 router-id=1.1.1.1
/routing ospf area add name=main area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template add area=main interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=main interfaces=ether1,ether5 passive

# R2
/routing ospf instance add name=ospf1 router-id=2.2.2.2
/routing ospf area add name=main area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template add area=main interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=main interfaces=ether4,ether5 passive

# R3
/routing ospf instance add name=ospf1 router-id=3.3.3.3
/routing ospf area add name=main area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template add area=main interfaces=ether2,ether3 type=ptp
/routing ospf interface-template add area=main interfaces=ether1,ether4,ether5 passive
```
### R1 NAT
```
/ip dhcp-client add interface=ether4 disabled=no
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade
/routing ospf instance set [find name=ospf1] originate-default=if-installed
```
### All PC
```bash
udhcpc
```
### SRV-Yan Preparation
```
echo "nameserver 1.1.1.1" > /etc/resolv.conf
apk update
apk add nginx
apk add bind
```
### SRV-Yan Web Server
#### /root/web/index.html
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>www.netics.org</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: Arial, sans-serif;
            background: #f1f5f9;
            color: #1e293b;
        }

        .container {
            max-width: 600px;
            margin: 20px;
            padding: 45px 35px;
            text-align: center;
            background: white;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
        }

        h1 {
            margin-bottom: 15px;
            color: #2563eb;
            font-size: 2rem;
        }

        p {
            color: #64748b;
            line-height: 1.7;
        }

        .message {
            margin: 25px 0;
            font-size: 1.1rem;
            color: #334155;
        }

        .footer {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid #e2e8f0;
            font-size: 0.9rem;
        }

        .highlight {
            font-weight: bold;
            color: #2563eb;
        }
    </style>
</head>

<body>
    <div class="container">
        <h1>Selamat! 🎉🎉</h1>

        <p class="message">
            Sudah berhasil menamatkan
            <span class="highlight">Praktikum Jarkom</span>!
        </p>

        <div class="footer">
            <p>
                Hosted on <span class="highlight">SRV-Yan</span><br>
                <span class="highlight">C01</span>
            </p>
        </div>
    </div>
</body>
</html>
```
#### /root/web/nginx.conf
```
user root;
worker_processes auto;

error_log /var/log/nginx/error.log warn;

events {
        # The maximum number of simultaneous connections that can be opened by
        # a worker process.
        worker_connections 1024;
}

http {
    default_type text/html;
    access_log /root/web/access.log;

    server {
        listen 80;
        server_name www.netics.org;
        root /root/web;
        index index.html;
    }
}
```
### SRV-Yan DNS
#### /root/dns/named.conf.local
```
include "/root/dns/named.conf.options";

zone "netics.org" {
    type master;
    file "/root/dns/db.netics.org";
};
```
#### /root/dns/db.netics.org
```
$TTL 86400
@ IN SOA ns1.netics.org. admin.netics.org. (
  1          ; serial
  3600       ; refresh
  1800       ; retry
  604800     ; expire
  86400 )    ; minimum
@     IN NS ns1.netics.org.

@     IN  A 192.193.2.138 
ns1   IN A 192.193.2.138
www   IN A 192.193.2.138
```
#### /root/dns/named.conf.options
```
options {
    directory "/root/dns";
    pid-file "/root/dns/named.pid";
    listen-on { any; };
    listen-on-v6 { none; };
    allow-query { any; };
    allow-transfer { none; };
    recursion yes;
    forwarders {1.1.1.1;};
};
```
## Firewall
### Rule

| No  | Sumber -> Tujuan                       | Layanan                               | Action |
| --- | -------------------------------------- | ------------------------------------- | ------ |
| 1   | Seluruh ruang -> SRV-Yan               | DNS (UDP/TCP 53), HTTP (TCP 80), ICMP | Accept |
| 2   | RhodesIsland -> SRV-Yan                | SSH (TCP 22)                          | Accept |
| 3   | Ruang lain -> SRV-Yan                  | Layanan selain di atas                | Drop   |
| 4   | Ursus -> seluruh tujuan selain SRV-Yan | Seluruh layanan                       | Drop   |
| 5   | RhodesIsland dan Laterano -> Ursus     | Seluruh layanan                       | Accept |
### Configuration
```
# R1
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="invalid"

# R2
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="invalid"
/ip firewall filter add chain=forward src-address=192.193.1.0/24 dst-address=192.193.2.128/27 action=accept comment="Ursus ke SRV Yan"
/ip firewall filter add chain=forward src-address=192.193.0.0/24 dst-address=192.193.1.0/24 action=accept comment="RhodeIsland ke Ursus"
/ip firewall filter add chain=forward src-address=192.193.2.0/25 dst-address=192.193.1.0/24 action=accept comment="Laterano ke Ursus"
/ip firewall filter add chain=forward src-address=192.193.1.0/24 action=drop log=yes log-prefix="DROP-From-URSUS" comment="Ursus ke Lainnya"
/ip firewall filter add chain=forward dst-address=192.193.1.0/24 action=drop log=yes log-prefix="DROP-To-Ursus" comment="Lainnya ke Ursus"

# R3
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="invalid"
/ip firewall filter add chain=forward dst-address=192.193.2.128/27 protocol=udp dst-port=53 action=accept comment="SRV-Yan DNS UDP"
/ip firewall filter add chain=forward dst-address=192.193.2.128/27 protocol=tcp dst-port=53,80 action=accept comment="SRV-Yan DNS TCP, HTTP"
/ip firewall filter add chain=forward dst-address=192.193.2.128/27 protocol=icmp action=accept comment="SRV-Yan ICMP"
/ip firewall filter add chain=forward src-address=192.193.0.0/24 dst-address=192.193.2.128/27 protocol=tcp dst-port=22 action=accept comment="F: SRV-Yan SSH dari RhodeIsland"
/ip firewall filter add chain=forward dst-address=192.193.2.128/27 action=drop log=yes log-prefix="DROP-SRVYAN" comment="SRV-Yan lainnya"
```
### SRV-Yan SSH Daemon
```bash
apk upgrade
apk add openssh-server

ssh-keygen -A
cp /etc/ssh/ssh_host_*_key /etc/ssh/ssh_host_*_key.pub /root/
cat > /root/sshd_config << 'EOF'
Port 22
ListenAddress 0.0.0.0
HostKey /root/ssh_host_rsa_key
HostKey /root/ssh_host_ed25519_key
PidFile /root/sshd.pid
PermitRootLogin yes
PasswordAuthentication yes
EOF

passwd root

/usr/sbin/sshd -D -f /root/sshd_config
```
## Router Configuration
### R1
```
# 2026-12-11 14:15:38 by RouterOS 7.24.6
# system id = 1YfBKMJWrjC
#
/interface ethernet
set [ find default-name=ether1 ] disable-running-check=no
set [ find default-name=ether2 ] disable-running-check=no
set [ find default-name=ether3 ] disable-running-check=no
set [ find default-name=ether4 ] disable-running-check=no
set [ find default-name=ether5 ] disable-running-check=no
set [ find default-name=ether6 ] disable-running-check=no
set [ find default-name=ether7 ] disable-running-check=no
set [ find default-name=ether8 ] disable-running-check=no
/ip dhcp-server
add interface=ether1 lease-time=1h name=rhodeisland
/ip pool
add name=RhodeIsland ranges=192.193.0.11-192.193.0.231
/routing ospf instance
add name=ospf1 originate-default=if-installed router-id=1.1.1.1
/routing ospf area
add instance=ospf1 name=main
/ip address
add address=192.193.0.1/24 comment="RhodeIslan\
    \nd Gateway" interface=ether1 network=192.193.0.0
add address=192.193.2.201/30 comment=R1-R2 interface=ether2 network=192.193.2.200
add address=192.193.2.193/30 comment=R1-R3 interface=ether3 network=192.193.2.192
add address=192.193.2.161/27 comment=Backbone interface=ether5 network=\
    192.193.2.160
/ip dhcp-client
add interface=ether1 name=client1
add interface=ether4 name=client2
/ip dhcp-server lease
add address=192.193.0.10 mac-address=02:42:C7:EB:BE:00 server=rhodeisland
/ip dhcp-server network
add address=192.193.0.0/24 comment=RhodeIsland dns-server=192.193.2.138 gateway=\
    192.193.0.1
/ip firewall filter
add action=accept chain=forward comment=established,related connection-state=\
    established,related
add action=drop chain=forward comment=invalid connection-state=invalid
/ip firewall nat
add action=masquerade chain=srcnat out-interface=ether4
/routing ospf interface-template
add area=main interfaces=ether2,ether3 type=ptp
add area=main interfaces=ether1,ether5 passive
/system identity
set name=R1
/system keymat-provider
add disabled=yes key-size=0 name=default qkd-cache-size=0 qkd-certificate=*0 \
    type=qkd
```
### R2
```
# 2026-12-11 14:16:37 by RouterOS 7.24.6
# system id = hUmc0m6dGGA
#
/interface ethernet
set [ find default-name=ether1 ] disable-running-check=no
set [ find default-name=ether2 ] disable-running-check=no
set [ find default-name=ether3 ] disable-running-check=no
set [ find default-name=ether4 ] disable-running-check=no
set [ find default-name=ether5 ] disable-running-check=no
set [ find default-name=ether6 ] disable-running-check=no
set [ find default-name=ether7 ] disable-running-check=no
set [ find default-name=ether8 ] disable-running-check=no
/ip dhcp-server
add interface=ether4 lease-time=1h name=ursus
/ip pool
add name=Ursus ranges=192.193.1.11-192.193.2.161
/routing ospf instance
add name=ospf1 router-id=2.2.2.2
/routing ospf area
add instance=ospf1 name=main
/ip address
add address=192.193.1.1/24 comment="Ursus Gateway" interface=ether4 network=\
    192.193.1.0
add address=192.193.2.202/30 comment=R1-R2 interface=ether2 network=192.193.2.200
add address=192.193.2.197/30 comment=R2-R3 interface=ether3 network=192.193.2.196
add address=192.193.2.162/27 comment=Backbone interface=ether5 network=\
    192.193.2.160
/ip dhcp-client
# Interface not active
add interface=ether1 name=client1
/ip dhcp-server lease
add address=192.193.1.10 mac-address=02:42:B5:20:84:00 server=ursus
/ip dhcp-server network
add address=192.193.1.0/24 comment=Ursus dns-server=192.193.2.138 gateway=\
    192.193.1.1
/ip firewall filter
add action=accept chain=forward comment=established,related connection-state=\
    established,related
add action=drop chain=forward comment=invalid connection-state=invalid
add action=accept chain=forward comment="Ursus ke SRV Yan" dst-address=\
    192.193.2.128/27 src-address=192.193.1.0/24
add action=accept chain=forward comment="RhodeIsland ke Ursus" dst-address=\
    192.193.1.0/24 src-address=192.193.0.0/24
add action=accept chain=forward comment="Laterano ke Ursus" dst-address=\
    192.193.1.0/24 src-address=192.193.2.0/25
add action=drop chain=forward comment="Ursus ke Lainnya" log=yes log-prefix=\
    DROP-From-URSUS src-address=192.193.1.0/24
add action=drop chain=forward comment="Lainnya ke Ursus" dst-address=\
    192.193.1.0/24 log=yes log-prefix=DROP-To-Ursus
/routing ospf interface-template
add area=main interfaces=ether2,ether3 type=ptp
add area=main interfaces=ether4,ether5 passive
add area=main interfaces=ether4,ether5 passive
/system identity
set name=R2
```
### R3
```
# 2026-12-11 14:16:53 by RouterOS 7.24.6
# system id = Tk0h/aJQohF
#
/interface ethernet
set [ find default-name=ether1 ] disable-running-check=no
set [ find default-name=ether2 ] disable-running-check=no
set [ find default-name=ether3 ] disable-running-check=no
set [ find default-name=ether4 ] disable-running-check=no
set [ find default-name=ether5 ] disable-running-check=no
set [ find default-name=ether6 ] disable-running-check=no
set [ find default-name=ether7 ] disable-running-check=no
set [ find default-name=ether8 ] disable-running-check=no
/ip dhcp-server
add interface=ether4 lease-time=1h name=laterano
add interface=ether1 lease-time=1h name=yan
/ip pool
add name=Laterano ranges=192.193.2.11-192.193.2.86
add name=Yan ranges=192.193.2.139-192.193.2.159
/routing ospf instance
add name=ospf1 router-id=3.3.3.3
/routing ospf area
add instance=ospf1 name=main
/ip address
add address=192.193.2.129/27 comment="Yan Gateway" interface=ether1 network=\
    192.193.2.128
add address=192.193.2.198/30 comment=R2-R3 interface=ether2 network=192.193.2.196
add address=192.193.2.194/30 comment=R1-R3 interface=ether3 network=192.193.2.192
add address=192.193.2.1/25 comment="Laterano Gateway" interface=ether4 network=\
    192.193.2.0
add address=192.193.2.163/27 comment=Backbone interface=ether5 network=\
    192.193.2.160
/ip dhcp-client
add interface=ether1 name=client1
/ip dhcp-server lease
add address=192.193.2.10 mac-address=02:42:EE:E0:C5:00 server=laterano
add address=192.193.2.138 mac-address=02:42:76:18:EC:00 server=yan
/ip dhcp-server network
add address=192.193.2.0/25 comment=Laterano dns-server=192.193.2.138 gateway=\
    192.193.2.1
add address=192.193.2.128/27 comment=Yan dns-server=192.193.2.138 gateway=\
    192.193.2.129
/ip firewall filter
add action=accept chain=forward comment=established,related connection-state=\
    established,related
add action=drop chain=forward comment=invalid connection-state=invalid
add action=accept chain=forward comment="SRV-Yan DNS UDP" dst-address=\
    192.193.2.128/27 dst-port=53 protocol=udp
add action=accept chain=forward comment="SRV-Yan DNS TCP, HTTP" dst-address=\
    192.193.2.128/27 dst-port=53,80 protocol=tcp
add action=accept chain=forward comment="SRV-Yan ICMP" dst-address=\
    192.193.2.128/27 protocol=icmp
add action=accept chain=forward comment="F: SRV-Yan SSH dari RhodeIsland" \
    dst-address=192.193.2.128/27 dst-port=22 protocol=tcp src-address=\
    192.193.0.0/24
add action=drop chain=forward comment="SRV-Yan lainnya" dst-address=\
    192.193.2.128/27 log=yes log-prefix=DROP-SRVYAN
/routing ospf interface-template
add area=main interfaces=ether2,ether3 type=ptp
add area=main interfaces=ether1,ether4,ether5 passive
/system identity
set name=R3
```
