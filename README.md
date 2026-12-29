<p align="center">
  <img src="assets/ra_labkontrol.png" alt="RA LabKontrol Logo" width="140" />
</p>

<h1 align="center">RA LabKontrol</h1>

<p align="center">
  <strong>Bilişim ve Elektronik Laboratuvarları için Yerel Ağ (LAN) Sınıf Yönetim, Canlı İzleme, Kahoot Sınav ve Dosya Yönetim Sistemi</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/S%C3%BCr%C3%BCm-v2.6.0-0067c0?style=for-the-badge" alt="Version" />
  <img src="https://img.shields.io/badge/Windows-7%20%2F%208%20%2F%2010%20%2F%2011%20(64--bit)-2563eb?style=for-the-badge" alt="Windows" />
  <img src="https://img.shields.io/badge/Pardus-ETAP%2023.4%20(amd64)-059669?style=for-the-badge" alt="Pardus" />
  <img src="https://img.shields.io/badge/Ba%C4%9F%C4%B1ml%C4%B1l%C4%B1k-%C3%87evrimd%C4%B1%C5%9F%C4%B1%20Haz%C4%B1r-7c3aed?style=for-the-badge" alt="Offline Ready" />
</p>

---

## 📥 İndirme (Son Sürüm — v2.6.0)

En güncel kurulum paketlerini **[Releases (Sürümler) Sayfasından](https://github.com/ramazanakindesign/RA-LabKontrol/releases/latest)** tek tıkla indirebilirsiniz:

| Paket | Hedef Bilgisayar | Doğrudan İndir |
|---|---|---|
| **Öğretmen Programı (`RA_LabKontrol.exe`)** | Windows 7–11 (64-bit) | [⬇️ RA_LabKontrol_Ogretmen_Win7_11.zip](https://github.com/ramazanakindesign/RA-LabKontrol/releases/latest/download/RA_LabKontrol_Ogretmen_Win7_11.zip) |
| **Öğrenci Hizmet Paketi** | Windows 7–11 (64-bit) | [⬇️ RA_LabKontrol_Ogrenci_Win7_11.zip](https://github.com/ramazanakindesign/RA-LabKontrol/releases/latest/download/RA_LabKontrol_Ogrenci_Win7_11.zip) |
| **Öğrenci Paketi (`.deb` Çevrimdışı)** | Pardus ETAP 23.4 (`amd64`) | [⬇️ RA_LabKontrol_Ogrenci_Pardus_23_4_amd64.deb](https://github.com/ramazanakindesign/RA-LabKontrol/releases/latest/download/RA_LabKontrol_Ogrenci_Pardus_23_4_amd64.deb) |

---

## ✨ Öne Çıkan Özellikler

- **🖥️ Canlı Sınıf Ekran Duvarı:** Bağlı tüm öğrenci ekranları mevcut pencereyi otomatik dolduracak şekilde dinamik olarak boyutlanır; tek tıkla tam ekran izleme ve uzaktan fare/klavye kontrolü (`Boşluk` tuşu ile hızlı kontrol açma).
- **📡 Ekran Yayınlama (Göster & Öğrenci Göster):** Öğretmen ekranını veya seçili bir öğrencinin ekranını tüm sınıfa tam ekran canlı yayınlama.
- **🏆 Kopya Korumalı Kahoot & Anlık Canlı Soru Merkezi:**
  - Öğrenciye özel şık karıştırma (yan yana oturan PC'lerde farklı şık sırası/rengi).
  - Cevap işaretlendikten sonra seçilebilir sürede (varsayılan `1 sn`) ekranın otomatik kapanması.
  - Hız odaklı doğru puanlama + süre arttıkça artan yanlış ceza puanı.
  - Otomatik soru geçişi (`⏩ Oto Geçiş`), otomatik ara puan tablosu (`🏆 Oto Puan`), herhangi bir sorudan başlatma ve sınav esnasında soru atlama.
  - Excel (`.xlsx`/`.csv`) ile görselli sınav içe aktarma, Windows temalı ayrı soru/görsel düzenleyici ve tek tıkla tüm soruların yedeğini alma/geri yükleme.
- **📥 İş Topla & Dosya Dağıtma:**
  - Öğrencilere hedef klasör seçerek (yoksa otomatik oluşturarak) toplu dosya dağıtma ve PDF kütüphanesini uygulama gibi açtırma.
  - **İş Topla** menüsüyle istenen dosya formatlarını (`.pdsprj`, `.pdf`, `.py`, `.docx` vb.) sınıf + tarih klasörü altına öğrenci adıyla ziplemeden toplama ve öğrenciye yeşil/kırmızı bildirim gönderme.
  - Arka planda öğrenci klasörlerinde gezinme ve tekil bilgisayardan sessiz dosya alma.
- **🏫 Sınıf, Ders, Yoklama & Kalıcı Puan Sistemi:** Excel ile sınıf listesi yükleme, tek tıkla eski kayıtlardan bilgisayarlara isim atama, ders bazlı puan takibi ve yerleşik form/anket oluşturucu.
- **🔒 Sınıf Kontrolü & Güç Yönetimi:** Ekran kilitleme, uygulama izin/engel politikası, hızlı program başlatma, sohbet, rastgele öğrenci seçici, toplu/tekil kapatma, yeniden başlatma ve Wake-on-LAN.

---

## 🚀 Hızlı Kurulum

### 1. Öğretmen Bilgisayarı (Windows 7–11 64-bit)
1. `RA_LabKontrol_Ogretmen_Win7_11.zip` dosyasını bir klasöre (ör. `C:\RA_LabKontrol`) çıkarın.
2. İlk seferde **`Guvenlik_Duvari_Ac_Yonetici.bat`** dosyasına sağ tıklayıp **Yönetici olarak çalıştır** deyin.
3. **`RA_LabKontrol.exe`** dosyasına çift tıklayın.
   > *Windows SmartScreen uyarısı çıkarsa:* **Ek bilgi → Yine de çalıştır** seçeneğini tıklayın.

### 2. Öğrenci Bilgisayarları (Windows 7–11 64-bit)
1. `RA_LabKontrol_Ogrenci_Win7_11.zip` dosyasını öğrenci bilgisayarına çıkarın.
2. **`Hizmet_Kur_Win7_Yonetici.bat`** dosyasına sağ tıklayıp **Yönetici olarak çalıştır** deyin.
3. Bilgisayar açıldığında hizmet otomatik çalışır ve yerel ağdaki öğretmen bilgisayarını kendiliğinden bulur.

### 3. Öğrenci Bilgisayarları (Pardus ETAP 23.4 — Çevrimdışı)
1. `RA_LabKontrol_Ogrenci_Pardus_23_4_amd64.deb` dosyasına çift tıklayıp **Pardus Paket Kurucu** ile kurun *(veya terminalden `sudo dpkg -i RA_LabKontrol_Ogrenci_Pardus_23_4_amd64.deb`)*.
2. İnternet bağlantısı gerektirmez; tüm bağımlılıklar pakete gömülüdür.

---

## ⚙️ Aynı Okul Ağında Birden Fazla Laboratuvar
Aynı yerel ağda (LAN) birden fazla öğretmen aynı anda kullanacaksa her sınıfın karışmaması için `config.example.json` dosyasının adını `config.json` yapın ve `"room_name"` ile `"room_secret"` alanlarını her laboratuvar için farklı belirleyin.
