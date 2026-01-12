
# 🚀 VideoTranscribe AI - Kullanım Kılavuzu

Bu uygulamayı başka bir bilgisayarda çalıştırmak için şu 3 basit adımı yapmalısınız:

### 1. Hazırlık (Sadece bir kez)
Bilgisayarda **Node.js** yüklü olmalıdır. Yüklü değilse [nodejs.org](https://nodejs.org/) adresinden "LTS" olanı indirip kurun (Sadece ileri-ileri diyerek kurun).

### 2. Kurulum
Klasörü bilgisayara kopyalayın. Klasörün içindeyken bir terminal (komut satırı) açın ve şunu yazın:
```bash
npm install
```
Bu komut, uygulamanın çalışması için gereken "motoru" kuracaktır.

### 3. Çalıştırma
Uygulamayı başlatmak için terminale şunu yazın:
```bash
npm run dev
```
Ekranda çıkan `http://localhost:5173` gibi bir link göreceksiniz. O linke tıkladığınızda uygulama açılacaktır.

---

### 🔑 API Anahtarı Hakkında
Klasörün içine `.env` adında bir dosya oluşturun ve içine şunu yapıştırın:
`VITE_GEMINI_API_KEY=KENDİ_ANAHTARINIZ`
