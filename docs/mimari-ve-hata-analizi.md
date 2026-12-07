# Hibrit Regex ve Kademeli LLM Okuma ile Lead Zenginleştirme

## 1. Amaç ve Yaklaşım
Firma sitelerinden otomatik lead ve profil bilgisi çıkarırken tüm ham sayfa metnini doğrudan modele göndermek token maliyetini artırır[cite: 116]. Bu çalışmada önce **Regex** ile hızlı/düşük maliyetli kontrol ve süzme uygulanmış; ardından **Dar Okuma (8K)** ve kritik alan eksikliklerinde **Geniş Okuma (20K)** yaklaşımı kurgulanmıştır[cite: 117, 118].

## 2. Kullanılan Bileşenler
- **Otomasyon Motoru:** Self-Hosted n8n (koşullu dallanma ve JSON ayrıştırma)[cite: 119].
- **Web Kazıma:** Yerel Firecrawl API (ana sayfa ve iletişim/alt sayfa taraması)[cite: 117, 119].
- **Yapay Zekâ Modeli:** Gemini (`Gemini 3.8 Flash` entegrasyonu)[cite: 119].
- **Çıktı Alanları:** `firma`, `web_sitesi`, `okuma`, `sektor`, `urun_hizmetler`, `ozet`, `yetkili`, `adres`, `ihracat_yapiyor`, `uygunluk_notu`, `eposta`, `telefon`, `ham_karakter`, `gonderilen_karakter`, `tam_okuma_token`, `gonderilen_token`, `ileri_token`, `token_tasarrufu_yuzde`, `kritik_eksik` ve `hata`[cite: 120].

## 3. Karşılaşılan Teknik Zorluklar ve Gözlemler
- **Model Güncellemesi (`404`):** İlk aşamada karşılaşılan `404` model hatası, model yapılandırmasının `Gemini 3.8 Flash` ile güncellenmesiyle giderilmiştir[cite: 119, 120].
- **Koşul Mantığı:** Dallanma koşullarındaki `AND/OR` düzenlemeleriyle akış dallarının doğru çalışması sağlanmıştır[cite: 119, 120].
- **Bot Koruması ve Tarama Kısıtları:** Bazı sitelerde bot koruması nedeniyle ham metin çekimi engellenmiş; sayfa taranamadığında veya veri gelmediğinde alanların boş/hata kaydıyla döndüğü gözlemlenmiştir[cite: 120].
- **API Hız Sınırı (`503`):** Ücretsiz/yoğun kullanım koşullarında `503` yoğunluk uyarısı ile karşılaşılmıştır[cite: 120].
