# DuvanShot — Gizlilik Politikası / Privacy Policy

**Son Güncelleme / Last Updated:** 17 Aralık 2026 / December 17, 2026  
**Geliştirici / Developer:** Enes Duvan (`enesduvan0@gmail.com`)

---

## Türkçe (TR)

### 1. Genel Bakış
DuvanShot, ekran görüntülerinizi cihazınızda yerel olarak tarayan, metinleri çıkaran (OCR) ve kategorilere ayıran gizlilik odaklı bir dijital hafıza uygulamasıdır.

### 2. Toplanan ve İşlenen Veriler
- **Ekran Görüntüleri ve Metinler:** Yalnızca sizin açıkça seçtiğiniz veya izin verdiğiniz ekran görüntüleri cihaz içi ML Kit OCR motoru ile işlenir.
- **Sunucuya Aktarım Yoktur:** Ekran görüntüleri, çıkarılan metinler, hatırlatıcılar ve kategoriler **hiçbir uzak sunucuya gönderilmez, üçüncü taraflarla paylaşılmaz ve reklam amacıyla kullanılmaz**.
- **Şifreli Yerel Depolama:** Çıkarılan OCR metinleri ve öneri verileri Android Keystore tabanlı AES-GCM şifreleme ile yalnızca cihazınızın özel uygulama dizininde saklanır ve bulut yedeklemesinden hariç tutulur.

### 3. Kullanılan İzinler ve Amaçları
- **Medya / Galeri Okuma (`READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE`):** Yeni alınan ekran görüntülerini otomatik algılamak ve kullanıcı başlattığında galerideki mevcut ekran görüntülerini taramak için kullanılır. İsteğe bağlıdır; verilmezse yalnızca sistem fotoğraf seçicisi ile tek tek görsel seçilebilir.
- **Bildirim İzni (`POST_NOTIFICATIONS`):** Yeni ekran görüntüsü analiz edildiğinde kategori ve metin özeti göstermek ve kullanıcının onayladığı yerel hatırlatıcıları zamanında bildirmek için kullanılır. Hassas kart/kimlik bilgileri bildirimlerde maskelenir.
- **Ön Plan Servisi (`FOREGROUND_SERVICE_DATA_SYNC`):** Kullanıcı "Otomatik Algılama" özelliğini etkinleştirdiğinde yeni ekran görüntülerini anlık tespit etmek için çalışır ve Ayarlar ekranından istenildiği zaman kapatılabilir.

### 4. Veri Silme ve Kontrol
Tüm veriler yalnızca cihazınızda bulunur. Uygulama içinden kayıtları silebilir veya uygulamayı kaldırarak tüm yerel şifreli verileri kalıcı olarak temizleyebilirsiniz.

### 5. İletişim
Gizlilik politikamızla ilgili sorularınız için: `enesduvan0@gmail.com`

---

## English (EN)

### 1. Overview
DuvanShot is a privacy-first digital memory app that scans, extracts text from (OCR), and organizes your screenshots locally on your device.

### 2. Data Collection & Processing
- **Screenshots & Extracted Text:** Only screenshots you explicitly select or grant access to are processed using on-device ML Kit OCR.
- **No Server Uploads:** Screenshots, extracted texts, reminders, and categories are **never transmitted to external servers, never shared with third parties, and never used for advertising**.
- **Encrypted Local Storage:** Extracted OCR text and suggestion metadata are encrypted using Android Keystore (AES-GCM), stored exclusively in private app storage, and excluded from cloud backups.

### 3. Permissions & Purpose
- **Photos / Media Access (`READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE`):** Used to automatically detect newly captured screenshots and scan existing gallery screenshots when initiated by the user. This permission is optional.
- **Notifications (`POST_NOTIFICATIONS`):** Used to display category and text alerts for newly analyzed screenshots and to deliver user-approved local reminders. Sensitive card and ID values are masked in notifications.
- **Foreground Service (`FOREGROUND_SERVICE_DATA_SYNC`):** Runs only when the user enables Auto-Detection to monitor newly saved screenshots and can be disabled anytime in Settings.

### 4. Data Deletion & Control
All data remains strictly on your device. You can delete items inside the app or uninstall the app at any time to permanently erase all local encrypted data.

### 5. Contact
For privacy questions, contact: `enesduvan0@gmail.com`
