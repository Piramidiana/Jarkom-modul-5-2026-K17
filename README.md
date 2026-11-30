# Laporan Praktikum Jaringan Komputer – Modul 5 "Operation Geofront"

| Kelompok | Nama | NRP | Soal |
|---|---|---|---|
| K-17 | Dian Piramidiana Rachmatika | 5027251031 | 1–9 dan 11 |
| K-17 | Jude Athala Yazid Sari | 5027251098 | 10 dan 12–20 |

Bagian laporan ini mencakup soal 1–9 dan 11. Soal 10 dan 12–20 dilaporkan oleh Jude.

Isi repositori: `Subnetting Modul 5 - K17.xlsx` (spreadsheet subnetting), `artefak/` (tabel VLSM dan pohon IP), `skrip/` (konfigurasi dan skrip tiap router dan node), dan `dokumentasi/` (screenshot pengujian).

Spreadsheet subnetting: [Subnetting Modul 5 - K17](https://docs.google.com/spreadsheets/d/1QEh7FSF4SMWE6NrtgboxFsyxK3IPM8LNDhDZa9JRVzo/edit)

Seluruh topologi dikerjakan di GNS3 dengan blok alamat 10.72.0.0/16 untuk 17 LAN dan 16 link router ke router. Gendou menjadi akar pohon dan satu-satunya router yang tersambung ke NAT1.

## Daftar isi

1. [VLSM dan pohon IP](#soal-1--vlsm-dan-pohon-ip)
2. [IP interface router](#soal-2--ip-interface-router)
3. [Routing statis](#soal-3--routing-statis)
4. [NAT di Gendou](#soal-4--nat-di-gendou)
5. [Firewall di Gendou](#soal-5--firewall-di-gendou)
6. [IP node](#soal-6--ip-node)
7. [Pesan Lilith ke MAGI](#soal-7--pesan-lilith-ke-magi)
8. [Layanan TCP Pen-Pen dan Tokyo3-Core](#soal-8--layanan-tcp-pen-pen-dan-tokyo3-core)
9. [Perbaikan routing di Shigeru](#soal-9--perbaikan-routing-di-shigeru)
11. [Magi-Casper tidak bisa di-ping](#soal-11--magi-casper-tidak-bisa-di-ping)

---

## Soal 1 – VLSM dan pohon IP

### Perhitungan

Prefix induk 10.72.0.0/16.

1. Setiap LAN membutuhkan jumlah host ditambah satu alamat untuk gateway router. Ukuran blok adalah pangkat dua terkecil yang memuat kebutuhan itu beserta alamat network dan broadcast.
2. Setiap link antar-router membutuhkan dua alamat sehingga memakai blok /30.
3. Semua subnet diurutkan dari blok terbesar ke terkecil. Untuk ukuran yang sama, LAN didahulukan dari link, lalu mengikuti urutan pada tabel host. Alokasi berjalan dari 10.72.0.0 ke atas tanpa celah dan tanpa tumpang tindih.
4. Gateway adalah alamat usable pertama. Pada link, router yang lebih dekat ke Gendou memakai alamat pertama dan router di bawahnya memakai alamat kedua.
5. Terpakai = jumlah host + 1 gateway. Sisa = alamat usable − terpakai.

Alokasi berakhir di 10.72.4.171, sehingga seluruh 33 subnet muat dalam 10.72.0.0/16.

### Contoh perhitungan: Switch-Lab (Ritsuko)

Host yang tersambung: Entry-Plug = 3 dan Dummy-Plug = 2, total 5 host. Ditambah 1 alamat gateway menjadi 6 alamat terpakai. Dengan alamat network dan broadcast, dibutuhkan 8 alamat sehingga blok yang dipakai adalah /29 (2³ = 8, usable 6).

Dari urutan alokasi, subnet ini mendapat 10.72.4.48/29: network 10.72.4.48, gateway 10.72.4.49, host 10.72.4.50 sampai 10.72.4.54, broadcast 10.72.4.55. Terpakai 6 dan sisa 0.

### Tabel VLSM

| No | Subnet | Isi | Network/Prefix | Gateway | Broadcast | Terpakai | Sisa |
|---:|---|---|---|---|---|---:|---:|
| 1 | LAN Switch-Quarters (Rei) | Quarters=500 | 10.72.0.0/23 | 10.72.0.1 | 10.72.1.255 | 501 | 9 |
| 2 | LAN Switch-Comm (Hikari) | Comm-Net=200 | 10.72.2.0/24 | 10.72.2.1 | 10.72.2.255 | 201 | 53 |
| 3 | LAN Switch-Hangar (Yui) | Hangar-Crew=100 | 10.72.3.0/25 | 10.72.3.1 | 10.72.3.127 | 101 | 25 |
| 4 | LAN Switch-Bunker (Kensuke) | Sachiel=55 | 10.72.3.128/26 | 10.72.3.129 | 10.72.3.191 | 56 | 6 |
| 5 | LAN Switch-Medic (Maya) | Pen-Pen=1 + Medic-Bay=25 | 10.72.3.192/27 | 10.72.3.193 | 10.72.3.223 | 27 | 3 |
| 6 | LAN Switch-Relay (Kaworu) | Relay-Node=25 | 10.72.3.224/27 | 10.72.3.225 | 10.72.3.255 | 26 | 4 |
| 7 | LAN Switch-Garden (Shinji) | Garden-Staff=14 | 10.72.4.0/27 | 10.72.4.1 | 10.72.4.31 | 15 | 15 |
| 8 | LAN Switch-Dock (Mari) | Dock-Crew=12 | 10.72.4.32/28 | 10.72.4.33 | 10.72.4.47 | 13 | 1 |
| 9 | LAN Switch-Lab (Ritsuko) | Entry-Plug=3 + Dummy-Plug=2 | 10.72.4.48/29 | 10.72.4.49 | 10.72.4.55 | 6 | 0 |
| 10 | LAN Switch-Terminal (Fuyutsuki) | Magi-Casper=1 + Magi-Balthasar=1 + Magi-Melchior=1 | 10.72.4.56/29 | 10.72.4.57 | 10.72.4.63 | 4 | 2 |
| 11 | LAN Switch-Cage (Misato) | Unit-01=1 + Unit-02=1 + Unit-00=1 | 10.72.4.64/29 | 10.72.4.65 | 10.72.4.71 | 4 | 2 |
| 12 | LAN Switch-Dogma (Toji) | Lilith=1 + Adam=1 | 10.72.4.72/29 | 10.72.4.73 | 10.72.4.79 | 3 | 3 |
| 13 | LAN Switch-Monolith (Shigeru) | Zeruel=1 + Armisael=1 | 10.72.4.80/29 | 10.72.4.81 | 10.72.4.87 | 3 | 3 |
| 14 | LAN Switch-Radar (Makoto) | Radar-Array=4 | 10.72.4.88/29 | 10.72.4.89 | 10.72.4.95 | 5 | 1 |
| 15 | LAN Switch-Archive (Asuka) | Archive-Vault=1 | 10.72.4.96/30 | 10.72.4.97 | 10.72.4.99 | 2 | 0 |
| 16 | LAN Switch-Intel (Kaji) | Spy=1 | 10.72.4.100/30 | 10.72.4.101 | 10.72.4.103 | 2 | 0 |
| 17 | LAN Switch-Cmd (Gendou) | Tokyo3-Core=1 | 10.72.4.104/30 | 10.72.4.105 | 10.72.4.107 | 2 | 0 |
| 18 | Link Rei-Yui | 2 router | 10.72.4.108/30 | 10.72.4.109 | 10.72.4.111 | 2 | 0 |
| 19 | Link Hikari-Gendou | 2 router | 10.72.4.112/30 | 10.72.4.113 | 10.72.4.115 | 2 | 0 |
| 20 | Link Yui-Gendou | 2 router | 10.72.4.116/30 | 10.72.4.117 | 10.72.4.119 | 2 | 0 |
| 21 | Link Kensuke-Asuka | 2 router | 10.72.4.120/30 | 10.72.4.121 | 10.72.4.123 | 2 | 0 |
| 22 | Link Maya-Fuyutsuki | 2 router | 10.72.4.124/30 | 10.72.4.125 | 10.72.4.127 | 2 | 0 |
| 23 | Link Kaworu-Hikari | 2 router | 10.72.4.128/30 | 10.72.4.129 | 10.72.4.131 | 2 | 0 |
| 24 | Link Shinji-Yui | 2 router | 10.72.4.132/30 | 10.72.4.133 | 10.72.4.135 | 2 | 0 |
| 25 | Link Mari-Yui | 2 router | 10.72.4.136/30 | 10.72.4.137 | 10.72.4.139 | 2 | 0 |
| 26 | Link Ritsuko-Asuka | 2 router | 10.72.4.140/30 | 10.72.4.141 | 10.72.4.143 | 2 | 0 |
| 27 | Link Fuyutsuki-Gendou | 2 router | 10.72.4.144/30 | 10.72.4.145 | 10.72.4.147 | 2 | 0 |
| 28 | Link Misato-Gendou | 2 router | 10.72.4.148/30 | 10.72.4.149 | 10.72.4.151 | 2 | 0 |
| 29 | Link Toji-Fuyutsuki | 2 router | 10.72.4.152/30 | 10.72.4.153 | 10.72.4.155 | 2 | 0 |
| 30 | Link Shigeru-Gendou | 2 router | 10.72.4.156/30 | 10.72.4.157 | 10.72.4.159 | 2 | 0 |
| 31 | Link Makoto-Shigeru | 2 router | 10.72.4.160/30 | 10.72.4.161 | 10.72.4.163 | 2 | 0 |
| 32 | Link Asuka-Gendou | 2 router | 10.72.4.164/30 | 10.72.4.165 | 10.72.4.167 | 2 | 0 |
| 33 | Link Kaji-Gendou | 2 router | 10.72.4.168/30 | 10.72.4.169 | 10.72.4.171 | 2 | 0 |

Tabel yang sama tersedia di [artefak/tabel-vlsm.md](artefak/tabel-vlsm.md) dan pada spreadsheet subnetting (tab *Pembagian IP - VLSM*).

![Tabel VLSM pada spreadsheet](dokumentasi/JARKOM5_01_tabel-vlsm.png)

### Pohon IP

Jalur Dummy-Plug ke Armisael ditandai merah: Switch-Lab (10.72.4.48/29), link Ritsuko–Asuka (10.72.4.140/30), link Asuka–Gendou (10.72.4.164/30), link Gendou–Shigeru (10.72.4.156/30), lalu Switch-Monolith (10.72.4.80/29).

![Pohon IP](dokumentasi/JARKOM5_01_pohon-ip.png)

Berkas yang dapat disunting: [artefak/pohon-ip.drawio](artefak/pohon-ip.drawio).

Topologi GNS3 yang dibangun:

![Topologi GNS3](dokumentasi/JARKOM5_01_topologi-gns3.png)

---

## Soal 2 – IP interface router

### Aturan penomoran

- `eth0` terhubung ke router induk dan memakai alamat kedua pada link /30. Pada Gendou, `eth0` terhubung ke NAT1 dan mendapat alamat dari DHCP.
- `eth1` adalah gateway LAN dan memakai alamat usable pertama.
- `eth2` dan seterusnya terhubung ke router anak, diurutkan menurut jaringan link masing-masing, dan memakai alamat pertama pada link.

### Tabel IP router

| Router | Interface | IP/Prefix | Tersambung ke |
|---|---|---|---|
| Gendou | eth0 | DHCP (NAT1) | NAT1 |
| Gendou | eth1 | 10.72.4.105/30 | LAN Switch-Cmd |
| Gendou | eth2 | 10.72.4.113/30 | link ke Hikari |
| Gendou | eth3 | 10.72.4.117/30 | link ke Yui |
| Gendou | eth4 | 10.72.4.145/30 | link ke Fuyutsuki |
| Gendou | eth5 | 10.72.4.149/30 | link ke Misato |
| Gendou | eth6 | 10.72.4.157/30 | link ke Shigeru |
| Gendou | eth7 | 10.72.4.165/30 | link ke Asuka |
| Gendou | eth8 | 10.72.4.169/30 | link ke Kaji |
| Hikari | eth0 | 10.72.4.114/30 | link ke Gendou |
| Hikari | eth1 | 10.72.2.1/24 | LAN Switch-Comm |
| Hikari | eth2 | 10.72.4.129/30 | link ke Kaworu |
| Kaworu | eth0 | 10.72.4.130/30 | link ke Hikari |
| Kaworu | eth1 | 10.72.3.225/27 | LAN Switch-Relay |
| Yui | eth0 | 10.72.4.118/30 | link ke Gendou |
| Yui | eth1 | 10.72.3.1/25 | LAN Switch-Hangar |
| Yui | eth2 | 10.72.4.109/30 | link ke Rei |
| Yui | eth3 | 10.72.4.133/30 | link ke Shinji |
| Yui | eth4 | 10.72.4.137/30 | link ke Mari |
| Rei | eth0 | 10.72.4.110/30 | link ke Yui |
| Rei | eth1 | 10.72.0.1/23 | LAN Switch-Quarters |
| Shinji | eth0 | 10.72.4.134/30 | link ke Yui |
| Shinji | eth1 | 10.72.4.1/27 | LAN Switch-Garden |
| Mari | eth0 | 10.72.4.138/30 | link ke Yui |
| Mari | eth1 | 10.72.4.33/28 | LAN Switch-Dock |
| Asuka | eth0 | 10.72.4.166/30 | link ke Gendou |
| Asuka | eth1 | 10.72.4.97/30 | LAN Switch-Archive |
| Asuka | eth2 | 10.72.4.121/30 | link ke Kensuke |
| Asuka | eth3 | 10.72.4.141/30 | link ke Ritsuko |
| Kensuke | eth0 | 10.72.4.122/30 | link ke Asuka |
| Kensuke | eth1 | 10.72.3.129/26 | LAN Switch-Bunker |
| Ritsuko | eth0 | 10.72.4.142/30 | link ke Asuka |
| Ritsuko | eth1 | 10.72.4.49/29 | LAN Switch-Lab |
| Kaji | eth0 | 10.72.4.170/30 | link ke Gendou |
| Kaji | eth1 | 10.72.4.101/30 | LAN Switch-Intel |
| Misato | eth0 | 10.72.4.150/30 | link ke Gendou |
| Misato | eth1 | 10.72.4.65/29 | LAN Switch-Cage |
| Shigeru | eth0 | 10.72.4.158/30 | link ke Gendou |
| Shigeru | eth1 | 10.72.4.81/29 | LAN Switch-Monolith |
| Shigeru | eth2 | 10.72.4.161/30 | link ke Makoto |
| Makoto | eth0 | 10.72.4.162/30 | link ke Shigeru |
| Makoto | eth1 | 10.72.4.89/29 | LAN Switch-Radar |
| Fuyutsuki | eth0 | 10.72.4.146/30 | link ke Gendou |
| Fuyutsuki | eth1 | 10.72.4.57/29 | LAN Switch-Terminal |
| Fuyutsuki | eth2 | 10.72.4.125/30 | link ke Maya |
| Fuyutsuki | eth3 | 10.72.4.153/30 | link ke Toji |
| Maya | eth0 | 10.72.4.126/30 | link ke Fuyutsuki |
| Maya | eth1 | 10.72.3.193/27 | LAN Switch-Medic |
| Toji | eth0 | 10.72.4.154/30 | link ke Fuyutsuki |
| Toji | eth1 | 10.72.4.73/29 | LAN Switch-Dogma |

### Konfigurasi

Skrip tiap router ada di `skrip/router/<Router>/soal_2.sh` (untuk Gendou, bagian soal 2 pada `gendo.sh`). Isinya mengaktifkan IP forwarding dan memberi alamat pada tiap interface:

```sh
sysctl -w net.ipv4.ip_forward=1
ip addr flush dev ethX; ip addr add <ip>/<prefix> dev ethX; ip link set ethX up
```

Container GNS3 mempertahankan isi filesystem setelah Reload, tetapi proses dan aturan iptables hilang. Karena itu setiap konfigurasi dijalankan dari baris `up` di `/etc/network/interfaces`. Pada router, baris tersebut memanggil `/root/startup.sh`, yang menjalankan `soal_*.sh` secara berurutan (Gendou menjalankan `gendo.sh`). Berkas `interfaces`, `startup.sh`, dan skrip pendukung tiap router ada di folder `skrip/router/`.

### Pengujian

Perintah di setiap router: menampilkan hostname, alamat interface, lalu ping ke router tetangga.

```sh
bash /root/bukti_2.sh
```

Gendou:

![Gendou](dokumentasi/JARKOM5_02_Gendou.png)

Hikari:

![Hikari](dokumentasi/JARKOM5_02_Hikari.png)

Kaworu:

![Kaworu](dokumentasi/JARKOM5_02_Kaworu.png)

Yui:

![Yui](dokumentasi/JARKOM5_02_Yui.png)

Rei:

![Rei](dokumentasi/JARKOM5_02_Rei.png)

Shinji:

![Shinji](dokumentasi/JARKOM5_02_Shinji.png)

Mari:

![Mari](dokumentasi/JARKOM5_02_Mari.png)

Asuka:

![Asuka](dokumentasi/JARKOM5_02_Asuka.png)

Kensuke:

![Kensuke](dokumentasi/JARKOM5_02_Kensuke.png)

Ritsuko:

![Ritsuko](dokumentasi/JARKOM5_02_Ritsuko.png)

Kaji:

![Kaji](dokumentasi/JARKOM5_02_Kaji.png)

Misato:

![Misato](dokumentasi/JARKOM5_02_Misato.png)

Shigeru:

![Shigeru](dokumentasi/JARKOM5_02_Shigeru.png)

Makoto:

![Makoto](dokumentasi/JARKOM5_02_Makoto.png)

Fuyutsuki:

![Fuyutsuki](dokumentasi/JARKOM5_02_Fuyutsuki.png)

Maya:

![Maya](dokumentasi/JARKOM5_02_Maya.png)

Toji:

![Toji](dokumentasi/JARKOM5_02_Toji.png)

---

## Soal 3 – Routing statis

### Prinsip

- Router selain Gendou memakai default route ke router induknya, ditambah rute spesifik ke LAN dan link yang berada di bawah tiap anaknya.
- Gendou tidak punya induk. Default route-nya berasal dari DHCP pada `eth0` (NAT1), dan ia memiliki rute statis ke tiap subtree melalui anak-anaknya.
- Untuk tiap next hop, rute terdiri dari semua LAN di subtree anak tersebut ditambah link di bawah anak itu. Rute digabung hanya bila penggabungannya tepat tanpa meluaskan jangkauan. Satu-satunya penggabungan adalah 10.72.4.80/28 (Switch-Monolith 10.72.4.80/29 dan Switch-Radar 10.72.4.88/29 di bawah Shigeru).
- Default route selalu naik ke induk dan rute spesifik selalu turun ke anak, sehingga tidak terbentuk loop.

### Rute Gendou (24 rute statis dan default dari DHCP)

| Tujuan | Next hop | Lewat |
|---|---|---|
| 10.72.2.0/24 | 10.72.4.114 | Hikari |
| 10.72.3.224/27 | 10.72.4.114 | Hikari |
| 10.72.4.128/30 | 10.72.4.114 | Hikari |
| 10.72.0.0/23 | 10.72.4.118 | Yui |
| 10.72.3.0/25 | 10.72.4.118 | Yui |
| 10.72.4.0/27 | 10.72.4.118 | Yui |
| 10.72.4.32/28 | 10.72.4.118 | Yui |
| 10.72.4.108/30 | 10.72.4.118 | Yui |
| 10.72.4.132/30 | 10.72.4.118 | Yui |
| 10.72.4.136/30 | 10.72.4.118 | Yui |
| 10.72.3.192/27 | 10.72.4.146 | Fuyutsuki |
| 10.72.4.56/29 | 10.72.4.146 | Fuyutsuki |
| 10.72.4.72/29 | 10.72.4.146 | Fuyutsuki |
| 10.72.4.124/30 | 10.72.4.146 | Fuyutsuki |
| 10.72.4.152/30 | 10.72.4.146 | Fuyutsuki |
| 10.72.4.64/29 | 10.72.4.150 | Misato |
| 10.72.4.80/28 | 10.72.4.158 | Shigeru |
| 10.72.4.160/30 | 10.72.4.158 | Shigeru |
| 10.72.3.128/26 | 10.72.4.166 | Asuka |
| 10.72.4.48/29 | 10.72.4.166 | Asuka |
| 10.72.4.96/30 | 10.72.4.166 | Asuka |
| 10.72.4.120/30 | 10.72.4.166 | Asuka |
| 10.72.4.140/30 | 10.72.4.166 | Asuka |
| 10.72.4.100/30 | 10.72.4.170 | Kaji |
| default | dari DHCP di eth0 | NAT1 |

### Rute router lain

| Router | Default route | Rute tambahan |
|---|---|---|
| Hikari | via 10.72.4.113 | 10.72.3.224/27 via 10.72.4.130 |
| Kaworu | via 10.72.4.129 | - |
| Yui | via 10.72.4.117 | 10.72.0.0/23 via 10.72.4.110; 10.72.4.0/27 via 10.72.4.134; 10.72.4.32/28 via 10.72.4.138 |
| Rei | via 10.72.4.109 | - |
| Shinji | via 10.72.4.133 | - |
| Mari | via 10.72.4.137 | - |
| Asuka | via 10.72.4.165 | 10.72.3.128/26 via 10.72.4.122; 10.72.4.48/29 via 10.72.4.142 |
| Kensuke | via 10.72.4.121 | - |
| Ritsuko | via 10.72.4.141 | - |
| Kaji | via 10.72.4.169 | - |
| Misato | via 10.72.4.149 | - |
| Shigeru | via 10.72.4.157 | 10.72.4.88/29 via 10.72.4.162 |
| Makoto | via 10.72.4.161 | - |
| Fuyutsuki | via 10.72.4.145 | 10.72.3.192/27 via 10.72.4.126; 10.72.4.72/29 via 10.72.4.154 |
| Maya | via 10.72.4.125 | - |
| Toji | via 10.72.4.153 | - |

Skrip: `skrip/router/<Router>/soal_3.sh` (Gendou: bagian soal 3 pada `gendo.sh`). Perintah yang dipakai adalah `ip route replace`, sehingga skrip dapat dijalankan berulang.

### Pengujian

Dari Armisael ke node di tiga cabang lain: Lilith, Sachiel, dan Comm-Net (perintah terlihat pada gambar).

![Armisael ping lintas cabang](dokumentasi/JARKOM5_03_armisael-ping-lintas-cabang.png)

---

## Soal 4 – NAT di Gendou

Seluruh jaringan internal 10.72.0.0/16 keluar ke internet melalui NAT1 dengan aturan berikut di Gendou (bagian dari `gendo.sh`):

```sh
iptables -t nat -C POSTROUTING -s 10.72.0.0/16 -o eth0 -j MASQUERADE 2>/dev/null || \
iptables -t nat -A POSTROUTING -s 10.72.0.0/16 -o eth0 -j MASQUERADE
```

`MASQUERADE` dipilih karena alamat `eth0` Gendou diperoleh dari DHCP dan dapat berubah. Aturan ditulis berdasarkan interface keluar (`-o eth0`) sehingga tidak bergantung pada alamat NAT1. Pemeriksaan `-C` mencegah aturan ganda bila skrip dijalankan ulang.

Setiap node memakai DNS 8.8.8.8 melalui baris `up echo "nameserver 8.8.8.8" > /etc/resolv.conf` pada `/etc/network/interfaces`.

### Pengujian

Armisael:

```sh
cat /etc/resolv.conf
ping -c 2 8.8.8.8
ping -c 2 deb.debian.org
```

![Armisael internet](dokumentasi/JARKOM5_04_armisael-internet.png)

Lilith:

```sh
cat /etc/resolv.conf
ping -c 2 8.8.8.8
ping -c 2 deb.debian.org
```

![Lilith internet](dokumentasi/JARKOM5_04_lilith-internet.png)

Gendou, aturan NAT beserta penghitung paketnya:

```sh
iptables -t nat -S POSTROUTING
iptables -t nat -L POSTROUTING -n -v
```

![Penghitung NAT Gendou](dokumentasi/JARKOM5_04_gendou-nat-counter.png)

---

## Soal 5 – Firewall di Gendou

Gendou menerapkan kebijakan default-deny. Aturan berikut berada di `gendo.sh`:

| Chain | Aturan | Fungsi |
|---|---|---|
| INPUT | `-i lo` ACCEPT | proses lokal |
| INPUT | conntrack ESTABLISHED,RELATED ACCEPT | balasan koneksi yang dimulai Gendou |
| INPUT | `-i eth0 -p udp --sport 67 --dport 68` ACCEPT | balasan DHCP dari NAT1 |
| INPUT | `! -i eth0 -s 10.72.0.0/16` ACCEPT | jaringan internal menuju Gendou |
| FORWARD | conntrack ESTABLISHED,RELATED ACCEPT | balasan lalu lintas yang diteruskan |
| FORWARD | `! -i eth0 -s 10.72.0.0/16 -o eth0` ACCEPT | jaringan internal menuju internet |
| FORWARD | `! -i eth0 -s 10.72.0.0/16 -d 10.72.0.0/16` ACCEPT | antar-LAN |
| policy | INPUT DROP, FORWARD DROP | default deny |

Aturan lama dibersihkan lebih dulu dengan `iptables -F INPUT` dan `iptables -F FORWARD`. Kebijakan DROP dipasang paling akhir agar sesi yang sedang berjalan tidak terputus ketika skrip dieksekusi. Pengujian dilakukan dari sisi jaringan internal.

### Pengujian

Gendou, daftar aturan:

```sh
iptables -S
```

![Aturan iptables Gendou](dokumentasi/JARKOM5_05_gendou-iptables.png)

Armisael, akses internet tetap berjalan melalui Gendou:

```sh
date
ping -c 2 8.8.8.8
```

![Armisael ping internet](dokumentasi/JARKOM5_05_armisael-ping-internet.png)

Gendou setelah Reload. Alamat, aturan NAT dan firewall, serta log `startup.sh` kembali terbentuk otomatis:

```sh
ip -br -4 a
iptables -S | head -3
iptables -t nat -S POSTROUTING
tail -4 /root/startup.log
```

![Gendou setelah reload](dokumentasi/JARKOM5_05_gendou-setelah-reload.png)

---

## Soal 6 – IP node

### Tabel IP node

| Node | IP | Netmask | Gateway | Switch |
|---|---|---|---|---|
| Quarters | 10.72.0.2/23 | 255.255.254.0 | 10.72.0.1 | Switch-Quarters |
| Comm-Net | 10.72.2.2/24 | 255.255.255.0 | 10.72.2.1 | Switch-Comm |
| Hangar-Crew | 10.72.3.2/25 | 255.255.255.128 | 10.72.3.1 | Switch-Hangar |
| Sachiel | 10.72.3.130/26 | 255.255.255.192 | 10.72.3.129 | Switch-Bunker |
| Medic-Bay | 10.72.3.194/27 | 255.255.255.224 | 10.72.3.193 | Switch-Medic |
| Pen-Pen | 10.72.3.195/27 | 255.255.255.224 | 10.72.3.193 | Switch-Medic |
| Relay-Node | 10.72.3.226/27 | 255.255.255.224 | 10.72.3.225 | Switch-Relay |
| Garden-Staff | 10.72.4.2/27 | 255.255.255.224 | 10.72.4.1 | Switch-Garden |
| Dock-Crew | 10.72.4.34/28 | 255.255.255.240 | 10.72.4.33 | Switch-Dock |
| Entry-Plug | 10.72.4.50/29 | 255.255.255.248 | 10.72.4.49 | Switch-Lab |
| Dummy-Plug | 10.72.4.51/29 | 255.255.255.248 | 10.72.4.49 | Switch-Lab |
| Magi-Casper | 10.72.4.58/29 | 255.255.255.248 | 10.72.4.57 | Switch-Terminal |
| Magi-Balthasar | 10.72.4.59/29 | 255.255.255.248 | 10.72.4.57 | Switch-Terminal |
| Magi-Melchior | 10.72.4.60/29 | 255.255.255.248 | 10.72.4.57 | Switch-Terminal |
| Unit-01 | 10.72.4.66/29 | 255.255.255.248 | 10.72.4.65 | Switch-Cage |
| Unit-02 | 10.72.4.67/29 | 255.255.255.248 | 10.72.4.65 | Switch-Cage |
| Unit-00 | 10.72.4.68/29 | 255.255.255.248 | 10.72.4.65 | Switch-Cage |
| Lilith | 10.72.4.74/29 | 255.255.255.248 | 10.72.4.73 | Switch-Dogma |
| Adam | 10.72.4.75/29 | 255.255.255.248 | 10.72.4.73 | Switch-Dogma |
| Zeruel | 10.72.4.82/29 | 255.255.255.248 | 10.72.4.81 | Switch-Monolith |
| Armisael | 10.72.4.83/29 | 255.255.255.248 | 10.72.4.81 | Switch-Monolith |
| Radar-Array | 10.72.4.90/29 | 255.255.255.248 | 10.72.4.89 | Switch-Radar |
| Archive-Vault | 10.72.4.98/30 | 255.255.255.252 | 10.72.4.97 | Switch-Archive |
| Spy | 10.72.4.102/30 | 255.255.255.252 | 10.72.4.101 | Switch-Intel |
| Tokyo3-Core | 10.72.4.106/30 | 255.255.255.252 | 10.72.4.105 | Switch-Cmd |

Gateway tiap node adalah alamat `eth1` router pada LAN-nya. Konfigurasi di `/etc/network/interfaces` mengikuti format berikut (berkas lengkap tiap node ada di `skrip/node/<Node>/interfaces`):

```
auto eth0
iface eth0 inet static
        address <ip>
        netmask <netmask>
        gateway <gateway>
        up echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

### Pengujian

Unit-01, alamat, tabel routing, dan ping ke gateway:

```sh
ip -br a
ip route
ping -c 2 10.72.4.65
```

![Unit-01](dokumentasi/JARKOM5_06_unit01-ip-gateway.png)

Gendou ke seluruh 25 node (perintah terlihat pada gambar, skrip setara: `skrip/uji_konektivitas.sh`):

![Ping ke seluruh node](dokumentasi/JARKOM5_06_ping-semua-node.png)

Gendou, setelah seluruh node dihentikan lalu dinyalakan kembali (restart total). Seluruh node kembali terjangkau; Magi-Casper tidak membalas ping sesuai soal 11:

![Uji setelah restart total](dokumentasi/JARKOM5_06_uji-setelah-restart-total.png)

---

## Soal 7 – Pesan Lilith ke MAGI

Lilith mengirim pesan TCP ke Magi-Casper, Magi-Balthasar, dan Magi-Melchior. Tiap MAGI menjalankan listener `nc.traditional` dalam loop agar dapat menerima pesan berulang dan menyimpannya ke log:

```sh
while true; do nc.traditional -l -p 5000 >> /root/casper_5000.log; done
```

Magi-Balthasar mendengarkan di dua port (5000 dan 5001), sedangkan Casper dan Melchior di port 5000. Varian `netcat-traditional` dipakai karena mendukung opsi `-l -p` dan `-q`. Skrip: `skrip/node/Magi-*/Magi-*.sh`, dipanggil melalui baris `up` pada `interfaces`. Alamat: Casper 10.72.4.58, Balthasar 10.72.4.59, Melchior 10.72.4.60.

### Pengujian

Lilith, mengirim pesan ke setiap MAGI:

```sh
date
echo "Pesan dari Lilith untuk Casper" | nc.traditional -q 1 10.72.4.58 5000; echo "casper exit=$?"
echo "Pesan dari Lilith untuk Balthasar port 5000" | nc.traditional -q 1 10.72.4.59 5000; echo "balthasar-5000 exit=$?"
echo "Pesan dari Lilith untuk Balthasar port 5001" | nc.traditional -q 1 10.72.4.59 5001; echo "balthasar-5001 exit=$?"
echo "Pesan dari Lilith untuk Melchior" | nc.traditional -q 1 10.72.4.60 5000; echo "melchior exit=$?"
```

![Lilith mengirim pesan](dokumentasi/JARKOM5_07_lilith-kirim.png)

Magi-Casper:

```sh
hostname
cat /root/casper_5000.log
```

![Pesan di Casper](dokumentasi/JARKOM5_07_casper-pesan.png)

Magi-Balthasar:

```sh
hostname
echo "--- port 5000"; cat /root/balthasar_5000.log
echo "--- port 5001"; cat /root/balthasar_5001.log
```

![Pesan di Balthasar](dokumentasi/JARKOM5_07_balthasar-pesan.png)

Magi-Melchior:

```sh
hostname
cat /root/melchior_5000.log
```

![Pesan di Melchior](dokumentasi/JARKOM5_07_melchior-pesan.png)

### Pengujian setelah Reload

Setelah node di-Reload, `ps -o pid,lstart,args -p 1` menunjukkan waktu mulai PID 1 yang baru, dan listener aktif kembali tanpa dijalankan manual.

Magi-Balthasar:

```sh
date
ps -o pid,lstart,args -p 1
ss -ltn | grep LISTEN
```

![Balthasar setelah reload](dokumentasi/JARKOM5_07_Magi-Balthasar-setelah-reload.png)

Magi-Melchior:

```sh
date
ps -o pid,lstart,args -p 1
ss -ltn | grep LISTEN
```

![Melchior setelah reload](dokumentasi/JARKOM5_07_Magi-Melchior-setelah-reload.png)

Magi-Casper (listener dan aturan soal 11):

```sh
date
ps -o pid,lstart,args -p 1
ss -ltn | grep LISTEN
iptables -S INPUT
```

![Casper setelah reload](dokumentasi/JARKOM5_07_11_Magi-Casper-setelah-reload.png)

---

## Soal 8 – Layanan TCP Pen-Pen dan Tokyo3-Core

| Node | Alamat | Port | Jawaban |
|---|---|---|---|
| Pen-Pen | 10.72.3.195 | 80 | `Welcome to <hostname>` |
| Tokyo3-Core | 10.72.4.106 | 80 dan 8080 | `syifa imutz` |

Setiap koneksi dilayani oleh `nc.traditional -l -p <port> -q 1` dalam loop. Opsi `-q 1` menutup koneksi satu detik setelah input selesai agar klien tidak menggantung. Port tanpa listener, misalnya 22, langsung ditolak (RST) karena tidak ada aturan DROP pada kedua node. Skrip: `skrip/node/Pen-Pen/Pen-Pen.sh` dan `skrip/node/Tokyo3-Core/Tokyo3-Core.sh`.

### Pengujian

Lilith, mengakses layanan dan mencoba port 22 yang tidak dilayani:

```sh
date
echo "--- Pen-Pen:80";        nc.traditional -w 2 10.72.3.195 80 < /dev/null
echo "--- Tokyo3-Core:80";    nc.traditional -w 2 10.72.4.106 80 < /dev/null
echo "--- Tokyo3-Core:8080";  nc.traditional -w 2 10.72.4.106 8080 < /dev/null
echo "--- port 22 Pen-Pen (tidak dilayani)";     nc.traditional -w 2 10.72.3.195 22 < /dev/null; echo "exit=$?"
echo "--- port 22 Tokyo3-Core (tidak dilayani)"; nc.traditional -w 2 10.72.4.106 22 < /dev/null; echo "exit=$?"
date
```

![Pengujian dari Lilith](dokumentasi/JARKOM5_08_lilith-uji.png)

Pen-Pen setelah Reload:

```sh
date
ps -o pid,lstart,args -p 1
ss -ltn | grep LISTEN
```

![Pen-Pen setelah reload](dokumentasi/JARKOM5_08_pen-pen-setelah-reload.png)

Tokyo3-Core setelah Reload:

```sh
date
ps -o pid,lstart,args -p 1
ss -ltn | grep LISTEN
```

![Tokyo3-Core setelah reload](dokumentasi/JARKOM5_07_08_11_Tokyo3-Core-setelah-reload.png)

---

## Soal 9 – Perbaikan routing di Shigeru

### Kondisi

Setelah skrip gangguan dijalankan di Shigeru, Lilith dan Armisael tidak dapat saling terhubung, padahal Armisael masih dapat mem-ping gateway-nya sendiri (10.72.4.81).

### Metode

Sebelum gangguan, kondisi Shigeru disimpan ke `/root/kondisi_normal.txt` (isi `ip route`, `ip rule`, `ip -br a`, dan `sysctl net.ipv4.ip_forward`). Setelah gangguan, kondisi disimpan lagi ke `/root/kondisi_rusak.txt`, lalu keduanya dibandingkan dengan `diff`. Penyebab ditentukan dari selisih itu.

### Penyebab

1. `net.ipv4.ip_forward` bernilai 0, sehingga Shigeru tidak meneruskan paket antar-interface.
2. Default route berpindah ke Makoto (10.72.4.162 melalui `eth2`) padahal seharusnya ke Gendou (10.72.4.157 melalui `eth0`). Makoto sendiri memiliki default route kembali ke Shigeru sehingga paket berputar.
3. Terdapat `blackhole 10.72.4.72/29`, yaitu jaringan Lilith dan Adam. Prefix /29 lebih spesifik daripada default route sehingga rute blackhole yang dipakai (longest prefix match).
4. Terdapat aturan kebijakan `90: from all iif eth1 lookup 100`, dengan tabel 100 berisi `unreachable default`. Prioritasnya lebih tinggi daripada tabel main, sehingga semua paket yang masuk dari `eth1` (arah Zeruel dan Armisael) ditolak. Aturan ini tidak tampak pada `ip route` biasa, hanya pada `ip rule` dan `ip route show table 100`.

Ping ke gateway tetap berhasil karena 10.72.4.81 adalah alamat milik Shigeru sendiri (tabel `local`, prioritas 0), sehingga tidak melewati proses forwarding.

### Perbaikan

```sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 10.72.4.157 dev eth0
ip route del blackhole 10.72.4.72/29
ip rule del iif eth1 lookup 100 priority 90
ip route flush table 100
```

### Pengujian

Lilith, sebelum gangguan:

```sh
ping -c 2 10.72.4.83
```

![Sebelum gangguan](dokumentasi/JARKOM5_09_sebelum-lilith-armisael.png)

Shigeru, menjalankan skrip gangguan:

```sh
bash /root/break_routing.sh
```

![Menjalankan skrip gangguan](dokumentasi/JARKOM5_09_shigeru-jalankan-break.png)

Lilith, setelah gangguan:

```sh
ping -c 2 -W 1 10.72.4.83
```

![Gejala di Lilith](dokumentasi/JARKOM5_09_gejala-lilith.png)

Armisael, setelah gangguan. Gateway terjangkau tetapi Lilith tidak:

```sh
ping -c 2 10.72.4.81
ping -c 2 -W 1 10.72.4.74
```

![Gejala di Armisael](dokumentasi/JARKOM5_09_gejala-armisael.png)

Shigeru, membandingkan kondisi normal dengan kondisi rusak:

```sh
diff /root/kondisi_normal.txt /root/kondisi_rusak.txt
```

![Hasil diff](dokumentasi/JARKOM5_09_diagnosis-diff.png)

Shigeru, menjalankan perbaikan di atas lalu membandingkan kembali dengan kondisi normal. Selisih yang tersisa hanya baris tanggal:

```sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 10.72.4.157 dev eth0
ip route del blackhole 10.72.4.72/29
ip rule del iif eth1 lookup 100 priority 90
ip route flush table 100
diff /root/kondisi_normal.txt /root/kondisi_pulih.txt
```

![Perbaikan di Shigeru](dokumentasi/JARKOM5_09_perbaikan-shigeru.png)

Lilith, setelah perbaikan:

```sh
ping -c 2 10.72.4.83
```

![Lilith setelah perbaikan](dokumentasi/JARKOM5_09_sesudah-lilith-armisael.png)

Armisael, setelah perbaikan:

```sh
ping -c 2 10.72.4.74
ping -c 2 8.8.8.8
```

![Armisael setelah perbaikan](dokumentasi/JARKOM5_09_sesudah-armisael.png)

---

## Soal 10 – Memperbaiki Koneksi NAT pada Cage

### Permasalahan
Unit-01, Unit-02, dan Unit-00 pada jaringan Cage tidak dapat mengakses internet melalui `8.8.8.8`. Sementara itu, koneksi dari Cage menuju Lilith tetap berjalan normal dan jaringan Intel tidak mengalami gangguan.

Permasalahan diperbaiki dengan memastikan konfigurasi IP forwarding pada Misato dan Gendou berjalan dengan benar serta aturan NAT pada Gendou dapat menerjemahkan alamat sumber dari jaringan internal.

### Penyelesaian
**1. Misato**

File konfigurasi: `/root/soal_10.sh`

Konfigurasi pada Misato memastikan IP forwarding aktif dan default route mengarah ke Gendou melalui `10.72.4.149`.

**2. Gendou**

File konfigurasi: `/root/soal_10.sh`

Konfigurasi pada Gendou mengaktifkan IP forwarding, mengatur aturan MASQUERADE untuk jaringan `10.72.0.0/16` melalui interface `eth0`, serta mengatur aturan INPUT dan FORWARD agar lalu lintas jaringan dapat diteruskan.

Aturan NAT yang digunakan:

```bash
iptables -t nat -A POSTROUTING -s 10.72.0.0/16 -o eth0 -j MASQUERADE
```

### Pengujian

Pengujian dilakukan dengan memastikan IP forwarding aktif pada Misato dan Gendou, memeriksa aturan NAT pada Gendou, serta melakukan ping dari Unit-01.

```bash
# Pada Misato
sysctl net.ipv4.ip_forward
iptables -L FORWARD -n -v

# Pada Gendou
sysctl net.ipv4.ip_forward
iptables -t nat -L POSTROUTING -n -v
iptables -L FORWARD -n -v

# Pada Unit-01
ping -c 4 10.72.4.65
ping -c 4 10.72.4.149
ping -c 4 8.8.8.8
```

Hasil pengujian menunjukkan Unit-01 berhasil melakukan ping ke gateway Misato (`10.72.4.65`), Gendou (`10.72.4.149`), dan `8.8.8.8` dengan tingkat kehilangan paket 0%.

Peningkatan counter pada aturan MASQUERADE di Gendou setelah pengujian menunjukkan bahwa lalu lintas dari Unit-01 melewati aturan NAT tersebut. Dengan demikian, penerjemahan alamat sumber dilakukan pada router **Gendou**, bukan Misato.

**Bukti:**

<img width="1600" height="946" alt="10_Gendou(1)" src="https://github.com/user-attachments/assets/212564cf-8685-4b96-82e0-8bed8cae7e27" />

<img width="1600" height="952" alt="10_gendou(2)" src="https://github.com/user-attachments/assets/afc3b0a8-fcdf-4536-af7b-2ae35266a70f" />

<img width="1600" height="952" alt="10_gendou(2)" src="https://github.com/user-attachments/assets/14c4e88c-3aca-4954-952e-05d53315cacc" />

<img width="1600" height="976" alt="10_minato(1)" src="https://github.com/user-attachments/assets/fc373784-5d59-48db-9e62-cfabbc836995" />

<img width="1600" height="996" alt="10_Minato" src="https://github.com/user-attachments/assets/75d44d2c-bc50-48a5-bcfd-03d40745818b" />


## Soal 11 – Magi-Casper tidak bisa di-ping

Magi-Casper dibuat tidak membalas ping, sementara layanan TCP port 5000 tetap dapat diakses. Aturan yang dipasang pada Casper:

```sh
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
```

Hanya `echo-request` yang masuk yang dibuang, sehingga:

- ping ke Casper tidak mendapat balasan (timeout),
- ping dari Casper ke node lain tetap berhasil karena balasan yang diterimanya adalah `echo-reply`,
- koneksi TCP port 5000 tidak terpengaruh karena bukan ICMP.

Skrip: `skrip/node/Magi-Casper/soal_11.sh`. Skrip memeriksa dengan `-C` terlebih dahulu agar aturan tidak ganda, dan dipanggil dari `interfaces` Casper bersama listener soal 7 sehingga aturan kembali setelah Reload.

### Pengujian

Magi-Casper, aturan dan listener:

```sh
iptables -S INPUT
ss -ltn | grep LISTEN
```

![Aturan di Casper](dokumentasi/JARKOM5_11_casper-aturan.png)

Magi-Balthasar, ping gagal tetapi koneksi TCP berhasil:

```sh
ping -c 2 -W 1 10.72.4.58
echo "tes dari Magi-Balthasar" | nc.traditional -q 1 10.72.4.58 5000; echo "nc exit=$?"
```

![Balthasar ke Casper](dokumentasi/JARKOM5_11_balthasar-ke-casper.png)

Lilith, ping gagal tetapi koneksi TCP berhasil:

```sh
ping -c 2 -W 1 10.72.4.58
echo "tes dari Lilith" | nc.traditional -q 1 10.72.4.58 5000; echo "nc exit=$?"
```

![Lilith ke Casper](dokumentasi/JARKOM5_11_lilith-ke-casper.png)

Magi-Casper, isi log yang diterima melalui TCP:

```sh
cat /root/casper_5000.log
```

![Log TCP di Casper](dokumentasi/JARKOM5_11_casper-log-tcp.png)

Magi-Casper, ping keluar tetap berhasil:

```sh
ping -c 2 10.72.4.59
ping -c 2 10.72.4.74
```

![Casper ping keluar](dokumentasi/JARKOM5_11_casper-ping-keluar.png)

### Pengujian gabungan setelah Reload (soal 7, 8, dan 11)

Dari Lilith, setelah seluruh node layanan di-Reload: ping ke Casper tetap gagal, sedangkan semua koneksi TCP ke MAGI, Tokyo3-Core, dan Pen-Pen berhasil.

```sh
ping -c 2 -W 1 10.72.4.58
for t in 10.72.4.58:5000 10.72.4.59:5000 10.72.4.59:5001 10.72.4.60:5000 10.72.4.106:80 10.72.4.106:8080 10.72.3.195:80; do
  echo "--- $t"
  echo "uji" | nc.traditional -q 1 ${t%:*} ${t#*:}
  echo "exit=$?"
done
```

![Pengujian gabungan setelah reload](dokumentasi/JARKOM5_07_08_11_semua-setelah-reload.png)

# Soal 12 – Firewall pada Magi-Casper

### Permasalahan
Magi-Casper perlu menerapkan aturan firewall untuk membatasi akses masuk. Paket ICMP Echo Request harus diblokir, tetapi koneksi yang sudah terbentuk dan layanan TCP port 5000 tetap diperbolehkan.

### Penyelesaian
File konfigurasi: `/root/soal_12.sh`

Konfigurasi firewall dilakukan dengan mengatur kebijakan default INPUT dan FORWARD menjadi DROP, sedangkan OUTPUT menjadi ACCEPT.

Aturan yang diterapkan meliputi:
* Mengizinkan koneksi loopback.
* Memblokir ICMP Echo Request.
* Mengizinkan koneksi dengan status ESTABLISHED dan RELATED.
* Mengizinkan koneksi TCP pada port 5000.
* Mengatur DNS menggunakan `8.8.8.8`.
* Mengatur default route menuju `10.72.4.57` melalui `eth0`.

Script dijalankan secara otomatis melalui konfigurasi `/etc/network/interfaces`.

### Pengujian

```bash
# Pada Magi-Casper
iptables -S
ping -c 2 8.8.8.8
apt-get update
cat /root/casper_5000.log

# Pada Unit-00
echo "tes dari Unit-00" | nc.traditional -w 3 -q 1 10.72.4.58 5000
echo "exit=$?"

# Pada Balthasar
ping -c 2 10.72.4.58
```

Pengujian dilakukan untuk memastikan aturan firewall berjalan sesuai konfigurasi, layanan TCP port 5000 dapat diakses, dan ICMP Echo Request menuju Casper diblokir.

**Bukti:**

<img width="1600" height="931" alt="12_casper  100% packet loss" src="https://github.com/user-attachments/assets/91a70871-211b-4fb9-9578-25372b815477" />

<img width="1600" height="1000" alt="12_unit 00   exit =1 dan exit =0" src="https://github.com/user-attachments/assets/98a93329-c3a6-4cd2-a962-900b9090d942" />


---

# Soal 13 – Pembatasan Akses Port pada Magi-Balthasar

### Permasalahan
Magi-Balthasar perlu membatasi akses terhadap layanan TCP port 5000 dan 5001. Hanya perangkat yang telah ditentukan yang diperbolehkan mengakses kedua port tersebut, sedangkan perangkat lain harus ditolak.

### Penyelesaian
File konfigurasi: `/root/balthasar.sh`

Konfigurasi dilakukan dengan mengizinkan akses TCP port 5000 dan 5001 hanya dari alamat IP yang telah ditentukan, yaitu:
* Magi-Casper (`10.72.4.58`)
* Unit-01 (`10.72.4.66`)
* Unit-02 (`10.72.4.67`)
* Unit-00 (`10.72.4.68`)
* Sachiel (`10.72.3.130`)

Koneksi dari alamat IP lain menuju kedua port tersebut akan ditolak menggunakan target REJECT dengan opsi `tcp-reset`.

Selain itu, layanan TCP pada port 5000 dan 5001 dijalankan menggunakan Netcat agar dapat menerima koneksi masuk.

### Pengujian

```bash
# Pada Unit-01
nc -vz 10.72.4.59 5000
nc -vz 10.72.4.59 5001

# Pada Lilith
nc -vz 10.72.4.59 5000
nc -vz 10.72.4.59 5001

# Pada Melchior
nc -vz 10.72.4.59 5000
nc -vz 10.72.4.59 5001

# Pada Balthasar
ping -c 4 8.8.8.8
```

Pengujian dilakukan untuk memastikan perangkat yang diizinkan dapat mengakses port 5000 dan 5001, sedangkan perangkat yang tidak termasuk dalam daftar akses mendapatkan penolakan koneksi.

**Bukti:**

<img width="959" height="562" alt="13_Baltashar" src="https://github.com/user-attachments/assets/1effcdb6-c241-410b-b5c9-60cc66104ddd" />

<img width="959" height="449" alt="13_Baltashar(1)" src="https://github.com/user-attachments/assets/1e6b03e7-3120-4664-bc30-6060d3142755" />

<img width="881" height="265" alt="13_lilith" src="https://github.com/user-attachments/assets/88345318-0ad8-4257-ad91-d76441fd40da" />

<img width="959" height="287" alt="13_Melchior" src="https://github.com/user-attachments/assets/f647b631-7757-4f8f-ac10-718eb77847c9" />

<img width="716" height="167" alt="13_Unit01" src="https://github.com/user-attachments/assets/07d2e1ba-3759-4c43-b081-252f6b466b08" />

---

# Soal 14 – Pengaturan Akses Berdasarkan Waktu pada Pen-Pen

### Permasalahan
Pen-Pen perlu menerapkan pembatasan akses berdasarkan alamat IP dan jadwal waktu tertentu. Perangkat pilot dan staf memiliki jadwal akses yang berbeda, sedangkan perangkat dummy tidak diperbolehkan melakukan akses ICMP maupun TCP port 80.

### Penyelesaian
File konfigurasi: `/root/penpen.sh`

Konfigurasi dilakukan dengan membagi perangkat ke dalam tiga kelompok:

**1. Pilot**
* Unit-01 (`10.72.4.66`)
* Unit-02 (`10.72.4.67`)
* Unit-00 (`10.72.4.68`)
* Sachiel (`10.72.3.130`)

Pilot diperbolehkan mengakses ICMP dan TCP port 80 pada pukul 01.00–09.00 UTC setiap Senin–Jumat.

**2. Staf**
* Lilith (`10.72.4.74`)
* Perangkat staf (`10.72.4.75`)

Staf diperbolehkan mengakses ICMP dan TCP port 80 pada pukul 10.00–16.00 UTC.

**3. Dummy**
* `10.72.4.51`
* `10.72.4.50`
* Spy (`10.72.4.102`)

Seluruh perangkat dummy selalu ditolak untuk akses ICMP dan TCP port 80.

Pengaturan waktu dilakukan menggunakan modul `time` pada iptables.

### Pengujian

```bash
# Pada Pen-Pen
iptables -S

# Pengujian akses dari perangkat pilot dan staf
ping -c 4 10.72.3.194
nc -vz 10.72.3.194 80

# Pengujian akses dari perangkat dummy
ping -c 4 10.72.3.194
nc -vz 10.72.3.194 80

# Pengecekan waktu UTC
date -u
```

Pengujian dilakukan dengan menyesuaikan waktu pengujian terhadap jadwal masing-masing kelompok. Aturan firewall juga diperiksa untuk memastikan perangkat dummy tetap diblokir.

**Bukti:**

<img width="956" height="565" alt="14_pen pen" src="https://github.com/user-attachments/assets/585c918b-567f-4972-a7ff-83862aaeda6d" />

<img width="959" height="566" alt="14_Spy, Lilith, Unit 01" src="https://github.com/user-attachments/assets/75391826-3679-4f95-b1c6-5d267eb5577a" />

<img width="959" height="570" alt="14_Spy,Lilith, unit01" src="https://github.com/user-attachments/assets/68befc62-6a5f-41f6-a9f7-0b88fa668a1b" />

---

# Soal 15 – Pembatasan ICMP pada Tokyo3-Core

### Permasalahan
Tokyo3-Core perlu membatasi jumlah paket ICMP Echo Request yang diterima agar tidak mengalami gangguan akibat pengiriman paket ping secara berlebihan.

### Penyelesaian
File konfigurasi: `/root/tokyo3-core.sh`

Pembatasan dilakukan menggunakan modul `limit` pada iptables dengan konfigurasi:

```bash
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/sec --limit-burst 5 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
```

Aturan tersebut mengizinkan maksimal rata-rata 5 paket ICMP per detik dengan burst awal sebanyak 5 paket. Paket yang melebihi batas akan dijatuhkan.

### Pengujian

```bash
# Pada Lilith
ping -i 0.1 -c 50 10.72.4.106

# Pada Tokyo3-Core
iptables -L INPUT -n -v
ping -i 0.1 -c 15 8.8.8.8

# Pengujian ping normal dari Lilith
ping -i 3 -c 5 10.72.4.106
```

Pengujian dilakukan dengan mengirimkan paket ICMP secara cepat dari Lilith untuk melihat penerapan pembatasan. Counter iptables diperiksa untuk memastikan paket yang melebihi batas masuk ke aturan DROP.

**Bukti:**

<img width="955" height="563" alt="15_Lilith (40%packet loss) dan tokyo3-core " src="https://github.com/user-attachments/assets/de65e04a-6108-438d-b1df-8e1c842b3260" />

---

# Soal 16 – Proteksi Port dan Deteksi Pemindaian pada Tokyo3-Core

### Permasalahan
Tokyo3-Core perlu mempertahankan pembatasan ICMP dari soal sebelumnya sekaligus melakukan proteksi terhadap akses mencurigakan pada port TCP 22, 23, dan 3306 dari Dummy-Plug.

### Penyelesaian
File konfigurasi: `/root/tokyo3-core.sh`

Konfigurasi menggabungkan aturan pembatasan ICMP dari soal 15 dengan aturan proteksi port.

Alamat IP Dummy-Plug yang dibatasi adalah `10.72.4.51`.

Aturan yang diterapkan:
* Mempertahankan pembatasan ICMP menggunakan modul `limit`.
* Mencatat aktivitas akses ke port TCP 22, 23, dan 3306 menggunakan target LOG dengan prefix `SCAN-NERV:`.
* Menolak koneksi ke port tersebut menggunakan target REJECT dengan opsi `tcp-reset`.
* Menjalankan layanan TCP pada port 80 dan 8080 agar dapat diuji dari perangkat lain.

### Pengujian

```bash
# Pada Dummy-Plug
nc -vz 10.72.4.106 22
nc -vz 10.72.4.106 23
nc -vz 10.72.4.106 3306
nc -vz 10.72.4.106 80
nc -vz 10.72.4.106 8080

# Pada Lilith
nc -vz 10.72.4.106 80
nc -vz 10.72.4.106 8080

# Pada Tokyo3-Core
iptables -L INPUT -n -v
```

Pengujian dilakukan untuk memastikan akses Dummy-Plug terhadap port 22, 23, dan 3306 ditolak, sedangkan layanan port 80 dan 8080 tetap dapat diakses.

**Bukti:**

<img width="959" height="563" alt="16_Tokyo3-Core, Lilith, Dummy Plug" src="https://github.com/user-attachments/assets/b3c3bc31-e972-4990-8aa9-cbc5a21f974b" />


---

# Soal 17 – DNAT pada Router Fuyutsuki

### Permasalahan
Koneksi TCP dari Magi-Casper yang ditujukan ke Zeruel perlu dialihkan menuju Pen-Pen melalui konfigurasi Destination NAT (DNAT) pada router Fuyutsuki.

### Penyelesaian
File konfigurasi: `/root/fuyutsuki.sh`

Konfigurasi menggunakan aturan DNAT pada chain PREROUTING. Paket TCP yang berasal dari Magi-Casper (`10.72.4.58`) dan ditujukan ke Zeruel (`10.72.4.82`) akan dialihkan menuju Pen-Pen (`10.72.3.194`).

Aturan yang digunakan:

```bash
iptables -t nat -A PREROUTING -p tcp -s 10.72.4.58 -d 10.72.4.82 -j DNAT --to-destination 10.72.3.194
```

Layanan Netcat dijalankan pada port 9000 di Zeruel dan Pen-Pen untuk membuktikan bahwa koneksi yang ditujukan ke Zeruel diteruskan ke Pen-Pen.

### Pengujian

```bash
# Pada Pen-Pen
nc -l -p 9000

# Pada Zeruel
nc -l -p 9000

# Pada Magi-Casper
nc -v 10.72.4.82 9000

# Pengujian konektivitas ke Zeruel
ping -c 4 10.72.4.82

# Pada Fuyutsuki
iptables -t nat -L PREROUTING -n -v
```

Pengujian dilakukan dengan mengirimkan pesan dari Magi-Casper menuju alamat Zeruel pada port 9000. Pesan yang diterima pada Pen-Pen menunjukkan bahwa proses pengalihan tujuan berhasil dilakukan melalui DNAT.

Ping ke Zeruel tetap berjalan karena aturan DNAT hanya diterapkan pada paket TCP.

**Bukti:**

<img width="959" height="581" alt="17_Fuyutsuki   Magi-Casper" src="https://github.com/user-attachments/assets/00524638-a0d6-46f1-9a50-ddc3da2f979e" />

<img width="959" height="572" alt="17_Magi-Casper, Pen-Pen, Zeruel" src="https://github.com/user-attachments/assets/cf64b840-0583-4ad3-8ecb-e4c2d9e9be20" />


---

# Soal 18 – Pembatasan Akses Antar-Zona pada Shigeru

### Permasalahan
Router Shigeru perlu menerapkan pembatasan akses dari jaringan luar yang terhubung melalui Gendou. Hanya jaringan terminal dengan subnet `10.72.4.56/29` yang diperbolehkan mengirimkan ICMP Echo Request menuju jaringan di belakang Shigeru.

### Penyelesaian
File konfigurasi: `/root/shigeru.sh`

Pembatasan dilakukan melalui chain FORWARD pada iptables.

Aturan yang diterapkan:
* Mengizinkan paket dengan status ESTABLISHED dan RELATED dari interface `eth0`.
* Mengizinkan ICMP Echo Request dari subnet terminal `10.72.4.56/29`.
* Menolak paket lain yang masuk melalui interface `eth0`.

Dengan konfigurasi tersebut, akses dari jaringan terminal tetap dapat dilakukan, sedangkan akses dari jaringan lain yang masuk melalui Gendou dibatasi.

### Pengujian

```bash
# Pada Casper
ping -c 4 10.72.4.82

# Pada Lilith
ping -c 4 10.72.4.82

# Pada Zeruel
ping -c 4 10.72.4.74
ping -c 4 8.8.8.8

# Pada Shigeru
iptables -L FORWARD -n -v
```

Pengujian dilakukan untuk memastikan jaringan terminal dapat mengakses Zeruel, sementara akses ICMP dari Lilith menuju Zeruel ditolak. Selain itu, koneksi dari jaringan internal menuju jaringan lain tetap diperiksa.

**Bukti:**

<img width="956" height="573" alt="18_Lilith   Zeruel" src="https://github.com/user-attachments/assets/18b3e528-e80a-4519-8b3e-51a439862968" />


<img width="959" height="565" alt="18_shigeru   magi casper" src="https://github.com/user-attachments/assets/340554b4-78f0-406b-9ee1-d27e91a830e0" />


---

# Soal 19 – Isolasi Perangkat Armisael

### Permasalahan
Perangkat Armisael dengan alamat IP `10.72.4.83` dan MAC Address `02:42:96:f9:2b:00` perlu diisolasi dari jaringan. Pembatasan dilakukan agar perangkat tersebut tidak dapat berkomunikasi dengan perangkat lain maupun mengakses internet.

### Penyelesaian
Konfigurasi dilakukan pada dua perangkat, yaitu Shigeru dan Zeruel.

**1. Shigeru**

File konfigurasi: `/root/shigeru.sh`

Aturan firewall ditambahkan untuk memblokir paket yang berasal dari atau ditujukan ke Armisael, baik berdasarkan alamat IP maupun MAC Address.

Pembatasan diterapkan pada chain INPUT, OUTPUT, dan FORWARD agar komunikasi Armisael yang melewati router Shigeru dapat ditolak.

**2. Zeruel**

File konfigurasi: `/root/zeruel.sh`

Aturan firewall diterapkan untuk menolak paket yang berasal dari Armisael berdasarkan alamat IP dan MAC Address, serta memblokir paket keluar yang ditujukan ke alamat IP Armisael.

### Pengujian

```bash
# Pada Armisael
ping -c 4 8.8.8.8
ping -c 4 10.72.4.82
ping -c 4 10.72.4.74

# Pada Zeruel
ping -c 4 8.8.8.8
ping -c 4 10.72.4.74

# Pada Zeruel
iptables -L INPUT -n -v
iptables -L OUTPUT -n -v

# Pada Shigeru
iptables -L INPUT -n -v
iptables -L OUTPUT -n -v
iptables -L FORWARD -n -v
```

Pengujian dilakukan untuk memastikan Armisael tidak dapat melakukan komunikasi ke internet maupun perangkat lain. Selanjutnya, konektivitas dari Zeruel menuju perangkat lain diperiksa untuk memastikan perangkat selain Armisael tetap dapat berkomunikasi.

**Bukti:**

<img width="957" height="599" alt="19_Armisael" src="https://github.com/user-attachments/assets/f49d43fd-a073-4e6d-8d51-8a391b24d271" />


<img width="959" height="328" alt="19_Lilith" src="https://github.com/user-attachments/assets/9d67256d-f04d-4bfd-9e14-2c65ea3ed5f7" />


<img width="959" height="560" alt="19_Shigeru" src="https://github.com/user-attachments/assets/dcc0bdc4-c541-4fdd-aa88-560eecc5277d" />


<img width="959" height="567" alt="19_Zeruel" src="https://github.com/user-attachments/assets/cb3c5bdf-af22-47b3-b831-70730dbe339f" />


---

# Soal 20 – Pemulihan Konfigurasi Router

### Permasalahan
Konfigurasi firewall dan routing pada beberapa router perlu dipulihkan setelah dilakukan simulasi kerusakan. Pemulihan harus memastikan aturan firewall dan routing kembali sesuai konfigurasi sebelumnya serta dapat dijalankan berulang kali tanpa menghasilkan aturan duplikat.

### Penyelesaian
Pemulihan dilakukan pada tiga router, yaitu Shigeru, Fuyutsuki, dan Tokyo3-Core.

**1. Shigeru**

File konfigurasi:
* `/root/shigeru.rules`
* `/root/shigeru.sh`

File `shigeru.rules` digunakan untuk menyimpan konfigurasi firewall menggunakan `iptables-save`.

File `shigeru.sh` digunakan untuk mengembalikan IP forwarding dan konfigurasi routing:

```bash
sysctl -w net.ipv4.ip_forward=1 >/dev/null
ip route replace default via 10.72.4.157 dev eth0
ip route replace 10.72.4.88/29 via 10.72.4.162 dev eth2
```

**2. Fuyutsuki**

File konfigurasi:
* `/root/fuyutsuki.rules`
* `/root/fuyutsuki_rute.sh`

Konfigurasi routing yang digunakan:

```bash
sysctl -w net.ipv4.ip_forward=1 >/dev/null
ip route replace default via 10.72.4.145 dev eth0
ip route replace 10.72.3.192/27 via 10.72.4.126 dev eth2
ip route replace 10.72.4.72/29 via 10.72.4.154 dev eth3
```

**3. Tokyo3-Core**

File konfigurasi:
* `/root/tokyo3-core.rules`
* `/root/tokyo3-core.sh`

Konfigurasi routing yang digunakan:

```bash
ip route replace default via 10.72.4.105 dev eth0
```

Konfigurasi firewall disimpan menggunakan `iptables-save` dan dipulihkan menggunakan `iptables-restore`. Sementara itu, konfigurasi routing dikembalikan menggunakan perintah `ip route replace`.

### Pengujian

Pengujian dilakukan dengan menghapus aturan firewall dan routing yang telah dikonfigurasi, kemudian menjalankan kembali proses pemulihan.

```bash
# Menyimpan konfigurasi firewall
iptables-save > /root/shigeru.rules
iptables-save > /root/fuyutsuki.rules
iptables-save > /root/tokyo3-core.rules

# Memulihkan firewall
iptables-restore < /root/shigeru.rules
iptables-restore < /root/fuyutsuki.rules
iptables-restore < /root/tokyo3-core.rules

# Menjalankan script routing masing-masing router
bash /root/shigeru.sh
bash /root/fuyutsuki_rute.sh
bash /root/tokyo3-core.sh

# Memeriksa konfigurasi
iptables -S
iptables -t nat -S
ip route
```

Proses pemulihan dijalankan sebanyak dua kali untuk memastikan konfigurasi dapat diterapkan kembali tanpa menambahkan aturan atau rute duplikat.

**Bukti:**


<img width="943" height="209" alt="20_Fuyutsuki Berhasil" src="https://github.com/user-attachments/assets/d8ae4948-084a-4cd9-b557-5e94dbffd8be" />


<img width="959" height="157" alt="20_Shigeru berhasil" src="https://github.com/user-attachments/assets/f8dec35d-6e28-4f3b-82e7-93689062065a" />


<img width="759" height="112" alt="20_Tokyo3-Core Berhasil" src="https://github.com/user-attachments/assets/f01b6a35-bde2-47d5-ba75-e06b4470ee71" />




