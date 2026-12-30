# Andrys Santos

**Senior Software Engineer · Cross-Platform Mobile (Flutter, Kotlin) · Java · TypeScript · Node.js**

Havana, Cuba · [andrys.dev](https://andrys.dev) · [GitHub](https://github.com/andrySD) · [LinkedIn](https://www.linkedin.com/in/andry-santos-dominguez/) · [Email](mailto:andrysadonis@gmail.com) · [Download CV](https://andrys.dev/andrys-santos-cv.pdf)

---

Software engineer with **5+ years** building mobile, web, and backend products. I ship cross-platform apps in Flutter and Dart, native Android in Kotlin, and backend services in Java and Node.js over PostgreSQL and Firebase. I lead architecture and delivery for small teams and work directly with product, design, and stakeholders.

Industries served: fintech and international remittances, mobile top-ups, clinical-trial software, and consumer mobile.

## Impact at a glance

- **410× faster SQL** — removed an N+1 query pattern from a clinical-trial monitoring screen: **22,636 → 4 queries**, cutting SQL execution from 8,340–8,677 ms to 20.0–20.7 ms, in production at 4 national research institutes.
- **Team leadership** — led a 5-developer team on XAVIA-SIDEC and a 2-person team (1 developer, 1 designer) shipping AhCaribe on Android, iOS, and web.
- **On-device ML** — trained an SE-ResNet-50 sketch classifier on ~1.25 million samples across 25 classes (~95% validation accuracy) and deployed it through TensorFlow Lite inside Flutter.
- **Performance engineering** — 48% smaller marketing-site image assets, 75.4% lower avatar rendering overhead (4.1× faster), 58.3% fewer repository requests, and 80–97% fewer redundant currency-rate provider fetches.
- **Delivery quality** — automated tests, CI/CD pipelines, visual regression harness, technical reviews, and mentoring.

## Experience

### Software Engineer / Technical Lead — RodXander
`Feb 2023 – Sep 2026` · Remote

Led architecture and delivery of **Havaneo** (international remittance) and **AhCaribe** (mobile top-ups), shipped on Android, iOS, and Web. Integrated Stripe and Moneris payments, Google/Apple/OTP sign-in, and Firebase Cloud Messaging notifications across client apps and Node.js services. Resolved production incidents across navigation, asynchronous state, caching, browser behavior, and native platform integrations, backed by automated tests and CI/CD pipelines. Ran technical reviews, backlog prioritization, and releases in Jira with Kanban and Scrum planning.

### Full-Stack Developer and Technical Lead — University of Informatics Sciences (UCI)
`Jan 2022 – Present` · Havana, Cuba

Lead a 5-developer team building **XAVIA-SIDEC**, a clinical-trial management system (Java EE 5, JBoss Seam 2, JSF, EJB3, JPA/Hibernate, PostgreSQL) in production at 4 national research institutions: IFV, CENCEC, CIM, and CIGB. Removed an N+1 query pattern from the monitoring screen, reducing **22,636 queries to 4** (**410× faster** at the SQL layer, 99.98% of queries eliminated) while keeping the original query as a fallback. Model requirements and system behavior in UML with Visual Paradigm under the AUP methodology, run client interviews to clarify requirements, mentor developers, and supervise diploma projects.

### Independent Software Engineer
`Jan 2022 – Present` · Self-employed · Havana, Cuba

Build and operate independent mobile products, including **Paga Aquí**, a published Android app that helps people in Cuba find businesses accepting bank transfers. Ship offline-first Flutter apps with native Kotlin integrations, Supabase synchronization, Google sign-in, content moderation, and automated release pipelines. Train applied machine-learning models in Python with TensorFlow/Keras on reproducible pipelines and deploy them to Flutter through TensorFlow Lite for on-device inference.

## Professional projects

### AhCaribe — Flutter Engineer at RodXander
`Nov 2025 – Sep 2026` · [ahcaribe.com](https://ahcaribe.com) · [app.ahcaribe.com](https://app.ahcaribe.com)

Cross-platform mobile top-up product for Android, iOS, and web, with its own data layer, payment flows, identity verification, onboarding, automated tests, and a standalone marketing site.

- Led a 2-person team (1 developer, 1 designer): Jira planning with Kanban and Scrum, reviews, and delivery.
- Replaced a hidden-iframe preload with a dependency-free module that prefetches the Flutter bundle, CanvasKit, and Rive WASM (~8.02 MiB) only on real navigation intent — failed preloads never block navigation.
- Reduced marketing-site image asset size by **48%** with responsive AVIF/WebP and optimized SVGs; eliminated redundant Rive and SVG downloads through shared client-side caching (**4 vs 24** animation loads, **5 vs 30** SVG fetches).
- Implemented Google, Apple, and email/OTP sign-in, identity verification, onboarding, product discovery, and purchase flows.
- Built the adaptive UI visual regression harness: macOS-versus-Linux comparator near 1.5% tolerance and semantic finders.

### Havaneo — Cross-Platform Software Engineer at RodXander
`Feb 2023 – Nov 2025` · [havaneo.com](https://havaneo.com) · [app.havaneo.com](https://app.havaneo.com)

Remittance platform for sending money to Cuba, structured for mobile, mobile web, and desktop web over Node.js Cloud Functions.

- Structured the Flutter app with BLoC/Cubit, typed GoRouter, GetIt, Freezed models, Chopper clients, and a layered provider/repository architecture.
- Built push notifications across Android, iOS, and web — including a Cloud Function that builds localized titles and bodies from transaction status and a service worker that opens the transaction detail even when the tab is closed.
- Developed core remittance workflows and integrated Moneris card payments and Twilio-assisted SMS verification, plus Firebase services, transaction administration, security controls, and deployment automation.
- Built a currency-rate caching prototype that reduced redundant provider fetches by **80–97%**, and reproducible Dart benchmarks that identified a sequential lookup regression **~48× slower** than the parallel baseline.
- Implemented Firestore server-side filtering, cursor-based pagination, and aggregate counting to reduce client-side processing.

### FITTEXX — Flutter Engineer at NOX Creation
[fittexx.com](https://fittexx.com)

Fitness app covering training, routines, nutrition, progress tracking, community, and premium subscriptions.

- Reduced Base64 avatar rendering overhead by **75.4%** (4.1× faster) through cached image decoding and stable MemoryImage identity.
- Reduced repository requests by **58.3%** via tab-scoped caching and explicit invalidation; optimized widget rebuild isolation with ValueNotifier — **83.9%** fewer rebuilt elements on mute, **50.5%** on timer updates, **36.8%** on busy-state updates.
- Replaced manual string-and-map routes with typed GoRouter routes validated at compile time.
- Integrated LiveKit training sessions, Firebase Auth/Messaging/Crashlytics/Analytics, and Revolut payments.
- Built workout planning, guided sessions, progress tracking, nutrition, community features, and premium subscriptions; drew bespoke screens and progress visuals with CustomPainter and hand-driven animations.

### XAVIA-SIDEC — Full-Stack Developer and Technical Lead at UCI
`Jan 2022 – Present` · Private work

Clinical-trial management system on Java EE 5 (JBoss Seam 2, JSF, EJB3, JPA/Hibernate, PostgreSQL) covering study design, execution, monitoring, data extraction, and CRF management with business-rule validation. In production at IFV, CENCEC, CIM, and CIGB. Cut SQL execution time by **410×** by removing an N+1 query pattern (22,636 → 4 queries; 8,340–8,677 ms → 20.0–20.7 ms).

## Personal projects

### Paga Aquí — Creator and Software Engineer
`Aug 2026 – Present` · [GitHub](https://github.com/andrySD/paga-aqui) · [Apklis](https://apklis.cu/application/com.asddev.paga_aqui)

Published Android app that helps people across Cuba find businesses accepting bank transfers, working offline from a bundled Cuba basemap.

- Built the Flutter app with an offline Mapsforge Cuba basemap and a native Kotlin PlatformView — no dependence on live tile servers.
- Supabase-backed place discovery and contributions with Google authentication, incremental synchronization, encrypted local caching, favorites, reports, and Row Level Security.
- Layered content moderation (local rules, OpenAI Moderation, Gemini review), bilingual Spanish/English UI, Apklis licensing, and automated Flutter tests in CI.

### HarmonIA — Concept and Android Prototype
Kotlin · Jetpack Compose · Material 3 · Navigation 3 · Private work

AI-assisted screenshot analysis concept focused on mobile UX/UI review, prototyped as an Android app with a type-safe Navigation 3 destination flow.

### Doodle Forge — Solo Developer and ML Pipeline
[GitHub](https://github.com/andrySD/doodle-forge) · [Training pipeline](https://github.com/andrySD/doodle-forge-training)

Tower-defense prototype where a hand-drawn object is recognized on device and brought into the game by Flame.

- Trained an SE-ResNet-50 sketch classifier on ~1.25 million samples across 25 classes (**~95% validation accuracy**).
- Deployed the model through TensorFlow Lite for on-device inference in Flutter, alongside enemy detection and 2D layer management.

## Stack

| Area | Tools |
| --- | --- |
| Languages | Dart, Kotlin, Java, TypeScript, SQL |
| Mobile | Flutter, Android, iOS, Jetpack Compose, BLoC/Cubit, Clean Architecture, GoRouter, GetIt, Freezed, code generation, offline-first data, adaptive layouts, deep links |
| Web | React, TypeScript, responsive UI, localization |
| Backend & data | Node.js, REST APIs, Firebase (Auth, Firestore, Cloud Functions, Cloud Messaging, Remote Config, App Check, Crashlytics), Supabase, PostgreSQL, Row Level Security, Java EE (JSF/Facelets, EJB3, JPA/Hibernate, JBoss), Google Cloud |
| Integrations | Stripe, Moneris, Twilio, Google/Apple/Facebook sign-in, Mapsforge, LiveKit, WebSockets, CallKit, push notifications |
| Machine learning | TensorFlow/Keras, TensorFlow Lite, computer vision, on-device inference |
| Quality & delivery | Unit, widget, and golden testing, Mockito, static analysis, GitHub Actions, CI/CD, Git, FVM, technical reviews, Jira, Kanban, Scrum |
| Modeling & AI tooling | UML, Visual Paradigm, AUP, business process modeling, Claude Code, OpenCode, Cursor |

## Education

**Computer Science Engineer** — University of Informatics Sciences, Havana, Cuba · December 2021

**Languages and certifications:** Spanish (native) · English B2 Upper Intermediate (EF SET 56/100, May 2026)

## Contact

Have an idea? Let's build it.

- Portfolio: [andrys.dev](https://andrys.dev)
- GitHub: [github.com/andrySD](https://github.com/andrySD)
- LinkedIn: [linkedin.com/in/andry-santos-dominguez](https://www.linkedin.com/in/andry-santos-dominguez/)
- Email: [andrysadonis@gmail.com](mailto:andrysadonis@gmail.com)
- CV: [andrys-santos-cv.pdf](https://andrys.dev/andrys-santos-cv.pdf)
