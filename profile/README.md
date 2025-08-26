# Novent · Enterprise Overview

> **ERP · CRM · AI**  — Çok kanallı ticareti, finansal süreçleri ve müşteri etkileşimini tek çatı altında ölçeklenebilir SaaS mimarisiyle birleştiriyoruz.

---

## Vizyon

Dünyaya entegre, **çok kiracılı (multi‑tenant)**, güvenli ve ölçülebilir yazılım ürünleriyle işletmelerin operasyonlarını otomatize etmek, veriyle karar alma kültürünü yaygınlaştırmak.

## Ürün Portföyü

### Novent ERP

Modüler ERP ve pazaryeri/e‑fatura entegrasyon platformu.

* **Stok & Depo (WMS)**, barkod, toplu sayım
* **Pazaryeri entegrasyonları:** Trendyol, Hepsiburada, Shopify (vb.)
* **E‑Fatura entegratörleri:** E‑Faturam, İşNet, QNB eÇözüm, Sovos, EDM
* **Finans & Muhasebe** akışları, raporlama
* **Mobil uygulama (Flutter)**, saha operasyonları

### Asistone

Omnikanal **CRM + Yapay Zekâ** asistanı: Instagram, Facebook ve **WhatsApp Cloud API** üzerinden müşteri mesajlarına yanıtlar, sipariş ve kargo sorularını otomatik çözer, **Shopify** ile sipariş/ürün bilgisi senkronize eder.

* **AI destekli sohbet** ve bilgi tabanı (KB) yanıtları
* **Lead yönetimi** ve etiket tabanlı kampanyalar (WhatsApp)
* **Sipariş takibi** ve otomatik FAQ yanıtları

---

## Mimari & Teknoloji Yığını

* **Backend:** NestJS (TypeScript), **Prisma + PostgreSQL**, **Redis**, **BullMQ**
* **Frontend:** Next.js + Tailwind + shadcn/ui
* **Mobil:** Flutter
* **Kimlik & Güvenlik:** JWT (RS256), RBAC, hız limitleri, Helmet, CORS
* **Gözlemlenebilirlik:** OpenTelemetry, dağıtık izleme, metrikler ve log korelasyonu
* **Altyapı:** Docker, GitHub Actions CI/CD, çok ortam (dev/stage/prod)
* **Çok kiracılı mimari:** şirket başına izolasyon (DB/şema), otomatik alt alan adı ve kurulum

## Güvenlik & Uyumluluk

* **Veri şifreleme**: transit (TLS) ve bulut sağlayıcı şifreleme‑at‑rest
* **KVKK/GDPR prensipleri**: amaçla sınırlı veri, saklama politikaları, denetim izleri
* **En az ayrıcalık** (least‑privilege), düzenli bağımlılık taraması ve zafiyet yönetimi
* **Günlükleme**: güvenlik olayları ve erişim izleri için merkezi loglama

---

## Mühendislik Standartları

* **Sürümleme:** Semantic Versioning (SemVer)
* **Branch modeli:** trunk‑based; `main` korumalı, `feat/*`, `fix/*`, `chore/*`
* **Commit formatı:** Conventional Commits; otomatik CHANGELOG
* **Kod kalitesi:** ESLint, Prettier, zorunlu PR review (≥1 onay), kapsama kontrolü
* **Testler:** Unit (Jest), e2e (Playwright), sözleşme testleri
* **CI/CD:** GitHub Actions; her PR için **preview** ortamı; `main` merge → staging deploy; release tag → production
* **Gözlemlenebilirlik:** OTel tracing, metrikler, APM panoları; hata izleme ve uyarılar

## Organizasyon & Depo Adlandırma

* **Uygulamalar:** `novent-erp-*`, `asistone-*`
* **Mobil:** `*-mobile`
* **Ön yüz:** `*-frontend`
* **Arka uç:** `*-backend`
* **Ortak kütüphaneler:** `libs-*`
* **Altyapı & IaC:** `infra-*`
* **Şablonlar:** `templates-*`, `.github` (issue/PR template’leri)

## Issue & PR Süreci

1. **Issue türleri:** `feature`, `bug`, `chore`, `docs`, `security`
2. **Etiketler:** `priority:{low,medium,high}`, `area:{api,frontend,mobile,infra}`
3. **PR checklist:** testler yeşil, lint temiz, dokümantasyon güncel, breaking changes işaretli

## Ortamlar

* **Development** → izolasyonlu developer ortamları
* **Staging** → üretimle aynı altyapı, demo/verifikasyon
* **Production** → çok bölgeli (multi‑region) ölçeklendirme hedefi, mavi‑yeşil/kademeli yayın stratejisi

## Yol Haritası (2025 · Q3–Q4)

* Asistone: Gelişmiş **kampanya orkestrasyonu** ve **segmentasyon**
* Novent ERP: **Gelişmiş WMS** (rota optimizasyonu, slotting), **e‑arşiv/e‑irsaliye** entegrasyonları
* **Güvenlik:** SSO/SAML entegrasyonu, tenant düzeyi **KMS** anahtar yönetimi
* **Analitik:** yerleşik pano ve olay temelli (event‑driven) analitik

## Lisans & Sahiplik

Kurumsal depolar **Novent** mülkiyetindedir. Açık kaynak depolar ilgili lisans dosyasında belirtilir.

## İletişim

Kurumsal sorular ve iş birlikleri için ilgili depolardaki **Issues**/**Discussions** kanallarını kullanın. Güvenlik bildirimleri için `SECURITY.md` (yakında) yönergelerini izleyin.
