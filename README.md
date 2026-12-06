# 👋 Hi, I'm Bülent Efe Temür

**Electrical Engineer (Istanbul Technical University – İTÜ, 2026)** working where **power markets, power systems, data and software** meet.

At **Energy Pool Turkey** I handled EPİAŞ day-ahead and intraday scheduling (GÖP / GİP / KGÜP), imbalance and settlement checks and field data from industrial sites, and built Python/Django tools that replaced manual market workflows. Outside work I build production-style web software, from a **B2B dealer ordering platform with ERP and marketplace integration layers** to a **real-time charity donation tracker**.

🔎 **Open to:** junior / graduate roles in energy trading, power market analytics, energy data, electrical engineering (power systems, lighting, building services) and software.

📄 **CVs:** [General CV (all experience and projects)](https://github.com/bulentefetemur/CVs/blob/main/Bulent_Efe_Temur_General_CV.pdf) · [Energy Trading & Data CV](https://github.com/bulentefetemur/CVs/blob/main/Bulent_Efe_Temur_Energy_CV.pdf) · [Power Systems & Lighting CV](https://github.com/bulentefetemur/CVs/blob/main/Bulent_Efe_Temur_Light_CV.pdf)

---

## ⚡ Experience

**Energy Pool Turkey — Istanbul**

*Junior Energy Trading Specialist · Jul – Oct 2026*
* Daily scheduling, TPYS workflows and reporting for EPİAŞ day-ahead & intraday markets (GÖP / GİP / KGÜP)
* Django + PostgreSQL platform that calculates schedule deviations, imbalance penalties and portfolio KPIs on dashboards
* Month-end settlement checks against market clearing prices; OSOS meter data reconciled with IoT telemetry via REST APIs for TEİAŞ submissions
* Excel financial-energy models for multi-customer portfolio scheduling, imbalance penalties and SLA rules during tenders
* Modbus gateways, routers and industrial switches (VPN, port forwarding) for demand-response sites; panel assembly and commissioning; ISO 27001 asset inventory

*Engineering Intern · Apr – Jun 2026*
* Collected and integrated consumption/generation data from field analyzers at industrial energy sites for GÖP, GİP and KGÜP scheduling
* Cleaned and normalized raw field-device data with Python (Pandas) and visualized it on decision-support dashboards
* Load-optimization tests linking GÖP/GİP market data with forecasting models
* Monitoring with dynamic alerts and KPI tracking that made fault detection easier

**Earlier:** Industrial Rope Access Technician, Olympos Industrial Mountaineering (2021–2023) · Sales Consultant, Decathlon (May–Oct 2019)

---

## 🧩 Software Projects

### 🏬 B2B Dealer Ordering Platform (client project, private)
Dealer ordering platform for a hardware wholesaler, later turned into a brand-neutral white-label template.
* Public storefront and catalog, dealer panel and admin panel; order lifecycle with stock reservation, partial shipments and event history
* Integration layers for **Mikro ERP** (stock and price-list sync via a background worker) and **Trendyol**; multi-currency (EUR/USD) orders with TCMB rates; PayTR card, bank transfer and cheque payments
* Supply-on-demand products, sales visit notes, dealer applications, purchase-pattern alerts and task management, shipped in phases
* Pricing, stock, risk and order rules at **100% unit-test coverage** (Vitest, disposable PostgreSQL)
* **Key Tech:** Next.js 16, TypeScript, Prisma 7, PostgreSQL, Tailwind CSS, Zod, Vitest

### 🌳 [Çınar İçin Tek Yürek](https://github.com/bulentefetemur/cinar-icin-tek-yurek) — Live Donation Tracker (volunteer)
Real-time donation tracking site for a governor-approved charity campaign for a baby with SMA Type 1: live-broadcast and standby modes, animated progress bar, Firebase-secured admin panel. [Live site](https://cinar-icin-tek-yurek.vercel.app/)
* **Key Tech:** Next.js, Tailwind CSS, Framer Motion, Firebase Firestore

### ⏱️ [Session Tracker PWA](https://github.com/bulentefetemur/session-tracker)
iOS-style work/break tracker built as an offline-first Progressive Web App; Web Push, Web Audio and Wake Lock APIs work around iOS background limits.
* **Key Tech:** JavaScript, Service Worker, Web Manifest, Web APIs

### 📅 [Weekly Calendar](https://github.com/bulentefetemur/iCalender)
Weekly planner and to-do app with a 24-hour grid, minute-level task timing and a Gemini assistant that breaks down large tasks. [Live app](https://bulentefetemur.github.io/iCalender/)
* **Key Tech:** HTML, Tailwind CSS, JavaScript, Google Gemini API

### 🤖 AI Web Tools (Python / Flask)
* [AI Recommendation Chatbot](https://github.com/bulentefetemur/AI-CHATBOT): context-aware chatbot with conversation memory and TR/EN UI (OpenAI API)
* [AI Color Palette Generator](https://github.com/bulentefetemur/AI-PALETTE-GENERATOR): 5-color palettes from text prompts using OpenAI JSON mode
* [AI Text Summarizer](https://github.com/bulentefetemur/AI-SUMMARIZER): 2–3 sentence summaries with language detection and theme toggle

---

## 📊 Energy & Engineering Projects

### 📈 Day-Ahead Electricity Demand Forecasting
LightGBM model trained on **17 months of historical load data** to forecast next-day electricity demand. · *Python, Pandas, NumPy, LightGBM*

### 🏭 Market Schedule & Imbalance Platform (internal, Energy Pool Turkey)
Stores market schedules and automates schedule deviation, imbalance penalty and portfolio KPI calculations. · *Django, PostgreSQL, REST APIs*

### 💡 LED Retrofit Potential in a Megacity Context (Research)
**B. E. Temür, L. Erdem Atılgan**, *"LED Retrofit Potential in a Megacity Context: Road Class, Geometry, and Performance Across 15 Istanbul Segments"*, **LS2026 IEEE Sustainable Smart Lighting World Conference, Athens, December 2026.**
* Modeled 15 Istanbul road segments (lighting classes M1–M5) in DIALux evo and checked them against EN 13201 and the 2025 TEDAŞ LED luminaire specification
* Direct LED substitution on existing poles met all photometric criteria in only **4 of 15** segments; geometry-optimized layouts complied in **all 15**
* Optimized layouts cut annual energy use of the 15 modeled kilometers by **67.2% (1,172 MWh/yr, ~545 t CO₂/yr)**; techno-economic comparison of two corridors gave paybacks of **5.9 and 26.1 years**
* **Key Tech:** DIALux evo, EN 13201

### 🔌 Industrial Facility Electrical Distribution & Load Studies
LV/MV distribution, cable sizing, short-circuit, voltage drop and protection coordination; single-line diagrams and panel schedules. · *AutoCAD*

---

## 🛠️ Skills

* **Energy Markets:** EPİAŞ GÖP / GİP / KGÜP, TPYS, imbalance & settlement, OSOS metering, market reporting
* **Data & Programming:** Python (Pandas, NumPy, LightGBM), SQL, PostgreSQL, machine learning, Excel modelling, C/C++
* **Software & Web:** TypeScript, Next.js, React, Prisma, Django, Flask, REST APIs, Tailwind CSS, Firebase, Vitest, PWA, Git/GitHub
* **Power & Hardware:** DIALux evo, AutoCAD, SLD, cable sizing, short-circuit & voltage-drop calculations, protection coordination, TS EN 13201, IoT, Modbus RTU/TCP, routers/VPN

## 🎓 Education & Certifications

* **B.Sc. Electrical Engineering — İTÜ** (ABET-accredited), graduated July 2026
* Data Science Certificate of Expertise — İTÜ Continuing Education Center (Nov 2025 – Feb 2026)
* Python Programming Certificate Program — Mindset Institute (Sep – Oct 2025, 48 h)
* TalentCoders TechCamp 3 — 20+ technical trainings (Aug 2025)
* Basic Canva Training — Öğrenci Kariyeri (Sep – Oct 2025)

## 🧗 Beyond Work

İTÜ Caving Club since 2017: single rope technique instructor, cave rescue team member and lead rigger. Volunteered in remote communications and logistics coordination for the 2023 Kahramanmaraş earthquake response and in the field during the 2021 Manavgat wildfires.

## 📫 Get in Touch

* **LinkedIn:** [linkedin.com/in/bulentefetemur](https://www.linkedin.com/in/bulentefetemur/)
* **Email:** bulentefetemur@gmail.com

---

# 👋 Merhaba, ben Bülent Efe Temür

**İTÜ Elektrik Mühendisliği mezunuyum (2026).** Elektrik piyasaları, güç sistemleri, veri ve yazılımın kesiştiği noktada çalışıyorum.

**Energy Pool Türkiye**'de EPİAŞ gün öncesi ve gün içi planlama (GÖP / GİP / KGÜP), dengesizlik ve uzlaştırma kontrolleri ile endüstriyel sahalardan gelen verilerle çalıştım; manuel piyasa iş akışlarının yerini alan Python/Django araçları geliştirdim. İş dışında ERP ve pazaryeri entegrasyon katmanlı bir **B2B bayi sipariş platformundan** gerçek zamanlı bir **bağış takip sitesine** kadar canlı ortama hazır yazılımlar geliştiriyorum.

🔎 **Açık olduğum pozisyonlar:** enerji ticareti, piyasa analitiği, enerji verisi, elektrik mühendisliği (güç sistemleri, aydınlatma, tesisat) ve yazılım alanlarında junior / graduate roller.

📄 **CV'ler:** [Genel CV](https://github.com/bulentefetemur/CVs/blob/main/Bulent_Efe_Temur_General_CV.pdf) · [Enerji Ticareti & Veri CV](https://github.com/bulentefetemur/CVs/blob/main/Bulent_Efe_Temur_Energy_CV.pdf) · [Güç Sistemleri & Aydınlatma CV](https://github.com/bulentefetemur/CVs/blob/main/Bulent_Efe_Temur_Light_CV.pdf)

## ⚡ Deneyim

**Energy Pool Türkiye — İstanbul**
* *Enerji Ticareti Uzman Yardımcısı (Tem – Eki 2026):* GÖP / GİP / KGÜP günlük planlama, TPYS ve raporlama; program sapması, dengesizlik cezası ve portföy KPI'larını hesaplayan Django + PostgreSQL platformu; ay sonu uzlaştırma; OSOS–IoT veri mutabakatı ve TEİAŞ bildirimleri; ihale dönemi Excel modelleri; Modbus gateway, router ve VPN kurulumu, pano montajı ve devreye alma; ISO 27001 envanteri.
* *Stajyer Mühendis (Nis – Haz 2026):* saha analizörlerinden tüketim/üretim verisinin toplanıp GÖP, GİP ve KGÜP planlamasına entegrasyonu; Python (Pandas) ile veri temizleme ve normalizasyon; karar destek dashboard'ları; piyasa verisi ile tahmin modelleri arasındaki ilişkiyi inceleyen yük optimizasyonu testleri; dinamik uyarı ve KPI izleme ile arıza tespiti.

**Önceki:** İple Erişim Teknisyeni, Olimpos Endüstriyel Dağcılık (2021–2023) · Satış Danışmanı, Decathlon (May–Eki 2019)

## 🧩 Yazılım Projeleri

* **B2B Bayi Sipariş Platformu (müşteri projesi, private):** hırdavat toptancısı için vitrin, bayi ve yönetim panelleri; Mikro ERP ve Trendyol entegrasyon katmanları, stok ayırma, EUR/USD çoklu döviz, PayTR, havale ve çek; temel iş kurallarında %100 birim test kapsamı; markadan bağımsız şablona dönüştürüldü. *Next.js 16, TypeScript, Prisma 7, PostgreSQL, Vitest*
* **[Çınar İçin Tek Yürek](https://github.com/bulentefetemur/cinar-icin-tek-yurek):** SMA Tip-1 hastası Çınar Bebek kampanyası için gönüllü geliştirdiğim gerçek zamanlı bağış takip sitesi. *Next.js, Firebase*
* **[Session Tracker PWA](https://github.com/bulentefetemur/session-tracker):** iOS tarzı, çevrimdışı çalışan çalışma/mola takip uygulaması.
* **[Haftalık Planlayıcı](https://github.com/bulentefetemur/iCalender):** Gemini asistanlı takvim ve yapılacaklar uygulaması.
* **Yapay zekâ web araçları:** [Chatbot](https://github.com/bulentefetemur/AI-CHATBOT), [Renk Paleti](https://github.com/bulentefetemur/AI-PALETTE-GENERATOR), [Metin Özetleyici](https://github.com/bulentefetemur/AI-SUMMARIZER) (Python, Flask, OpenAI API).

## 📊 Enerji & Mühendislik Projeleri

* **Gün öncesi elektrik talep tahmini:** 17 aylık yük verisiyle LightGBM modeli.
* **Piyasa programı & dengesizlik platformu** (Energy Pool, dahili): Django, PostgreSQL.
* **Megakentte LED dönüşüm potansiyeli:** birinci yazarı olduğum makale (B. E. Temür, L. Erdem Atılgan) LS2026 IEEE Sustainable Smart Lighting World Conference'ta (Atina, Aralık 2026) sunuldu. 15 İstanbul yol kesiminde doğrudan LED değişimi EN 13201 kriterlerini yalnızca 4 kesimde sağlarken geometrisi optimize edilen yerleşimler 15 kesimin tamamında uyumlu oldu ve yıllık enerji tüketimini %67,2 (1.172 MWh/yıl) azalttı; DIALux evo.
* **Endüstriyel tesis dağıtım ve yük çalışmaları:** AG/OG, kablo kesiti, kısa devre, gerilim düşümü, koruma koordinasyonu, AutoCAD.

## 🎓 Eğitim & Sertifikalar

İTÜ Elektrik Mühendisliği (ABET, Temmuz 2026) · İTÜ SEM Veri Bilimi Uzmanlık Sertifikası (Kas 2025 – Şub 2026) · Mindset Institute Python Programlama (Eyl – Eki 2025, 48 saat) · TalentCoders TechCamp 3 (Ağu 2025) · Temel Canva Eğitimi (Eyl – Eki 2025)

## 📫 İletişim

[LinkedIn](https://www.linkedin.com/in/bulentefetemur/) · bulentefetemur@gmail.com
