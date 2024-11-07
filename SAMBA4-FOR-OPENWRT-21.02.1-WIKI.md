Welcome to the samba4-Openwrt-21.02.1-ARM wiki!
# INSTALASI SAMBA
1. lakukan `vi /etc/opkg/customfeeds.conf` tambahkan repo openwrt yang [disini](https://github.com/rafi-sudo/samba4-Openwrt-21.02.1-ARM/blob/245203b8a66eaf07ae647e68e94242ab9b7edc22/feeds.conf) , atau `git clone -p https://github.com/rafi-sudo/samba4-Openwrt-21.02.1-ARM.git  directory/path` untuk pull package samba beserta reponya,
2. Setelah itu `sudo opkg update` dalam keadaan tersedia internet,
3. Jalankan `sudo opkg install samba4-server` atau install packet yang bernama `luci-app-samba4_git-21.295.66822-2e989d8_all.ipk` ,
4. Jalankan `sudo opkg install samba4-libs_4.14.12-2_aarch64_cortex-a72` atau install packet bernama `samba4-libs_4.14.12-2_aarch64_cortex-a72.ipk`,
5. Jalankan `sudo opkg install samba4-utils_4.14.12-2_aarch64_cortex-a72` atau install packet bernama `samba4-utils_4.14.12-2_aarch64_cortex-a72.ipk`,
6. Jalankan `sudo opkg install luci-app-samba4_git-21.295.66822-2e989d8_all` atau install packet bernama `luci-app-samba4_git-21.295.66822-2e989d8_all.ipk`,
7. jikalau belum ada `ntfs-3g` silakan install `sudo opkg install ntfs-3g-utils_2017.3.23-6-fuseint_aarch64_cortex-a72`
# KONFIGURASI
1. Edit Firewall via terminal/putty copykan paling bawah: ketik: `vi /etc/config/firewall` lalu tekan (i)
2. tambahkan : `config rule
 option src 'lan'
 option proto 'udp'
 option dest_port '137-138'
 option target 'ACCEPT'
config rule
 option src 'lan'
 option proto 'tcp'
 option dest_port '139'
 option target 'ACCEPT'
config rule
 option src 'lan'
 option proto 'tcp'
 option dest_port '445'
 option target 'ACCEPT'`
3. lalu tekan esc ketik :wq enter, atau lewat LUCI `http://ip-openwrt/cgi-bin/luci/admin/network/firewall` konfigurasi seperti ini : 
![](https://github.com/rafi-sudo/samba4-Openwrt-21.02.1-ARM/blob/14f75c7add3b94e9140940b1f1d60762b0389984/firewall%20samba%20penwrt.png)
4. Setelah itu buatlah script di `vi /etc/rc.local` untuk mengotomatisasi file dari samba langsung tersimpan ke folder yang akan dibuat di direktori partisi, jika pakai storage eksternal partisi terbih dahulu lalu mount point pakai `diskman` biasanya,
5. Scriptnya seperti ini `sleep 1
ntfs-3g /(*direktori partisi yang dipilih) /(*direktori mountpoint) -o rw,relatime,big_writes
smbd -D
nmbd -D`pastekan di atas kalimat exit 0
6. seperti ini `Put your custom commands here that should be executed once the system init finished. By default this file does nothing.
sleep 1
ntfs-3g /dev/mmcblk0p3 /mnt/fileshare -o rw,relatime,big_writes
smbd -D
nmbd -D
exit 0`
7. Lalu tekan esc ketik :wq enter untuk menutup editor CLI Vim,
8. Setelah itu Pastikan samba server enable dengan perintah terminal:
`/etc/init.d/samba4 enable`
`/etc/init.d/samba4 start`
9. kita masuk ke LUCI pastikan sudah ada menu Network Shares, kalau belum restart OpenWRTnya,
10. klik Network Shares lalu ikuti kofigurasi seperti ini ![](https://github.com/rafi-sudo/samba4-Openwrt-21.02.1-ARM/blob/431b34ca3c3f2099a75341fdde09934b49091a20/1730973835636.jpg)
![](https://github.com/rafi-sudo/samba4-Openwrt-21.02.1-ARM/blob/431b34ca3c3f2099a75341fdde09934b49091a20/1730973835616.jpg)
11. Centang di Interface WAN bilamana pengen diakses di AP/router lainnya, pastikan harus konfig dulu PORT FORWADINGNYA di Firewall Openwrt lalu `save&apply`,
12. Skrol kebawah ![](https://github.com/rafi-sudo/samba4-Openwrt-21.02.1-ARM/blob/01225c73191bd9f286f8135d6262cdc28dce1e91/1730974235127.jpg) beri nama untuk layanan samba ini di kolom `name`, masukkan path untuk tempat file hasil/akses samba dari mountpoint yang sudah kita atur di `rc.lokal` tadi, ceklis di `browseable`, uncentang di `readonly`, centang di `force root` jika ingin diakses oleh pengguna root(administrator) saja, isikan allowed user jika hanya user tertentu yang dipilih (untuk buat user di openwrt jalankan `sudo adduser user2` `sudo passwd sandi27227`, centang `guest-only` untuk pengguna anonimus,  centang `inherit owner` untuk mewarisi kepemilikan folder jika user/passowrd root dihapus /ubah, `create mask & directory mask` untuk permission tulis-baca folder samba, biasanya `0777` untuk read&write diizinkan semua, terakhir  centang `vfs-object` jika menginstall module vps-samba, biasanya digunakan untuk menjalankan skript `vps_object=full_audit,recycle,shadow_copy2,audit,compression`
13. Setelah semua dikonfig klik `Add` lalu `save&apply`
14. Terakhir restart Openwrt atau `/etc/init.d/samba4 restart`