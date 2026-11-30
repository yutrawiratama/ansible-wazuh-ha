# Panduan Manual Wazuh HA (v2): Service di ubuntu-01 sampai ubuntu-03, Agent di ubuntu-04 sampai ubuntu-06

Panduan ini setara dengan playbook `../site.yml` dan `../promote.yml` versi kedua. Versi beku yang dipakai sebagai
data penelitian (12 November, md5 `78a530ab`) ada di commit pertama berkas ini. Disesuaikan untuk:

- Wazuh `4.14.10`. URL `https://packages.wazuh.com/4.14/wazuh-install.sh` selalu berisi rilis terbaru seri 4.14, jadi
  versi installer wajib dicek (bagian 4).
- Ubuntu 24.04 di semua VM.
- Seluruh traffic Wazuh di segmen `10.20.20.0/24` (`ens4`). Segmen `192.168.10.0/24` (`ens3`, default gateway) hanya untuk SSH/internet.
- Tanpa fitur tambahan: Telegram alerting, FIM custom, network discovery, dan banner SCA tidak dipasang.

Perubahan v2 dibanding versi beku: pengecekan versi installer yang menghentikan proses (4), paket server di-hold dan
plugin dashboard diarahkan ke `VIP:55001` (7), frontend HAProxy API master (8), VIP mengikuti master (9), serta
prosedur promosi, failback, dan switchover master (14).

## 1. Topologi

| Node | IP Wazuh (`ens4`) | IP mgmt (`ens3`) | vCPU/RAM | Role |
| --- | --- | --- | --- | --- |
| ubuntu-01 | 10.20.20.110 | 192.168.10.110 | 8 / 16G | indexer-1, manager-1 master, dashboard-1:8443, Filebeat, HAProxy, Keepalived MASTER |
| ubuntu-02 | 10.20.20.120 | 192.168.10.120 | 8 / 16G | indexer-2, manager-2 worker, dashboard-2:8443, Filebeat, HAProxy, Keepalived BACKUP |
| ubuntu-03 | 10.20.20.130 | 192.168.10.130 | 8 / 16G | indexer-3, manager-3 worker, dashboard-3:8443, Filebeat, HAProxy, Keepalived BACKUP |
| ubuntu-04 | 10.20.20.210 | 192.168.10.210 | 2 / 2G | wazuh-agent |
| ubuntu-05 | 10.20.20.220 | 192.168.10.220 | 2 / 2G | wazuh-agent |
| ubuntu-06 | 10.20.20.230 | 192.168.10.230 | 2 / 2G | wazuh-agent |

VIP: `10.20.20.200/24` di `ens4`, dipindah Keepalived antar `ubuntu-01/02/03`.

```text
User browser / API client / agent
        |
        | 443, 55000, 1514 via HAProxy; 1515 direct ke manager pemegang VIP
        v
VIP 10.20.20.200 (ens4) di ubuntu-01/02/03, Keepalived
        |
+------------------+   +------------------+   +------------------+
| ubuntu-01 .110   |   | ubuntu-02 .120   |   | ubuntu-03 .130   |
| manager-1 master |<->| manager-2 worker |<->| manager-3 worker |
| indexer-1        |<->| indexer-2        |<->| indexer-3        |
| dashboard-1:8443 |   | dashboard-2:8443 |   | dashboard-3:8443 |
| haproxy, filebeat|   | haproxy, filebeat|   | haproxy, filebeat|
| keepalived       |   | keepalived       |   | keepalived       |
+------------------+   +------------------+   +------------------+
        ^
        | ubuntu-04/05/06 wazuh-agent -> 10.20.20.200
```

Port:

| Port | Fungsi | Endpoint |
| --- | --- | --- |
| 443 | Dashboard via HAProxy | 10.20.20.200 |
| 8443 | Dashboard backend | 10.20.20.110/120/130 |
| 1514 | Agent events via HAProxy | 10.20.20.200 |
| 1515 | Agent enrollment, direct ke `wazuh-authd` (listen `0.0.0.0`) | 10.20.20.200 |
| 1516 | Manager cluster | master 10.20.20.110 |
| 55000 | Wazuh API via HAProxy | 10.20.20.200 |
| 8404 | HAProxy stats (`/stats`) | 10.20.20.200 |
| 9200 / 9300 | Indexer API / transport | 10.20.20.110/120/130 |

Storage: `/dev/vdb` (50G) di `ubuntu-01/02/03` dimount ke `/var/lib/wazuh-indexer`. Manager dan dashboard tetap di root disk.

Semua perintah dijalankan sebagai `root`. Perintah yang memakai `ssh root@...` dijalankan dari `ubuntu-01`, yang juga dipakai sebagai control host.

## 2. Reset dari Deployment Lama (opsional)

Hanya untuk redeploy bersih di lab. Perintah ini menghapus semua data Wazuh. Jalankan di semua node:

```bash
systemctl stop wazuh-manager filebeat wazuh-dashboard wazuh-indexer wazuh-agent haproxy keepalived 2>/dev/null || true

if [ -x /root/wazuh-cluster/wazuh-install.sh ]; then
  bash /root/wazuh-cluster/wazuh-install.sh --uninstall || true
fi

apt-mark unhold wazuh-manager wazuh-indexer wazuh-dashboard filebeat wazuh-agent 2>/dev/null || true
apt-get purge -y wazuh-manager wazuh-indexer wazuh-dashboard filebeat wazuh-agent haproxy keepalived || true
apt-get autoremove -y

cp /etc/fstab /etc/fstab.bak.$(date +%F-%H%M%S)
sed -i '\|/var/lib/wazuh-indexer|d' /etc/fstab
umount /var/lib/wazuh-indexer /mnt/wazuh-indexer-data 2>/dev/null || true

rm -rf /etc/wazuh-indexer /var/lib/wazuh-indexer /var/ossec /etc/wazuh-dashboard /usr/share/wazuh-dashboard
rm -rf /etc/filebeat /var/lib/filebeat /etc/haproxy /etc/keepalived /root/wazuh-cluster
sed -i '/# BEGIN WAZUH CLUSTER HOSTS/,/# END WAZUH CLUSTER HOSTS/d' /etc/hosts
systemctl daemon-reload
```

Di `ubuntu-01/02/03`, hapus juga isi disk indexer lama. Tanpa langkah ini, folder `nodes/` milik cluster lama tetap ada di `/dev/vdb`:

```bash
wipefs -a /dev/vdb
```

## 3. Prasyarat Semua Node

Jalankan di keenam node. Blok `/etc/hosts` cukup ditambahkan sekali; jangan jalankan ulang tanpa menghapus blok lama.

```bash
tee -a /etc/hosts >/dev/null <<'EOF'
# BEGIN WAZUH CLUSTER HOSTS
10.20.20.110 ubuntu-01 manager-1 indexer-1 dashboard-1 wazuh-1
10.20.20.120 ubuntu-02 manager-2 indexer-2 dashboard-2 wazuh-2
10.20.20.130 ubuntu-03 manager-3 indexer-3 dashboard-3 wazuh-3
10.20.20.210 ubuntu-04 agent-1
10.20.20.220 ubuntu-05 agent-2
10.20.20.230 ubuntu-06 agent-3
10.20.20.200 wazuh-vip
# END WAZUH CLUSTER HOSTS
EOF

tee /etc/sysctl.d/99-wazuh-cluster.conf >/dev/null <<'EOF'
vm.max_map_count=262144
fs.file-max=65536
net.ipv4.ip_nonlocal_bind=1
EOF

sysctl --system
timedatectl set-ntp true
apt-get -o DPkg::Lock::Timeout=300 update
apt-get -o DPkg::Lock::Timeout=300 install -y curl tar gnupg apt-transport-https lsof
```

Di `ubuntu-01/02/03`, format disk data indexer. `mkfs.ext4` menghapus isi `/dev/vdb`.

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE
mkfs.ext4 -F /dev/vdb
```

Jangan mount dulu. Disk dimount setelah package indexer terpasang.

## 4. Generate File Instalasi (ubuntu-01)

```bash
mkdir -p /root/wazuh-cluster
cd /root/wazuh-cluster

curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
chmod +x wazuh-install.sh
grep -m1 'readonly wazuh_version' wazuh-install.sh   # harus: readonly wazuh_version="4.14.10"
```

Jika versinya berbeda, **berhenti**. Installer memasang paket sesuai versinya sendiri, jadi melanjutkan berarti
memasang versi lain. Bangun installer dari tag rilis resmi:

```bash
apt-get install -y git
git clone --depth 1 -b v4.14.10 https://github.com/wazuh/wazuh-installation-assistant /root/wia
(cd /root/wia && bash builder.sh -i)
cp /root/wia/wazuh-install.sh /root/wazuh-cluster/wazuh-install.sh
grep -m1 'readonly wazuh_version' /root/wazuh-cluster/wazuh-install.sh   # harus 4.14.10
```

Lanjutkan dengan config:

```bash
cd /root/wazuh-cluster

tee config.yml >/dev/null <<'EOF'
nodes:
  indexer:
    - name: indexer-1
      ip: "10.20.20.110"
    - name: indexer-2
      ip: "10.20.20.120"
    - name: indexer-3
      ip: "10.20.20.130"

  server:
    - name: manager-1
      ip: "10.20.20.110"
      node_type: master
    - name: manager-2
      ip: "10.20.20.120"
      node_type: worker
    - name: manager-3
      ip: "10.20.20.130"
      node_type: worker

  dashboard:
    - name: dashboard-1
      ip: "10.20.20.110"
    - name: dashboard-2
      ip: "10.20.20.120"
    - name: dashboard-3
      ip: "10.20.20.130"
EOF

bash wazuh-install.sh --generate-config-files
```

Output: `/root/wazuh-cluster/wazuh-install-files.tar` berisi certificate, cluster key, dan password. Distribusikan ke ubuntu-02 dan ubuntu-03:

```bash
for host in 10.20.20.120 10.20.20.130; do
  ssh root@$host 'mkdir -p /root/wazuh-cluster'
  scp /root/wazuh-cluster/wazuh-install.sh /root/wazuh-cluster/wazuh-install-files.tar root@$host:/root/wazuh-cluster/
done
```

## 5. Wazuh Indexer (ubuntu-01 sampai ubuntu-03)

Ketiga node bisa dijalankan paralel. Durasi uji: sekitar 2 menit per node.

```bash
# ubuntu-01
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-indexer indexer-1
# ubuntu-02
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-indexer indexer-2
# ubuntu-03
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-indexer indexer-3
```

Pindahkan data indexer ke `/dev/vdb` di masing-masing node:

```bash
systemctl stop wazuh-indexer

mkdir -p /mnt/wazuh-indexer-data
mount /dev/vdb /mnt/wazuh-indexer-data
cp -a /var/lib/wazuh-indexer/. /mnt/wazuh-indexer-data/
chown -R wazuh-indexer:wazuh-indexer /mnt/wazuh-indexer-data

UUID=$(blkid -s UUID -o value /dev/vdb)
grep -q "$UUID" /etc/fstab || printf 'UUID=%s /var/lib/wazuh-indexer ext4 defaults,nofail 0 2\n' "$UUID" >> /etc/fstab

umount /mnt/wazuh-indexer-data
mount /var/lib/wazuh-indexer

systemctl start wazuh-indexer
systemctl is-active wazuh-indexer
findmnt /var/lib/wazuh-indexer
```

Inisialisasi cluster dari `ubuntu-01`:

```bash
cd /root/wazuh-cluster
bash wazuh-install.sh --start-cluster
```

Output sukses diakhiri `INFO: Wazuh indexer cluster started.`

Jika output berakhir dengan `ERROR: The wazuh-alerts template could not be inserted into the Wazuh indexer cluster.`, installer berhenti sebelum mengganti password internal user. Password di `wazuh-passwords.txt` akan ditolak (`Unauthorized`), sementara `admin:admin` masih diterima. Jalankan ulang `bash wazuh-install.sh --start-cluster`. Pada uji, percobaan kedua langsung sukses.

Verifikasi:

```bash
ADMIN_PASS=$(tar -xOf /root/wazuh-cluster/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | awk -F"'" "/indexer_username: 'admin'/{getline; print \$2}")

curl -sk -u admin:"$ADMIN_PASS" https://10.20.20.110:9200/_cluster/health?pretty
curl -sk -u admin:"$ADMIN_PASS" https://10.20.20.110:9200/_cat/nodes?v
```

Harus `status: green` dengan `number_of_nodes: 3`.

## 6. Wazuh Manager + Filebeat (ubuntu-01 sampai ubuntu-03)

Jalankan `ubuntu-01` lebih dulu, lalu `ubuntu-02` dan `ubuntu-03` (boleh paralel). Durasi uji: sekitar 5 menit per node.

```bash
# ubuntu-01
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-server manager-1
# ubuntu-02
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-server manager-2
# ubuntu-03
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-server manager-3
```

Agar HAProxy bisa bind `10.20.20.200:1514` dan `10.20.20.200:55000`, `wazuh-remoted` dan Wazuh API harus listen di IP node, bukan `0.0.0.0`. Set `NODE_IP` sesuai node (`10.20.20.110`, `10.20.20.120`, atau `10.20.20.130`), lalu jalankan:

```bash
NODE_IP=10.20.20.110   # sesuaikan per node

python3 - "$NODE_IP" <<'PY'
import re, sys
from pathlib import Path
ip = sys.argv[1]
p = Path('/var/ossec/etc/ossec.conf')
t = p.read_text()
pat = re.compile(r'(<remote>\s*<connection>secure</connection>\s*<port>1514</port>\s*<protocol>tcp</protocol>)(\s*<local_ip>[^<]+</local_ip>)?')
t2, n = pat.subn(lambda m: m.group(1) + f'\n    <local_ip>{ip}</local_ip>', t)
assert n == 1, f'remote block matches={n}'
p.write_text(t2)
PY

cp /var/ossec/api/configuration/api.yaml /var/ossec/api/configuration/api.yaml.bak.$(date +%F-%H%M%S)
if grep -q '^host:' /var/ossec/api/configuration/api.yaml; then
  sed -i "s/^host:.*/host: ['${NODE_IP}']/" /var/ossec/api/configuration/api.yaml
elif grep -q '^# host:' /var/ossec/api/configuration/api.yaml; then
  sed -i "s/^# host:.*/host: ['${NODE_IP}']/" /var/ossec/api/configuration/api.yaml
else
  printf "\nhost: ['%s']\n" "$NODE_IP" >> /var/ossec/api/configuration/api.yaml
fi

systemctl restart wazuh-manager
systemctl restart filebeat
systemctl is-active wazuh-manager filebeat
sed -n '/<remote>/,/<\/remote>/p' /var/ossec/etc/ossec.conf
ss -lntp | grep -E ':(1514|1515|1516|55000)\b'
```

Blok `<remote>` hasilnya:

```xml
<remote>
  <connection>secure</connection>
  <port>1514</port>
  <protocol>tcp</protocol>
  <local_ip>10.20.20.110</local_ip>
  <queue_size>131072</queue_size>
</remote>
```

`ss` yang diharapkan: `10.20.20.x:1514` dan `10.20.20.x:55000`. `1515` (`wazuh-authd`) tetap `0.0.0.0`. `1516` hanya muncul di master.

Jika `systemctl restart wazuh-manager` gagal dengan `Job for wazuh-manager.service failed because a timeout was exceeded`: unit memakai `TimeoutStartSec=45s`, dan restart pertama setelah install bisa lebih lama. Saat uji ini terjadi sekali di `ubuntu-02`. Proses Wazuh tertinggal tanpa unit, jadi jangan hanya `restart` ulang:

```bash
systemctl stop wazuh-manager
pgrep -a -f '/var/ossec/bin/|wazuh_apid' || echo clean   # harus clean
systemctl start wazuh-manager
systemctl restart filebeat
```

Verifikasi dari `ubuntu-01`:

```bash
/var/ossec/bin/cluster_control -l
```

```text
NAME       TYPE    VERSION  ADDRESS
manager-1  master  4.14.10  10.20.20.110
manager-2  worker  4.14.10  10.20.20.120
manager-3  worker  4.14.10  10.20.20.130
```

## 7. Wazuh Dashboard (ubuntu-01 sampai ubuntu-03)

Ketiga node bisa dijalankan paralel. Durasi uji: 5 sampai 10 menit per node.

```bash
# ubuntu-01
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-dashboard dashboard-1
# ubuntu-02
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-dashboard dashboard-2
# ubuntu-03
cd /root/wazuh-cluster && bash wazuh-install.sh --wazuh-dashboard dashboard-3
```

Pindahkan dashboard ke port `8443` (set `NODE_IP` per node):

```bash
NODE_IP=10.20.20.110   # sesuaikan per node

cp /etc/wazuh-dashboard/opensearch_dashboards.yml /etc/wazuh-dashboard/opensearch_dashboards.yml.bak.$(date +%F-%H%M%S)
if grep -q '^[[:space:]]*server.port:' /etc/wazuh-dashboard/opensearch_dashboards.yml; then
  sed -i 's/^[[:space:]]*server.port:.*/server.port: 8443/' /etc/wazuh-dashboard/opensearch_dashboards.yml
else
  printf '\nserver.port: 8443\n' >> /etc/wazuh-dashboard/opensearch_dashboards.yml
fi

systemctl restart wazuh-dashboard
systemctl is-active wazuh-dashboard
sleep 30
curl -skI "https://${NODE_IP}:8443/" | head -3   # HTTP/1.1 302 Found, location: /app/login?
```

User dashboard: `admin`, password dari:

```bash
tar -xOf /root/wazuh-cluster/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

Arahkan plugin Wazuh di setiap dashboard ke API master lewat VIP (`VIP:55001`, bagian 8). Bawaan installer menunjuk
ke IP manager-1, sehingga menu Wazuh error bila manager-1 mati atau setelah worker dipromosikan:

```bash
F=/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml
cp $F $F.bak.$(date +%F-%H%M%S)
sed -i -E 's#^(\s*url:\s*)https://\S+\s*$#\1https://10.20.20.200#; s#^(\s*port:\s*)[0-9]+\s*$#\155001#' $F
grep -nE '^\s*(url|port):' $F    # url: https://10.20.20.200, port: 55001
systemctl restart wazuh-dashboard

apt-mark hold wazuh-indexer wazuh-manager wazuh-dashboard   # cegah apt upgrade mencampur versi cluster
```

## 8. HAProxy (ubuntu-01 sampai ubuntu-03)

Semua `bind` ke VIP spesifik, bukan `*`, supaya tidak bentrok dengan service yang listen di IP node.

Backend API memakai `balance source`. Token JWT Wazuh API ditandatangani dengan key yang berbeda di tiap node manager. Dengan `leastconn`, token dari `POST /security/user/authenticate` dipakai di node lain dan ditolak `Invalid token`; pada uji, 12 dari 12 percobaan gagal.

```bash
apt-get -o DPkg::Lock::Timeout=300 update
apt-get -o DPkg::Lock::Timeout=300 install -y haproxy

tee /etc/haproxy/haproxy.cfg >/dev/null <<'EOF'
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
    stats timeout 30s
    user haproxy
    group haproxy
    daemon
    maxconn 10000

defaults
    log global
    mode tcp
    option tcplog
    option dontlognull
    timeout connect 10s
    timeout client 1m
    timeout server 1m
    timeout check 5s
    retries 3

frontend wazuh_agents_events
    bind 10.20.20.200:1514
    default_backend wazuh_manager_events

backend wazuh_manager_events
    balance leastconn
    option tcp-check
    server manager-1 10.20.20.110:1514 check inter 3s fall 3 rise 2
    server manager-2 10.20.20.120:1514 check inter 3s fall 3 rise 2
    server manager-3 10.20.20.130:1514 check inter 3s fall 3 rise 2

frontend wazuh_api
    bind 10.20.20.200:55000
    default_backend wazuh_manager_api

backend wazuh_manager_api
    # JWT Wazuh API ditandatangani key per node; client harus tetap di backend yang sama.
    balance source
    option tcp-check
    server manager-1 10.20.20.110:55000 check inter 3s fall 3 rise 2
    server manager-2 10.20.20.120:55000 check inter 3s fall 3 rise 2
    server manager-3 10.20.20.130:55000 check inter 3s fall 3 rise 2

frontend wazuh_dashboard_https
    bind 10.20.20.200:443
    default_backend wazuh_dashboard_https

backend wazuh_dashboard_https
    balance source
    option tcp-check
    server dashboard-1 10.20.20.110:8443 check inter 3s fall 3 rise 2
    server dashboard-2 10.20.20.120:8443 check inter 3s fall 3 rise 2
    server dashboard-3 10.20.20.130:8443 check inter 3s fall 3 rise 2

frontend wazuh_master_api
    bind 10.20.20.200:55001
    default_backend wazuh_master_api

backend wazuh_master_api
    # Hanya master membuka port cluster 1516; worker gagal health check sehingga trafik selalu ke master saat ini.
    balance first
    option tcp-check
    server manager-1 10.20.20.110:55000 check port 1516 inter 3s fall 3 rise 2
    server manager-2 10.20.20.120:55000 check port 1516 inter 3s fall 3 rise 2
    server manager-3 10.20.20.130:55000 check port 1516 inter 3s fall 3 rise 2

listen haproxy_stats
    bind 10.20.20.200:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
EOF

haproxy -c -f /etc/haproxy/haproxy.cfg
systemctl enable haproxy
systemctl restart haproxy
systemctl is-active haproxy
```

Gunakan `restart`, bukan hanya `enable --now`: package `haproxy` di Ubuntu 24.04 sudah auto-start dengan config default. HAProxy bisa start walaupun VIP belum ada karena `net.ipv4.ip_nonlocal_bind=1`.

## 9. Keepalived (ubuntu-01 sampai ubuntu-03)

```bash
apt-get -o DPkg::Lock::Timeout=300 update
apt-get -o DPkg::Lock::Timeout=300 install -y keepalived

tee /usr/local/sbin/check-wazuh-vip-services.sh >/dev/null <<'EOF'
#!/bin/sh
systemctl is-active --quiet wazuh-manager || exit 1
systemctl is-active --quiet haproxy || exit 1
exit 0
EOF
chmod 755 /usr/local/sbin/check-wazuh-vip-services.sh

# Master yang sah: port cluster 1516 sedang dihubungi worker. Master lama yang menyala setelah promosi tidak lolos.
tee /usr/local/sbin/check-wazuh-master.sh >/dev/null <<'EOF'
#!/bin/bash
ss -Htn state established '( sport = :1516 )' | grep -q .
EOF
chmod 755 /usr/local/sbin/check-wazuh-master.sh
```

Variable per node:

| Node | `KEEPALIVED_STATE` | `KEEPALIVED_PRIORITY` | `NODE_IP` | `PEER_1` | `PEER_2` |
| --- | --- | --- | --- | --- | --- |
| ubuntu-01 | MASTER | 150 | 10.20.20.110 | 10.20.20.120 | 10.20.20.130 |
| ubuntu-02 | BACKUP | 140 | 10.20.20.120 | 10.20.20.110 | 10.20.20.130 |
| ubuntu-03 | BACKUP | 130 | 10.20.20.130 | 10.20.20.110 | 10.20.20.120 |

```bash
KEEPALIVED_STATE=MASTER; KEEPALIVED_PRIORITY=150; NODE_IP=10.20.20.110; PEER_1=10.20.20.120; PEER_2=10.20.20.130   # contoh ubuntu-01

tee /etc/keepalived/keepalived.conf >/dev/null <<EOF
global_defs {
    enable_script_security
    script_user root
}

vrrp_script chk_wazuh_services {
    script "/usr/local/sbin/check-wazuh-vip-services.sh"
    interval 2
    fall 2
    rise 2
    weight -200
}

vrrp_script chk_wazuh_master {
    script "/usr/local/sbin/check-wazuh-master.sh"
    interval 2
    fall 2
    rise 2
    weight 60
}

vrrp_instance WAZUH_VIP {
    state ${KEEPALIVED_STATE}
    interface ens4
    virtual_router_id 201
    priority ${KEEPALIVED_PRIORITY}
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass WazuhVIP
    }
    unicast_src_ip ${NODE_IP}
    unicast_peer {
        ${PEER_1}
        ${PEER_2}
    }
    virtual_ipaddress {
        10.20.20.200/24 dev ens4
    }
    track_script {
        chk_wazuh_services
        chk_wazuh_master
    }
}
EOF

systemctl enable --now keepalived
systemctl is-active keepalived
ip -br addr show ens4
```

VIP `10.20.20.200` harus muncul hanya di `ubuntu-01`. VIP mengikuti master: master yang sah mendapat bonus prioritas 60.
Tanpa promosi, VIP kembali ke ubuntu-01 saat node itu pulih (150+60 > 140). Setelah promosi, master lama yang menyala
tidak dihubungi worker sehingga VIP tetap pada master baru (150 < 140+60).

## 10. Wazuh Agent (ubuntu-04 sampai ubuntu-06)

Versi dipin ke `4.14.10-1` supaya sama dengan server. Tanpa pin, repo `4.x` akan memasang versi paling baru.

```bash
apt-get -o DPkg::Lock::Timeout=300 update
apt-get -o DPkg::Lock::Timeout=300 install -y curl gnupg apt-transport-https

rm -f /usr/share/keyrings/wazuh.gpg
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor -o /usr/share/keyrings/wazuh.gpg
chmod 644 /usr/share/keyrings/wazuh.gpg

tee /etc/apt/sources.list.d/wazuh.list >/dev/null <<'EOF'
deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main
EOF

apt-get -o DPkg::Lock::Timeout=300 update

export DEBIAN_FRONTEND=noninteractive
export WAZUH_MANAGER=10.20.20.200
export WAZUH_REGISTRATION_SERVER=10.20.20.200
export WAZUH_MANAGER_PORT=1514
export WAZUH_REGISTRATION_PORT=1515
export WAZUH_AGENT_NAME=$(hostname)

apt-get -o DPkg::Lock::Timeout=300 install -y wazuh-agent=4.14.10-1
apt-mark hold wazuh-agent
systemctl daemon-reload
systemctl enable --now wazuh-agent
systemctl is-active wazuh-agent
```

Koneksi pertama ke `1514` bisa ditutup sekali, lalu tersambung sekitar 10 detik kemudian, karena key agent baru perlu disinkronkan dari master ke worker. Status `Active` di master muncul dalam 30 sampai 60 detik:

```bash
/var/ossec/bin/agent_control -lc
/var/ossec/bin/cluster_control -a
```

## 11. Replica Index Wazuh

```bash
ADMIN_PASS=$(tar -xOf /root/wazuh-cluster/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | awk -F"'" "/indexer_username: 'admin'/{getline; print \$2}")

for pattern in 'wazuh-states-*' 'wazuh-monitoring-*' 'wazuh-statistics-*'; do
  curl -sk -u admin:"$ADMIN_PASS" -X PUT "https://10.20.20.110:9200/${pattern}/_settings" -H 'Content-Type: application/json' -d '{"index":{"number_of_replicas":1}}'
  printf '\n'
done

curl -sk -u admin:"$ADMIN_PASS" 'https://10.20.20.110:9200/_cat/indices/wazuh-*?h=index,pri,rep,health&s=index'
curl -sk -u admin:"$ADMIN_PASS" https://10.20.20.110:9200/_cluster/health?pretty
```

`wazuh-alerts-*` sudah `rep 1` dari template. Setelah langkah ini semua index `rep 1` dan cluster `green`.

## 12. Verifikasi Akhir

```bash
for ip in 10.20.20.110 10.20.20.120 10.20.20.130; do
  ssh root@$ip 'echo "$(hostname): $(systemctl is-active wazuh-indexer wazuh-manager filebeat wazuh-dashboard haproxy keepalived | tr "\n" " ") $(findmnt -no SOURCE /var/lib/wazuh-indexer)"; ip -br addr show ens4'
done

/var/ossec/bin/cluster_control -l
/var/ossec/bin/agent_control -lc

curl -skI https://10.20.20.200/ | head -2
curl -sk https://10.20.20.200:55000/; echo
timeout 5 bash -c '</dev/tcp/10.20.20.200/1514' && echo '1514 ok'
timeout 5 bash -c '</dev/tcp/10.20.20.200/1515' && echo '1515 ok'
curl -s 'http://10.20.20.200:8404/stats;csv' | grep -E 'manager-|dashboard-' | cut -d, -f1,2,18
```

Uji login API dan dashboard lewat VIP:

```bash
PASSFILE='tar -xOf /root/wazuh-cluster/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt'
API_PASS=$(eval "$PASSFILE" | awk -F"'" "/api_username: 'wazuh'/{getline; print \$2}")
DASH_PASS=$(eval "$PASSFILE" | awk -F"'" "/indexer_username: 'admin'/{getline; print \$2}")

TOKEN=$(curl -sk -u "wazuh:$API_PASS" -X POST 'https://10.20.20.200:55000/security/user/authenticate?raw=true')
curl -sk -H "Authorization: Bearer $TOKEN" 'https://10.20.20.200:55000/cluster/nodes?pretty=true' | grep -E '"name"|"type"'

curl -sk -o /dev/null -w 'dashboard login: %{http_code}\n' -X POST https://10.20.20.200/auth/login \
  -H 'osd-xsrf: true' -H 'Content-Type: application/json' \
  -d "{\"username\":\"admin\",\"password\":\"$DASH_PASS\"}"
```

| Cek | Hasil normal |
| --- | --- |
| Service ubuntu-01/02/03 | 6x `active`, `/dev/vdb` |
| `https://10.20.20.200/` | `302 Found` ke `/app/login` |
| `https://10.20.20.200:55000/` tanpa token | `401 Unauthorized` |
| API dengan token lewat VIP | daftar node `manager-1/2/3` |
| Dashboard login | `200` |
| 1514 / 1515 | TCP ok |
| HAProxy stats | 9 server `UP` |
| Agent | `ubuntu-04/05/06` `Active` |

## 13. Simulasi HA

```bash
vip_holder() { for ip in 110 120 130; do ssh root@10.20.20.$ip 'ip -br addr show ens4 | grep -q "10.20.20.200/" && hostname'; done | tr '\n' ' '; }
endpoints() {
  printf 'dash=%s ' "$(curl -sk -o /dev/null -w '%{http_code}' --connect-timeout 5 https://10.20.20.200/)"
  printf 'api=%s ' "$(curl -sk -o /dev/null -w '%{http_code}' --connect-timeout 5 https://10.20.20.200:55000/)"
  timeout 5 bash -c '</dev/tcp/10.20.20.200/1514' 2>/dev/null && printf '1514=ok ' || printf '1514=FAIL '
  timeout 5 bash -c '</dev/tcp/10.20.20.200/1515' 2>/dev/null && printf '1515=ok\n' || printf '1515=FAIL\n'
}

# a) keepalived ubuntu-01 mati
ssh root@10.20.20.110 'systemctl stop keepalived'; sleep 8; vip_holder; endpoints
ssh root@10.20.20.110 'systemctl start keepalived'; sleep 8; vip_holder

# b) haproxy ubuntu-01 lalu ubuntu-02 mati
ssh root@10.20.20.110 'systemctl stop haproxy'; sleep 8; vip_holder; endpoints
ssh root@10.20.20.120 'systemctl stop haproxy'; sleep 8; vip_holder; endpoints
ssh root@10.20.20.110 'systemctl start haproxy'; ssh root@10.20.20.120 'systemctl start haproxy'; sleep 10; vip_holder; endpoints

# c) satu backend dashboard mati, VIP tidak pindah
ssh root@10.20.20.130 'systemctl stop wazuh-dashboard'; sleep 12; endpoints
curl -s 'http://10.20.20.200:8404/stats;csv' | grep dashboard-3 | cut -d, -f1,2,18
ssh root@10.20.20.130 'systemctl start wazuh-dashboard'
```

| Skenario | Hasil uji |
| --- | --- |
| a) stop keepalived 01 | VIP ke ubuntu-02, semua endpoint ok; kembali ke 01 setelah start |
| b) stop haproxy 01 | VIP ke ubuntu-02 |
| b) stop haproxy 01 + 02 | VIP ke ubuntu-03 |
| b) restore | VIP kembali ke ubuntu-01 |
| c) stop dashboard-3 | VIP tetap, dashboard `302`, `dashboard-3 DOWN`, `UP` lagi sekitar 20 detik setelah start |

Selama uji tidak pernah ada dua node yang memegang VIP bersamaan.

Jika `wazuh-manager` di ubuntu-01 mati, VIP pindah ke worker, tetapi fungsi master hilang sampai manager-1 pulih atau worker dipromosikan (bagian 14).

## 14. Promosi, Failback, dan Switchover Master

Wazuh hanya mengenal satu master dan tidak memilih master baru sendiri. Promosi dipicu operator setelah memastikan
master memang mati. Jalankan dari node yang hidup (contoh: ubuntu-02). Fungsi bantu:

```bash
# set_role <ip> <master|worker> <ip-master>: ubah peran node dan alamat master, lalu restart manager
set_role() { ssh root@$1 "set -e
  cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak.promote.\$(date +%F-%H%M%S)
  sed -i -E 's#<node_type>(master|worker)</node_type>#<node_type>$2</node_type>#; s#<node>[^<]*</node>#<node>$3</node>#' /var/ossec/etc/ossec.conf
  systemctl restart wazuh-manager || { systemctl stop wazuh-manager; sleep 5; systemctl start wazuh-manager; }
  systemctl is-active wazuh-manager"; }

# hap <state> <n...>: set backend manager-n/dashboard-n ke maint atau ready di HAProxy node ini
hap() { s=$1; shift; for n in "$@"; do for b in wazuh_manager_events/manager-$n wazuh_manager_api/manager-$n \
  wazuh_master_api/manager-$n wazuh_dashboard_https/dashboard-$n; do
  python3 -c "import socket,sys; c=socket.socket(socket.AF_UNIX); c.connect('/run/haproxy/admin.sock'); c.sendall(sys.argv[1].encode()+b'\n'); print(c.recv(4096).decode().strip() or 'ok')" "set server $b state $s"
done; done; }
```

### 14.1 Promosi ubuntu-02 (ubuntu-01 mati)

```bash
hap maint 1; ssh root@10.20.20.130 "$(declare -f hap); hap maint 1"   # master lama tidak menerima trafik saat menyala
set_role 10.20.20.120 master 10.20.20.120
set_role 10.20.20.130 worker 10.20.20.120
```

Samakan password API di master baru. Worker meneruskan autentikasi API ke master, sedangkan `rbac.db` lokal tiap
node tidak disinkronkan dan installer hanya mengganti password di master, sehingga master baru masih memakai
kredensial bawaan dan menolak password dashboard:

```bash
ssh root@10.20.20.120 'bash -s' <<'EOF'
API=https://10.20.20.120:55000
for U in wazuh wazuh-wui; do
  PW=$(tar -xOf /root/wazuh-cluster/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt \
       | grep -A1 "api_username: '$U'" | sed -n "s/.*api_password: '\(.*\)'.*/\1/p")
  if curl -sk -o /dev/null -w '%{http_code}' -u "$U:$PW" -X POST "$API/security/user/authenticate?raw=true" | grep -q 200; then
    echo "$U sudah benar"; continue
  fi
  T=$(curl -sk -u "$U:$U" -X POST "$API/security/user/authenticate?raw=true")   # kredensial bawaan
  ID=$(curl -sk -H "Authorization: Bearer $T" "$API/security/users?search=$U" \
       | python3 -c 'import json,sys; print([u["id"] for u in json.load(sys.stdin)["data"]["affected_items"] if u["username"]==sys.argv[1]][0])' "$U")
  curl -sk -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -X PUT "$API/security/users/$ID" \
       -d "{\"password\":\"$PW\"}" | grep -o '"total_affected_items": [0-9]*'
done
EOF

ssh root@10.20.20.120 '/var/ossec/bin/cluster_control -l; /var/ossec/bin/agent_control -lc'
```

Hasil yang diharapkan: `manager-2 master`, `manager-3 worker`, ketiga agent `Active`, VIP di ubuntu-02 (bonus master),
dan menu Wazuh di dashboard terhubung lewat `VIP:55001` tanpa mengubah `wazuh.yml`.

### 14.2 ubuntu-01 menyala kembali

ubuntu-01 masih berkonfigurasi master. VIP tetap di ubuntu-02 (tanpa bonus) dan backend-nya `maint`, tetapi segera
jadikan worker, lalu aktifkan kembali backend-nya:

```bash
set_role 10.20.20.110 worker 10.20.20.120
hap ready 1; ssh root@10.20.20.130 "$(declare -f hap); hap ready 1"; ssh root@10.20.20.110 "$(declare -f hap); hap ready 1"
ssh root@10.20.20.120 '/var/ossec/bin/cluster_control -l'   # manager-1 worker
```

### 14.3 Failback ke ubuntu-01 (opsional)

```bash
set_role 10.20.20.110 master 10.20.20.110
set_role 10.20.20.120 worker 10.20.20.110
set_role 10.20.20.130 worker 10.20.20.110
```

Password API di ubuntu-01 sudah benar sejak instalasi. VIP kembali ke ubuntu-01 karena bonus master ikut pindah.

### 14.4 Switchover terencana (semua node hidup)

Untuk memindahkan peran master sebelum pemeliharaan, misalnya ke ubuntu-03: jalankan `set_role` master pada
ubuntu-03 dan worker pada dua node lain dengan alamat `10.20.20.130`, lalu samakan password API seperti 14.1 dengan
`API=https://10.20.20.130:55000`. Tidak perlu `hap maint` karena tidak ada node mati. Selama manager di-restart, VIP
dapat berpindah sementara sekitar 15 detik.

Padanan otomatisnya: `ansible-playbook promote.yml -e new_master=<node>`.

## 15. Simulasi Deteksi Agent

Menulis event auth palsu ke journald di agent via `logger`. Tidak ada exploit.

```bash
MARKER="WAZUH_SIM_$(date +%Y%m%d_%H%M%S)"
echo "$MARKER"

idx=4
for ip in 10.20.20.210 10.20.20.220 10.20.20.230; do
  ssh root@$ip "
    set -e
    host=\$(hostname)
    src=203.0.113.${idx}
    for n in 1 2 3 4 5 6 7 8; do
      logger -p authpriv.warning -t sshd \"Failed password for invalid user wazuhsim from \${src} port 40\${n} ssh2 ${MARKER} \${host}\"
    done
    logger -p authpriv.warning -t sudo \"wazuhsim : 3 incorrect password attempts ; TTY=pts/0 ; PWD=/root ; USER=root ; COMMAND=/bin/id ${MARKER} \${host}\"
    logger -p authpriv.info -t su \"FAILED SU (to root) wazuhsim on pts/0 ${MARKER} \${host}\"
  "
  idx=$((idx+1))
done
```

Panduan lama memakai `\\${src}`, `\\${n}`, dan `\\${host}`. Di bash, penulisan itu menghasilkan `unexpected EOF while looking for matching '"'` dan tidak ada event yang terkirim. Blok di atas sudah diperbaiki.

Tunggu 60 detik, lalu jalankan:

```bash
ADMIN_PASS=$(tar -xOf /root/wazuh-cluster/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | awk -F"'" "/indexer_username: 'admin'/{getline; print \$2}")

curl -sk -u admin:"$ADMIN_PASS" -H 'Content-Type: application/json' \
  'https://10.20.20.110:9200/wazuh-alerts-*/_search?pretty' \
  -d '{"size":0,"query":{"query_string":{"query":"\"'"$MARKER"'\""}},"aggs":{"agent":{"terms":{"field":"agent.name"}},"rule":{"terms":{"field":"rule.id"}}}}'
```

Hasil uji (sama pada cluster manual dan Ansible):

| Rule | Level | Jumlah | Deskripsi |
| --- | --- | --- | --- |
| 5710 | 5 | 21 | sshd: Attempt to login using a non-existent user |
| 5712 | 10 | 3 | sshd: brute force trying to get access to the system. Non existent user. |
| 5404 | 10 | 3 | Three failed attempts to run sudo |
| 5301 | 5 | 3 | User missed the password to change UID (user id). |

Total 30 alert, 10 per agent.

## 16. Operasional Singkat

- Restart manager satu node per satu node, jangan bersamaan:
  ```bash
  for host in 10.20.20.110 10.20.20.120 10.20.20.130; do
    ssh root@$host 'systemctl restart wazuh-manager filebeat && systemctl is-active wazuh-manager filebeat'
    sleep 15
  done
  ```
- Log: `/var/ossec/logs/ossec.log`, `/var/log/wazuh-indexer/wazuh-indexer-cluster.log`, `journalctl -u wazuh-dashboard|haproxy|keepalived`, `/var/log/wazuh-install.log`.
- Password: `tar -xOf /root/wazuh-cluster/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt`.
