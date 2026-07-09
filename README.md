 link : https://verasec.vercel.app/
# Vera AI

**Tarayıcıda yaşayan, hiç unutmayan, gece bile senin için çalışan kişisel yapay zeka işletim katmanı.**

*Sohbet · Kod · 3D · Görsel · Rapor · Güvenlik Laboratuvarı — hepsi tek çatı altında.*

[![PWA](https://img.shields.io/badge/PWA-yükle%20ve%20kullan-3FA9A0?style=flat-square)]()
[![Gemini 2.5 Flash](https://img.shields.io/badge/Motor-Gemini%202.5%20Flash-E4574F?style=flat-square)]()
[![Diller](https://img.shields.io/badge/Dil-TR%20·%20EN%20·%20FR-333333?style=flat-square)]()

</div>

---

## Vera nedir?

Vera, bir sohbet kutusundan çok daha fazlası. Cloudflare Worker üzerinden Gemini 2.5 Flash'a bağlanan, tamamen tarayıcıda çalışan bir **PWA** (Progressive Web App) — kur, ana ekranına ekle, internetsiz bile açılsın. Ama asıl fark yarattığı yer, klasik "soru-cevap" asistanlarının durduğu yerden devam etmesi:

- **Unutmaz.** Projenle ilgili önemli anları ("sensör kalibrasyonunda takıldık, çözüm pull-up direnç oldu" gibi) sessizce not eder ve bir dahaki sohbette bunları hatırlar.
- **Sen uyurken çalışır.** Project Sentinel ile takip ettiğin bir görevin varsa, her gece otomatik bir "Gece Mesaisi" (Nightshift) çalışır ve sabah seni hazır bir brifingle — özet, kontrol listesi, gerekirse kod iskeletiyle — karşılar.
- **Güvenlik bilinci yüksek.** Security Lab, kod/log yapıştırdığında yapılandırılmış bir güvenlik değerlendirmesi (verdict) çıkarır.

---

## ✨ Öne çıkanlar

| | |
|---|---|
| 💬 **Sohbet** | Gemini 2.5 Flash destekli, akan (streamed) yanıtlar, canlı "düşünüyor" göstergesi |
| 🧠 **Vera Hiç Unutmaz** | Sohbetler arası kalıcı proje hafızası — otomatik, sessiz, düşük maliyetli |
| 🌙 **Gece Mesaisi** | Vercel Cron ile her gece çalışan, görevini bir adım ileri taşıyan otomatik brifing üretici |
| 🛰️ **Project Sentinel** | Bitmemiş görevleri takip eden, günlük ilerleme durumunu Redis'te tutan görev motoru |
| 🧪 **Security Lab** | Kod/log analizi → yapılandırılmış güvenlik verdict'i (sızma testi değil, sinyal tespiti) |
| 🩹 **Kendi Kendini Onaran Kod Sandbox'ı** | Pyodide/WebAssembly ile tarayıcıda Python — hata verirse kendini düzeltmeyi dener |
| 🧊 **Metinden 3D Model** | "6cm çaplı dişli" gibi bir tarif ver, döndürülebilir 3D model + indirilebilir STL al |
| 🎨 **Görsel Üretimi** | Stil ön ayarları + Pollinations.ai destekli ücretsiz yedek üretim yolu |
| 📄 **Rapor Üretimi** | Sohbetten doğrudan PDF/PowerPoint çıktısı |
| 📢 **Duyuru Bandı** | Admin panelinden yazılan güncellemeler herkese anında görünür |
| 🌍 **Çoklu Dil** | Türkçe, İngilizce, Fransızca — tam arayüz çevirisi |
| 📱 **Gerçek PWA** | Ana ekrana eklenebilir, service worker ile önbellekli, offline-dostu kabuk |

---

## 🏗️ Nasıl çalışır?

```
┌─────────────────┐      ┌──────────────────────┐      ┌───────────────────┐
│   index.html     │─────▶│  Cloudflare Worker    │─────▶│  Gemini 2.5 Flash  │
│   (PWA arayüzü)  │      │  (proxy + anahtar     │      │  (API)             │
│                  │◀─────│   rotasyonu)          │◀─────│                    │
└────────┬─────────┘      └──────────────────────┘      └───────────────────┘
         │
         │ Sentinel / Hafıza / Duyuru verisi
         ▼
┌──────────────────┐      ┌──────────────────────┐
│ Vercel Serverless │─────▶│   Upstash (Redis)     │
│  API Fonksiyonları│◀─────│                       │
└──────────────────┘      └──────────────────────┘
         ▲
         │  (her gece, cron)
┌──────────────────┐
│  nightshift.js    │
└──────────────────┘
```

- **Ön yüz:** Tek dosyalık `index.html` — framework yok, build adımı yok. Aç ve çalışsın.
- **AI çağrıları:** Cloudflare Worker üzerinden tek bir `GEMINI_API_KEY` ile.
- **Kalıcı veri:** Upstash Redis (Vercel entegrasyonu üzerinden) — görev durumu, hafıza notları, duyurular.
- **Otomasyon:** Vercel Cron, her gece `nightshift.js`'i tetikler; sadece aktif (tamamlanmamış) görevi olan kullanıcılar için çalışır — israf yok.
- **Admin paneli:** `admin.html`, tek bir `ADMIN_KEY` ile korunur; istatistikleri görüntüler, duyuru yayınlar.

---

## 🔒 Gizlilik & kapsam notu

Vera'nın web (PWA) sürümü **bilinçli olarak sınırlı** tutuldu: kamera ile yüz kilidi, donanım fan kontrolü ve yerel ağ taraması gibi özellikler burada **yok** — bunlar masaüstü (PyQt6) sürümüne özel. Hafıza modülü de kişisel veri değil, yalnızca proje/teknik bağlam saklar; her mesajı değil, yalnızca önemli anları (görev tamamlandı / takıldı / plan değişti) not eder.

---

<div align="center">

*Vera AI — bir asistan değil, yanında çalışan bir mürettebat.*

</div>
