# n8n ile Maliyet Odaklı Lead Zenginleştirme: Hibrit Regex ve Kademeli LLM Okuma Mimarisi

Bu depo; **self-hosted n8n** ve **yerel Firecrawl API** kullanarak firma web sitelerinden veri toplayan, ham metin kaynaklı yüksek token maliyetini azaltmak için **Regex kontrolü** ile **kademeli okuma (Dar Okuma 8K -> Geniş Okuma 20K)** stratejisini birleştiren ve yapılandırılmış firma profili/lead çıktısı üreten otomasyon çalışmasını içerir[cite: 116, 117, 118, 119].

> **Kapsam ve Bulgular Notu:** Çalışmada `404` model hatası, `AND/OR` koşul düzenlemesi, büyük sitelerdeki bot koruması ve ücretsiz katmanda karşılaşılan `503` hız sınırı gibi gerçek ortam durumları ile tarama başarısızlığı/boş alan çıktıları dürüstçe kaydedilmiştir[cite: 119, 120].

---

## Mimari ve 4 Aşamalı Seyrek Okuma Stratejisi

1. **Yerel Firecrawl ile Tarama:** Ana sayfa ve ilgili alt/iletişim sayfalarından veri çekilir[cite: 117, 119].
2. **Regex Kontrolü:** Maliyet doğurmadan e-posta vb. kalıpların tespiti ve içerik süzme/token hesabı yapılır[cite: 117, 118].
3. **Kademeli LLM Okuma (`Dar Okuma 8K` -> `Geniş Okuma 20K`):** Önce dar metin/özet ile hızlı çıkarım denenir; kritik alanlar eksikse daha geniş okuma (`20K`) adımına geçilir[cite: 117, 118].
4. **Yapılandırılmış JSON Şeması:** Sektör, özet, yetkili, adres, ihracat durumu, uygunluk notu, e-posta, telefon ve token/karakter metrikleri tek şemada toplanır[cite: 118, 119, 120].

---

## Kaynaklar ve Bağlantılar

- **Workflow Kaynağı (Gumroad):** https://aliilhann.gumroad.com/l/swxecx[cite: 114]
- **Teknolojiler:** Self-Hosted n8n, Yerel Firecrawl API, Regex, Gemini (`Gemini 3.8 Flash` yapılandırması)[cite: 117, 118, 119]

---

## Depo İçeriği

- `README.md` — Mimari özeti, kademeli okuma stratejisi, kaynak bağlantısı ve depo haritası[cite: 116, 117, 118, 119].
- `docs/mimari-ve-hata-analizi.md` — Akış adımları, çıktı JSON şeması, karşılaşılan teknik zorluklar ve çözümleri[cite: 117, 119, 120].
- `evidence/sample-lead-output.json` — Raporlanan çıktı alanlarını ve boş/hata durumlarını gösteren örnek JSON yapısı[cite: 120].
- `references/kaynaklar.md` — Çalışma kaynağı ve kullanılan bileşenlerin listesi[cite: 114, 119].
