# Wazuh HA Cluster 
 
Playbook ansible deploy wazuh dengan skenario clustering untuk mencapai high availability, menggunakan bantuan haproxy sebagai load balancer dan keepalived sebagai vrrp.
 
 ## Environment Pengujian
 
| Node | IP (`ens3`) | IP (`ens4`) | Peran |
| --- | --- | --- | --- |
| ubuntu-01 | 192.168.10.110 | 10.20.20.110 | indexer-1, manager-1 (master), dashboard-1:8443, Filebeat, HAProxy, Keepalived prio 150 |
| ubuntu-02 | 192.168.10.120 | 10.20.20.120 | indexer-2, manager-2 (worker), dashboard-2:8443, Filebeat, HAProxy, Keepalived prio 140 |
| ubuntu-03 | 192.168.10.130 | 10.20.20.130 | indexer-3, manager-3 (worker), dashboard-3:8443, Filebeat, HAProxy, Keepalived prio 130 |
| ubuntu-04 | 192.168.10.210 | 10.20.20.210 | wazuh-agent |
| ubuntu-05 | 192.168.10.220 | 10.20.20.220 | wazuh-agent |
| ubuntu-06 | 192.168.10.230 | 10.20.20.230 | wazuh-agent |


## Network Segment
| Interface | Segmen | Fungsi |
| --- | --- | --- |
| `ens3` | 192.168.10.x | Access dan management: SSH|
| `ens4` | 10.20.20.x | Service: trafik Wazuh (cluster, indexer, agen, dashboard), VIP, HAProxy, dan VRRP Keepalived |


## Directory
 
```text
ansible/
├── ansible.cfg
├── inventory.ini
├── group_vars/all.yml
├── site.yml          # deploy + verify
├── destroy.yml       # destroy and clean cluster
├── promote.yml       # promosi worker jadi master (dijalankan operator)
├── tasks/
│   ├── api-passwords.yml        # samakan password API di master baru
│   ├── haproxy-server-state.yml # set backend maint/ready lewat admin socket
│   └── restart-manager.yml      # restart wazuh-manager, failover and recovry if timeout
├── templates/
│   ├── wazuh-config.yml.j2
│   ├── haproxy.cfg.j2
│   └── keepalived.conf.j2
└── artifacts/        # automatic build: wazuh-install.sh + wazuh-install-files.tar
```

### Port di VIP
 
| Port | Tujuan | Algoritma HAProxy |
| --- | --- | --- |
| 443 | dashboard-1/2/3:8443 | `balance source` |
| 1514 | manager-1/2/3:1514 (untuk agen) | `leastconn` |
| 1515 | authd di node yang lagi pegang VIP (tanpa HAProxy) | - |
| 55000 | API manager-1/2/3 | `balance source` (token API per node) |
| 55001 | API master saja (health check ke port cluster 1516) | `balance first` |
| 8404 | statistik HAProxy | - |
 
## Persiapan control host
 
Pengujian menggunakan `ansible-core 2.16.3` (package `ansible` bawaan Ubuntu 24.04 pada 30 November 2026)
 
```bash
apt-get update && apt-get install -y ansible
cd /root/ansible
ansible all -m ping -o
```
 
Pastikan SSH root tanpa password / passwordless ke semua `10.20.20.x` node yang akan di implementasi.

## Memilih versi Wazuh
 
Playbook ini mengandalkan metode assisted installation / bash script  `wazuh-install.sh`, yang memasang `wazuh-*=<versinya sendiri>-*` dari repo `packages.wazuh.com/4.x`. Masalahnya, URL seri (`packages.wazuh.com/4.14/wazuh-install.sh`) selalu berisi rilis terbaru di seri itu. Makanya secara bawaan playbook ini membangun installer sendiri dari tag rilis `wazuh-installation-assistant`, supaya versinya pasti sesuai yang k
 
```bash
ansible-playbook site.yml                   # Otomatis menggunakan versi terbaru
ansible-playbook site.yml -e wazuh_version=4.14.9         # Define agar menggunakan specific version
ansible-playbook site.yml -e wazuh_installer_source=file -e wazuh_installer_file=/root/wazuh-install-4.14.10.sh    ##  Define apabila menggunakan file installer sendiri
```

## Destroy

```bash
ansible-playbook destroy.yml   
```
## Variable pada playbook ini
 
| Variable | Default | Fungsinya |
| --- | --- | --- |
| `wazuh_version` | `4.14.10` | Versi Wazuh yang dipasang (server dan agen). Play `generate` akan gagal kalau versi `wazuh-install.sh` beda |
| `wazuh_installer_source` | `build` | `build`: bangun installer dari tag `v<wazuh_version>`; `url`: unduh dari `wazuh_installer_url`; `file`: salin dari `wazuh_installer_file` |
| `wazuh_agent_package_version` | `<wazuh_version>-1` | Versi paket `wazuh-agent` |
| `wazuh_vip` / `wazuh_vip_interface` | `10.20.20.200` / `ens4` | VIP untuk HAProxy/Keepalived |
| `wazuh_keepalived_interface` | `ens4` | Interface untuk VRRP dan peer route |
| `wazuh_keepalived_peer_guard` | `false` | Kalau `true`, health check anti split-brain dari lab lama (ens3/ens4 satu segmen) aktif. Efek sampingnya: stop keepalived saja di ubuntu-01 bikin tidak ada node yang pegang VIP |
| `wazuh_keepalived_master_weight` | `60` | Bonus prioritas untuk master yang sah. Harus lebih besar dari selisih priority antar-node |
| `wazuh_data_disk` | `/dev/vdb` | Disk data indexer |
| `wazuh_manage_data_disk` | `true` | Format/mount `/dev/vdb`, dan wipe saat destroy |
| `wazuh_index_replica_count` | `1` | Jumlah replica untuk `wazuh-states-*`, `wazuh-monitoring-*`, `wazuh-statistics-*` |
 
  
Versi yang sudah pernah diuji:
- 4.14.9
- 4.14.10
- 4.14.11

OS Distro Version:
- Ubuntu 24.04
- Ubuntu 20.04


## Promosi master
 
Wazuh cuma mendukung satu master dan tidak akan memilih master baru sendiri. Jadi kalau master mati dan memutuskan untuk mempromosikan worker.
 
```bash
ansible-playbook promote.yml -e new_master=ubuntu-02   # master lama mati (Misalkan manager master nya ubuntu-01)
ansible-playbook promote.yml -e new_master=ubuntu-02   # ulangi segera setelah master lama menyala (Apabila ubuntu-01 sebagai manager master hidup kembali, apply ulang agar ubuntu-01 menjadi worker)
ansible-playbook promote.yml -e new_master=ubuntu-01   # failback (apabila ingin merubah kembali master ke ubuntu-01)
ansible-playbook promote.yml -e new_master=ubuntu-03   # (promote master bisa dilakukan kapanpun, misal memang ingin dipindahkan ke ubuntu-03 karena ada maintenance pada ubuntu-01 / ubuntu-02)
```
 
Yang dikerjakan `promote.yml`:
 
1. Melewati manager yang SSH-nya tidak menjawab.
2. Menandai backend node itu `maint` di HAProxy node yang hidup.
3. Mengubah `ossec.conf` di master baru dan worker.
4. Menyamakan password API di master baru.
5. Memverifikasi cluster dan UUID manager lewat `VIP:55001` pakai kredensial dashboard.
Langkah password itu perlu karena worker meneruskan autentikasi API ke master, sementara `rbac.db` lokal di worker tidak disinkronkan dan masih berisi kredensial bawaan. Installer cuma mengganti password di master.
 
### Dashboard otomatis ikut master
 
Plugin Wazuh di dashboard (`wazuh.yml`) diarahkan ke `https://<VIP>:55001`. Frontend HAProxy `wazuh_master_api` hanya meneruskan ke manager yang membuka port cluster 1516, alias master saat ini. Jadi setelah promosi, dashboard langsung ikut master baru tanpa ubah konfigurasi atau restart apa pun.
 
> selama belum ada master (jika master mati dan belum worker yang dipromosikan), sebagian menu di wazuh dashboard tidak akan bekerja dan fitur administratif lainnya seperti enrollment agent baru tidak dapat dilakukan
 
## Deploy
 
```bash
ansible-playbook site.yml
```
 
Urutannya: `preflight -> common -> generate -> distribute -> indexer -> start-cluster -> manager (serial 1) -> dashboard (serial 1) -> lb -> agent -> replicas -> verify`.
 
Kalau mau jalankan per tahap, pakai `--tags`:
 
```bash
ansible-playbook site.yml --tags <tag>
```
 
Tag yang tersedia: `preflight`, `common`, `generate`, `distribute`, `indexer`, `start-cluster`, `manager`, `dashboard`, `lb`, `agent`, `replicas`, `verify`.
 
### Hasil uji
 
- **v1, 4.14.10 (16 November):** deploy dari VM bersih `failed=0` dalam 1.801 detik. Dijalankan ulang 78 detik, dan hanya 1 dari 191 task yang `changed` (render `config.yml`, tidak berdampak karena `generate` dijaga `creates`).
- **v2, 4.14.9 (29 November):** deploy penuh berhasil (3 manager 4.14.9, 3 agen Active, dashboard VIP 302). `--tags manager,lb` dan `--tags dashboard,lb` dijalankan ulang dengan `changed=0`. Promosi master (F8) 62 detik, rejoin 38 detik, failback 73 detik, semuanya rc=0.
## Destroy
 
```bash
ansible-playbook destroy.yml
rm -f artifacts/*   # supaya deploy berikutnya bikin certificate/password baru
```
 
## Cek manual
 
Kalau mau memastikan sendiri semuanya sehat:
 
```bash
ADMIN_PASS=$(tar -xOf artifacts/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | awk -F"'" "/indexer_username: 'admin'/{getline; print \$2}")
curl -sk -u admin:"$ADMIN_PASS" https://10.20.20.110:9200/_cluster/health?pretty
ssh root@10.20.20.110 '/var/ossec/bin/cluster_control -l; /var/ossec/bin/agent_control -lc'
curl -skI https://10.20.20.200/ | head -2
curl -s 'http://10.20.20.200:8404/stats;csv' | grep -E 'manager-|dashboard-' | cut -d, -f1,2,18
getent hosts manager-2                       # harus 10.20.20.120
apt-mark showhold                            # paket Wazuh
```
 
Untuk simulasi HA dan deteksi, lihat bagian 13 dan 15 di panduan manual.
 
## Bedanya dengan `wazuh-ansible-poc`
 
| Area | Lama | Baru |
| --- | --- | --- |
| Inventory | 10.10.10.11-16, `ens3`, VIP 10.10.10.200 | 10.20.20.x, `ens4`, VIP 10.20.20.200 |
| Versi | Ikut installer `4.14` (terakhir 4.14.5), agent ikut versi terbaru di repo | `wazuh_version` yang menentukan installer (dibangun dari tag) dan agent; paket di-hold |
| Dashboard API | `wazuh.yml` ke IP master | `wazuh.yml` ke `VIP:55001`, ikut master |
| Promosi master | Manual per node (panduan bagian 14) | Cukup `promote.yml` |
| HAProxy API | `balance leastconn`: token API lewat VIP ditolak (`Invalid token`) | `balance source` |
| Keepalived | Health check peer-guard selalu aktif, tanpa `weight` | Guard opsional (default off), `weight -200`, ada bonus prioritas untuk master sehingga VIP ikut master |
| destroy.yml | `/dev/vdb` tidak di-wipe, data indexer lama tertinggal | `wipefs -a /dev/vdb` |
| Fitur | FIM, Telegram, network discovery, banner SCA, auditd | Dihapus |
 
