# KELOMPOK 6_SISTEM TERTANAM_TUGAS BESAR

# Implementasi FreeRTOS pada Sistem Deteksi Level Air Otomatis
Dengan indikator LED, buzzer, dan prediksi peringatan dini (AI)

*Proyek Besar Sistem Tertanam, Teknik Elektro, Telkom University*

## 👥 Anggota
- Gabriel M. Simanjuntak (101022400282)
- Farhan Ali Tsanyan (101022430001) 
- Ramdhani Pentana ( 101022400014)
  
## 📌 Latar Belakang
Air dapat meluap karena pemantauan manual terlambat. Sistem ini memantau level air secara otomatis dan memberi peringatan.

## 🔧 Komponen
| Komponen | Pin | Fungsi |
|---|---|---|
| ESP32-S3 | - | Pengendali utama dan Wi-Fi |
| HC-SR04 | Trig 15, Echo 2 | Mengukur level air |
| LED | GPIO 5 | Indikator visual |
| Buzzer | GPIO 18 | Alarm suara |

## ⚙️ Task FreeRTOS
| Task | Prioritas | Core | Fungsi |
|---|---|---|---|
| TaskSensor | 3 | 1 | Membaca sensor tiap 1 detik |
| TaskAI | 2 | 1 | Memprediksi waktu air mencapai ambang |
| TaskAlarm | 2 | 1 | Mengatur LED dan buzzer |
| TaskTelegram | 1 | 0 | Mengirim notifikasi Telegram |
| TaskMonitor | 1 | 1 | Menampilkan status di Serial Monitor |

Data antar-task dikirim lewat `queueJarak` dan `queueHasil`.

## 🧠 Cara Kerja Prediksi
TaskAI menyimpan 5 pembacaan terakhir, lalu menghitung laju kenaikan air dengan regresi linear.

`ETA = (3 cm - tinggi air) / laju kenaikan`

Jika ETA kurang dari 60 detik, peringatan dini aktif.

## 🔗 Link
- Video YouTube: [isi link]
- Simulasi Wokwi: https://wokwi.com/projects/483463793048962049
