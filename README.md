🌐 Tugas Akhir Praktikum Jaringan Komputer — Modul 10.4.4  

Build a Switch and Router Network

👩‍💻 Identitas
Nama:Rima Dwi Puspitasari  
NPM : 2315061038
Kelompok: JK D

---

🎥 Video Demonstrasi
📺 [Tonton di YouTube](https://youtu.be/iFB6YY0GWCE)

Video ini menampilkan proses pembuatan topologi jaringan, konfigurasi router dan switch, serta pengujian konektivitas menggunakan Cisco Packet Tracer.

---

🧠 Ringkasan Modul
Modul *10.4.4 Build a Switch and Router Network* bertujuan agar mahasiswa dapat memahami dan menerapkan konsep dasar routing antar subnet melalui router dan switch.  
Tujuan pembelajaran mencakup:
1. Membangun topologi jaringan sesuai diagram.
2. Mengonfigurasi alamat IPv4 dan IPv6 di router, switch, dan PC.
3. Memverifikasi konektivitas jaringan dengan perintah `ping`.
4. Menganalisis penyebab koneksi gagal dan berhasil antar subnet.

---

🖥️ Topologi Jaringan

![Topologi](Topologi.PNG)

Topologi terdiri dari:
- Router (R1)  
- Switch (S1)  
- PC-A (192.168.1.3)
- PC-B (192.168.0.3) 

Router memiliki dua interface:
- G0/0/0 → 192.168.0.1/24 (ke PC-B)
- G0/0/1 → 192.168.1.1/24 (ke S1 dan PC-A) 

---

Pada tahap awal pengujian, ketika dilakukan ping dari PC-A ke PC-B, hasilnya menunjukkan Request Timed Out.

![Rerhasil Reply](RequestTimedOut.png)

Penyebab RTO:

- Router belum dikonfigurasi, sehingga paket antar subnet tidak dapat diteruskan.
- Interface router masih dalam kondisi shutdown atau IP belum diset.
- Default gateway pada PC belum diarahkan ke router.
- Firewall PC dapat memblokir ICMP request.

Penjelasan:
Karena router belum aktif sebagai penghubung antar subnet (192.168.1.0 ↔ 192.168.0.0), paket ICMP dari PC-A tidak tahu ke mana harus pergi.
Akibatnya, paket tidak sampai ke PC-B dan muncullah pesan Request Timed Out di Command Prompt.

Setelah router dan switch dikonfigurasi dengan benar, pengujian ping dari PC-A ke PC-B berhasil menampilkan Reply from 192.168.0.3.

![Berhasil Reply](BerhasilReply.png)

Penyebab Bisa Reply:

- Router sudah dikonfigurasi dengan IP address dan interface aktif (no shutdown).
- Default gateway pada PC-A sudah diarahkan ke 192.168.1.1 (router).
- Router meneruskan paket ICMP antar subnet secara benar.
- Firewall dimatikan atau mengizinkan ping.

Penjelasan:
Sekarang ketika PC-A mengirim ping, paket dikirim ke router melalui interface G0/0/1 → diteruskan ke G0/0/0 → menuju PC-B.
PC-B merespons paket ICMP itu dan mengirim reply kembali ke PC-A melalui jalur yang sama.
Itulah sebabnya muncul pesan Reply from 192.168.0.3, menandakan koneksi antar subnet sudah berjalan lancar.