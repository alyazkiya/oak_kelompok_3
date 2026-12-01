# IRQ Defender: Smart Home Voice Assistant

Game edukasi interaktif (Web HTML5) untuk proyek akhir **Organisasi dan Arsitektur Komputer** (Sains Data FATISDA UNS), **Kelompok 3**.

Topik: interrupt-driven I/O pada mikrofon *always-on*, prioritas interupsi (nested interrupt), dan DMA, dengan konteks SDG 3 (keselamatan lansia).

## Anggota (Kelompok 3, Kelas B)

| No | Nama | NIM |
|---|---|---|
| 1 | Alya Azkiya Zulfa | 21114032610008 |
| 2 | Hanifa Naafi Ramadhani | 21114032610028 |
| 3 | Tsaqifa Hilmi Prajna Fawzia | 21114032610058 |

## Cara menjalankan

- **Online:** buka [https://alyazkiya.github.io/oak_kelompok_3/](https://github.com/alyazkiya/oak_kelompok_3)
- **Lokal:** unduh `index.html`, lalu klik dua kali agar terbuka di browser (Chrome, Edge, atau Firefox). Game memuat Tailwind dan font dari internet, jadi sambungkan internet agar tampilan lengkap.

## Cara bermain

- Pemain berperan sebagai interrupt controller. Layani sinyal interupsi menurut prioritas: IRQ 0 (darurat lansia) > IRQ 1 (suara) > IRQ 2 (suhu) > IRQ 3 (cloud).
- Tombol `1` sampai `4` melayani IRQ 0 sampai IRQ 3. `Spasi` mengaktifkan DMA Shield saat bilahnya penuh.
- Mode Arcade berlangsung 60 detik. Mode Demo Presentasi tersedia tanpa batas waktu.
- Di akhir permainan, Dashboard Analitik menampilkan skor dan metrik kinerja.

## Catatan

Angka pada dashboard bersifat ilustratif untuk keperluan edukasi (misalnya latensi diskalakan dan baseline polling ditetapkan 42 ms), bukan hasil pengukuran perangkat keras nyata.
