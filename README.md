# Hi, I'm Noy 👋

**Technical Product & QA Manager** · EV charging · IoT · mobility

20+ years across hardware, software, mobile and web. For the last eight I was at a large energy and retail group, growing from QA specialist to **QA Manager** and taking products from BRD/PRD to production. Most of that work was in **EV charging**: the driver journey in the app and at the charger, the full charging flow (Android Auto / CarPlay, payment, loyalty, idle fees), and OCPP-level troubleshooting in the field. Beyond EV charging I worked on **digital wallet**, **in-app fueling and payment**, and a **customer loyalty program** with points, redemptions and many partner integrations.

**Highlights:** led QA teams of up to 15 (onshore and offshore) · set up the integration test lab · built Copilot skills that cut QA time by 30-40% (two Certificates of Excellence)

Today I build products end to end with Claude Code. The projects below are what I build on my own time.

> 💼 **Open to** Product Manager roles in EV charging, IoT and mobility, and QA and engineering quality leadership in hardware-software products.

> 🔒 Source code is private (two of these are commercial products in development). Most are work in progress, and each page has an honest status section.

---

## Projects I'm building

| | Project | What it is | Stack | Status |
|---|---|---|---|---|
| 🦖 | **[Bip AI digital assistant: a voice assistant on a pocket device](projects/bip-ai-digital-assistant.md)** | A Hebrew-speaking personal assistant with an animated face, living on a 1.1" stick. Separate kid and parent profiles, real tools (calendar, smart home, weather, reminders), and answers that start speaking within seconds. | ESP32-S3 · Python / FastAPI · Claude agent · local speech-to-text | 🟢 In daily use |
| 🛠️ | **[3D Modeling: design and 3D-print parts by talking](projects/3d-modeling.md)** | A Windows and Android app for people with no CAD knowledge: describe a part or show a photo, and an AI assistant builds an editable 3D model, checks it, slices it and sends it to the home printer, then follows the print and notifies the phone. | JavaScript · Flutter · WebAssembly geometry · Claude | 🟢 In daily use |
| 🔍 | **[EV Pre-Purchase Inspection](projects/ev-inspection-stick.md)** *(working title)* | A pocket device and service that give buyers of used electric ATVs and motorbikes an objective condition report on the spot, before they pay. Details under wraps. | ESP32-S3 firmware · Python | 🟡 Pilot on real vehicles |
| 🏍️ | **[Rider Companion for electric ATVs](projects/rider-stick.md)** *(working title)* | A device the rider carries: one-press guest mode with a speed cap, "how far can I still go" based on real riding, and spoken alerts. Details under wraps. | ESP32-S3 firmware · on-device voice | 🟡 Built & tested, field test next |
| 📦 | **[ImportShield: import tracking & feasibility app](projects/importshield.md)** | A mobile app for personal importers. *Before* you buy: may I import this, and what will it really cost to my door? *After* you buy: where is it, is it late, and what evidence do I have? | Flutter · Supabase (Postgres, RLS, Edge Functions) · Riverpod | 🟡 Working beta on device |
| 🗺️ | **[TrailPulse: off-road group navigation](projects/trailpulse-offroad-nav.md)** | Navigation for off-road riders: live group map, in-group SOS with "navigate to them", voice turn-by-turn, a 3D terrain map, ride recording and competitions. Started on low-code, migrated to an open stack. | React · Supabase Realtime · MapLibre 3D | ⏸️ Field-tested, paused |

Also: **[ai-automation-portfolio](https://github.com/noy-ai-automation/ai-automation-portfolio)**, workflow automations built with n8n.

---

## How I work

- **Spec first.** Each product has a written PRD and every decision is dated, so I know why something is the way it is.
- **Tests as a habit.** Unit tests for data parsers, database tests for security policies, widget tests for UI. Hundreds per project.
- **Safety by design.** Anything that touches a vehicle's behavior can only make it safer, is fully reversible, and acts only while the vehicle is standing still.
- **AI as a teammate.** I build with AI coding agents, and I build AI *into* products: agents with tools, streaming voice, guarded permissions.

## Skills

**Product & quality:** `Product Management` `EV Charging` `CSMS` `OCPP` `Digital Payments` `Digital Wallet` `Loyalty Programs` `IoT` `System Integration` `APIs` `Agile/Scrum` `Jira` `Testmo` `Postman` `SQL`

**AI & building:** `Claude Code` `Copilot` `ESP32-S3 / M5Stack` `PlatformIO` `C++` `Bluetooth LE` `Python` `FastAPI` `Flutter / Dart` `Supabase` `PostgreSQL` `Edge Functions` `Claude Agent SDK` `Whisper` `n8n` `Git`

---

<div dir="rtl">

## בעברית

**מנהל מוצר טכני ומנהל QA.** יותר מ-20 שנות ניסיון בחומרה, תוכנה, מובייל ו-Web, מתוכן 8 שנים בקבוצה גדולה בתחום האנרגיה והקמעונאות (מ-QA ועד מנהל QA), בעיקר בטעינה לרכב חשמלי, וגם בארנק דיגיטלי, תדלוק ותשלום באפליקציה ומועדון לקוחות עם נקודות, מימושים ושיתופי פעולה רבים. היום אני בונה מוצרים מקצה לקצה עם Claude Code.

**פתוח לתפקידי** ניהול מוצר בטעינה לרכב חשמלי, IoT ומוביליטי, ולתפקידי הובלת QA ואיכות הנדסית במוצרי חומרה-תוכנה.

**הפרויקטים שאני בונה:**

- **ביפ:** עוזר אישי קולי בעברית על מכשיר כיס, עם פרופיל לילד ופרופיל להורה וכלים אמיתיים (יומן, בית חכם, מזג אוויר, תזכורות).
- **3D Modeling:** אפליקציה למחשב ולטלפון לתכנון חלקים בלי ידע ב-CAD: מתארים במילים או מצלמים, העוזר בונה מודל תלת-ממד שאפשר לערוך, והאפליקציה מכינה אותו להדפסה, שולחת למדפסת בבית ומודיעה בטלפון כשההדפסה מסתיימת.
- **סטיק בדיקה לפני קנייה:** דיאגנוסטיקה לטרקטורונים ואופנועים חשמליים, כולל דוח מצב מפורט לקונה.
- **סטיק לרוכב:** מצב אורח שמגביל מהירות בלחיצה, התראות קוליות, וטווח נותר לפי הנסיעה ומצב הסוללה.
- **TrailPulse:** אפליקציית ניווט שטח לרכיבה בקבוצה: מפה חיה, SOS בתוך הקבוצה, ניווט קולי ומפה תלת-ממדית.
- **ImportShield:** אפליקציה ליבוא אישי. לפני הקנייה: מותר לייבא, ומה העלות הכוללת עד הבית. אחרי הקנייה: מעקב, איחורים ויומן ראיות.

הקוד פרטי. כאן מוצג מה כל פרויקט עושה ואיך הוא בנוי ברמה הכללית.

</div>
