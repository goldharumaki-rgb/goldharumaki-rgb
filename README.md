# 🌸 Bot Pengingat Kanji & Kosakata Jepang

Bot Telegram yang mengirim **5 kanji + 5 kosakata** setiap pagi jam 6 secara otomatis.

## ✨ Fitur

- 🀄 **100 kanji** (N5-N4) dengan bacaan & contoh kalimat
- 📚 **100+ kosakata** N5 dengan romaji & contoh
- 🔄 **Anti-pengulangan** — item yang sudah dikirim tidak akan muncul lagi sampai semua habis
- ⏰ **Jadwal otomatis** jam 6 pagi (timezone Tokyo/WIB+2)
- 💾 **State tersimpan** — tetap ingat progress meski bot di-restart

## 📋 Prasyarat

- Python 3.9+
- Akun Telegram
- Bot Telegram (dari @BotFather)

## 🚀 Cara Setup

### 1. Buat Bot Telegram

1. Buka Telegram, cari **@BotFather**
2. Ketik `/newbot`
3. Ikuti instruksi, lalu simpan **TOKEN** yang diberikan

### 2. Dapatkan Chat ID kamu

1. Kirim pesan apa saja ke bot yang baru dibuat
2. Buka browser, akses:
   ```
   https://api.telegram.org/bot<TOKEN_KAMU>/getUpdates
   ```
3. Cari nilai `"id"` di dalam `"chat"` — itulah Chat ID kamu

### 3. Install & Jalankan

```bash
# Clone / download folder ini, lalu masuk ke folder
cd kanji-bot

# Jalankan setup otomatis
chmod +x setup.sh
./setup.sh
```

Atau manual:
```bash
pip3 install -r requirements.txt
cp .env.example .env
# Edit .env, isi TOKEN dan CHAT_ID
python3 bot.py
```

### 4. Konfigurasi `.env`

```env
TELEGRAM_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
TELEGRAM_CHAT_ID=987654321
SEND_HOUR=6
SEND_MINUTE=0
```

## 📱 Contoh Pesan

```
🌸 Hafalan Harian — Senin, 10 Juni 2025
━━━━━━━━━━━━━━━━━━━━━

🀄 KANJI HARI INI

1. 山
   📖 Bacaan: さん・やま
   💡 Arti: gunung
   📝 Contoh: 富士山 (ふじさん) = Gunung Fuji

...

📚 KOSAKATA HARI INI

1. おはようございます
   🔤 Romaji: ohayou gozaimasu
   💡 Arti: selamat pagi (sopan)
   📝 Contoh: おはようございます！今日もよろしく。

━━━━━━━━━━━━━━━━━━━━━
✨ 頑張ってください！
Semangat belajar hari ini! 🎌
```

## ⚙️ Opsi Lanjutan

### Ubah Jam Pengiriman
Edit di `.env`:
```env
SEND_HOUR=7    # jam 7 pagi
SEND_MINUTE=30 # jam 7:30
```

### Kirim ke Grup
Isi `TELEGRAM_CHAT_ID` dengan ID grup (biasanya negatif, contoh: `-1001234567890`)

### Menambah Kanji/Kosakata
Edit list `KANJI_LIST` dan `VOCAB_LIST` di `bot.py`.

### Auto-start saat Server Reboot
Setup script otomatis membuat systemd service. Atau gunakan PM2:
```bash
npm install -g pm2
pm2 start bot.py --interpreter python3
pm2 startup
pm2 save
```

## 📁 Struktur File

```
kanji-bot/
├── bot.py           # Bot utama
├── requirements.txt # Dependensi Python
├── .env.example     # Template konfigurasi
├── .env             # Konfigurasi kamu (jangan di-share!)
├── sent_state.json  # Progress hafalan (auto-dibuat)
└── setup.sh         # Skrip setup otomatis
```

---
頑張ってください！🎌
