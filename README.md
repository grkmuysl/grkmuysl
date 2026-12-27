<div align="center">

# Merhaba, ben Görkem 👋

**Backend odaklı Yazılım Geliştirici** · Java / Spring Boot · Kafka · Dağıtık sistemler

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/gorkemuysal)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=flat&logo=gmail&logoColor=white)](mailto:gorkmuysal@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white)](https://gorkemuysal.com)

🇹🇷 [Türkçe](#-türkçe) &nbsp;|&nbsp; 🇬🇧 [English](#-english)

</div>

---

## 🇹🇷 Türkçe

Gebze Teknik Üniversitesi Bilgisayar Mühendisliği öğrencisiyim. Java ve Spring Boot ile backend geliştiriyorum; React ve React Native ile web ve mobil tarafta da ürün çıkarmış biri olarak sistemi uçtan uca düşünmeye çalışıyorum.

Yapay zekâ geliştikçe kod yazmanın ortadan kalkmadığını, daha çok şekil değiştirdiğini düşünüyorum. Bence işin "mühendislik" tarafı, yani neyin neyi etkilediğini anlamak, giderek daha önemli hale geliyor. Bu yüzden son dönemde **dağıtık sistemlere** odaklanıyorum: bir servis çökünce, bir mesaj iki kez gelince ya da bir istek zaman aşımına uğrayınca sistemin ne yaptığını anlamak ve bunu testlerle kanıtlamak.

### 🧨 Öne Çıkan Proje: Breaking Distributed Systems

Dağıtık sistemlerin klasik problemlerini 11 küçük projede ele aldığım bir seri. Her projede aynı yolu izliyorum: sistemi önce bilerek bozuyorum, hasarı bir sayıyla ölçüyorum, düzeltiyorum ve düzeldiğini testle kanıtlıyorum.

- **Konular:** lost update ve kilitler, deadlock, Kafka'da sıralama ve offset commit, transactional outbox, inbox ve idempotency, choreography ve orchestration saga, timeout / retry / circuit breaker, uçtan uca tracing
- **Bitirme projesi:** beş servisli bir yemek siparişi sistemi. Her servisin kendi veritabanı var, servisler Kafka üzerinden konuşuyor. Testlerde servisler ve Kafka rastgele anlarda `docker kill` ile öldürülüyor; ardından bağımsız bir denetçi bütün veritabanlarını kontrol ediyor: kimseden iki kez para çekilmiyor, hiçbir sipariş yarıda kalmıyor.
- **Belgeler:** her önemli karar için bir ADR (9 adet), tasarım belgesi ve *"Why the outbox is not exactly-once"* başlıklı bir yazı
- **Teknolojiler:** Java 25, Spring Boot, Kafka, PostgreSQL, Testcontainers, OpenTelemetry, Prometheus, Grafana

> Bu seride yapay zekâyı (Claude) işi devretmek için değil, hızlanmak ve öğrenmek için kullandım. Her deneyin neden kırıldığını ve her düzeltmenin bedelini anlamadan sonraki adıma geçmedim; kararları ADR'lerde gerekçeleriyle yazdım.

[![GitHub](https://img.shields.io/badge/GitHub-breaking--distributed--systems-181717?style=flat&logo=github&logoColor=white)](https://github.com/grkmuysl/breaking-distributed-systems)

### 🏦 MiniBank

Mikroservis tabanlı bir para transferi platformu. Hesap, transfer ve dolandırıcılık kontrolü ayrı servislerde çalışıyor; transferler Kafka üzerinden yürüyen bir **Saga** ile yönetiliyor.

- **Güvenlik:** Keycloak (OAuth2 / OIDC), RS256 token doğrulama, audience kontrolü, rol ve kayıt bazlı yetkilendirme
- **Mikroservisler:** API Gateway, database-per-service, Kafka ile Saga orkestrasyonu, outbox / inbox, DLT
- **Finansal doğruluk:** `BigDecimal`, bloke (provizyon) modeli, ledger, idempotency, deadlock'a karşı sıralı kilitleme
- **Altyapı:** Kendi yazdığım multi-stage Dockerfile'lar, Docker Compose, Redis ile dağıtık rate limiting

> Bu projenin kodlarının büyük kısmı yapay zekâ (Claude) desteğiyle yazıldı. Amaç; Keycloak, Kafka ve Saga gibi kapsamlı konuları adım adım tasarlayıp test ederek daha hızlı öğrenmekti. Detaylar projenin README dosyasında.

[![GitHub](https://img.shields.io/badge/GitHub-minibank-181717?style=flat&logo=github&logoColor=white)](https://github.com/grkmuysl/minibank)

### 🧩 Full-Stack Çalışmalarım

Backend, web ve mobil uygulamayı aynı ekosistemde birlikte tasarlayıp geliştirdiğim projeler.

- **Birthday Tracker:** doğum günü takibi, kategori yönetimi ve kullanıcı bazlı veri izolasyonu
- **Backend:** Spring Boot, Spring Security, JWT, JPA, Flyway, PostgreSQL, Kafka (outbox pattern)
- **Web:** React + TypeScript + Vite + TanStack Query + shadcn/ui
- **Mobil:** Expo + React Native + Expo Router
- **Temel akış:** kullanıcı kaydı/girişi, JWT access/refresh token, kişi CRUD, kategori yönetimi, yaklaşan doğum günleri listesi, ayrı bir servis üzerinden e-posta bildirimleri

[![GitHub](https://img.shields.io/badge/GitHub-birthdayTracker-181717?style=flat&logo=github&logoColor=white)](https://github.com/grkmuysl/birthdayTracker)

### 🛠️ Teknolojiler

`Java` `Spring Boot` `Spring Data JPA` `Spring Security` `Spring Cloud Gateway` `PostgreSQL` `SQL`
`Apache Kafka` `Keycloak` `Redis` `Docker` `Testcontainers` `OpenTelemetry` `Prometheus` `Grafana`
`React` `React Native` `JavaScript (ES6+)` `TypeScript` `Redux / Context API` `Chakra UI` `Bootstrap`
`Node.js` `Supabase` `Firebase`
`Git & GitHub` `Vercel` `Railway`

### 🚀 Öğrenme Yolculuğu

Katmanlı mimariden başlayıp güvenlik, migration, concurrency, event-driven mimari ve mikroservislere, oradan da dağıtık sistemlere ilerleyen bir yol:

| # | Proje | Odak Noktası | Öne Çıkan Teknolojiler | Repo |
|---|---|---|---|---|
| 1 | Student App | Katmanlı mimari temelleri, REST CRUD | Spring Web MVC | [↗](https://github.com/grkmuysl/spring-boot-student-crud-api) |
| 2 | Library Management | Gerçek veritabanı, DTO, validasyon, dinamik filtreleme | Spring Data JPA, PostgreSQL | [↗](https://github.com/grkmuysl/library-management) |
| 3 | Multi User Todo App | Authentication/authorization, kullanıcı bazlı izolasyon, pagination | Spring Security, JWT | [↗](https://github.com/grkmuysl/spring-boot-multi-user-todo) |
| 4 | Order Service Application | Domain'e göre paketleme, migration, concurrency kontrolü | Flyway, Testcontainers | [↗](https://github.com/grkmuysl/spring-boot-order-service-app) |
| 5 | Event Booking Application | Rol tabanlı yetki, refresh token, cache, rate limiting | MapStruct, Caffeine, Bucket4j | [↗](https://github.com/grkmuysl/spring-boot-event-booking-application) |
| 6 | Birthday Tracker | Full-stack ürün, outbox pattern, ayrı bildirim servisi | React, Expo, Kafka | [↗](https://github.com/grkmuysl/birthdayTracker) |
| 7 | MiniBank \* | Mikroservisler, OAuth2 / Keycloak, Saga, Docker | Keycloak, Kafka, Spring Cloud Gateway, Redis | [↗](https://github.com/grkmuysl/minibank) |
| 8 | Breaking Distributed Systems | 11 projede dağıtık sistem problemleri: bozup ölçmek, düzeltip kanıtlamak | Kafka, PostgreSQL, Testcontainers, OpenTelemetry | [↗](https://github.com/grkmuysl/breaking-distributed-systems) |

> Her proje bilinçli olarak bir önceki projenin eksiklerini ele alacak şekilde tasarlandı; amaç üretime hazır olma kaygısı değil, konuları derinlemesine ve izlenebilir şekilde öğrenmekti.
>
> \* MiniBank'ta kodun büyük kısmı yapay zekâ desteğiyle yazıldı; amaç kapsamlı yeni konuları daha hızlı öğrenmekti.

### 📱 Diğer Projeler

- **Akıllı Telefon Tabanlı Belediye Sorun Bildirim Sistemi** — TÜBİTAK 2209-A Projesi. Yerel yönetimlerde sorun bildirim süreçlerini dijitalleştiren, React Native + Node.js tabanlı Ar-Ge projesi.
- **Gym Log – Spor Günlüğü** — React Native ile geliştirilmiş, App Store & Google Play'de yayında olan spor takip uygulaması. [App Store](https://apps.apple.com/us/app/gymlogsporgunlugu/id6757125327) · [Google Play](https://play.google.com/store/apps/details?id=com.gorkemuysal.gymlogsporgunlugu)
- **Ne Anlatıyorsun** — React Native altyapılı, AI destekli görsel üretimi kullanan kelime/oyun projesi. [Google Play](https://play.google.com/store/apps/details?id=com.oriviolabs.neanlatiyorsunn)

---

## 🇬🇧 English

I'm a Computer Engineering student at Gebze Technical University. I build backends with Java and Spring Boot, and having shipped web and mobile products with React and React Native, I try to think about systems end to end.

As AI improves, I don't think writing code is going away; it is changing shape. I believe the "engineering" part, understanding what affects what, is becoming more important. That is why I'm currently focusing on **distributed systems**: understanding what a system does when a service crashes, a message arrives twice or a request times out, and proving it with tests.

### 🧨 Featured Project: Breaking Distributed Systems

A series of 11 small projects on the classic problems of distributed systems. Every project follows the same path: break the system on purpose, measure the damage with a number, fix it, and prove the fix with a test.

- **Topics:** lost updates and locking, deadlocks, Kafka ordering and offset commits, the transactional outbox, inbox and idempotency, choreography and orchestration sagas, timeouts / retries / circuit breakers, end-to-end tracing
- **Capstone:** a five-service food ordering system. Each service owns its database and the services talk over Kafka. In the tests, services and Kafka are killed at random moments with `docker kill`; an independent auditor then checks every database: no one is charged twice and no order is left half-finished.
- **Docs:** an ADR for every major decision (9 in total), a design document and an essay, *"Why the outbox is not exactly-once"*
- **Tech:** Java 25, Spring Boot, Kafka, PostgreSQL, Testcontainers, OpenTelemetry, Prometheus, Grafana

> In this series I used AI (Claude) not to hand the work off, but to move faster and to learn. I didn't move to the next step until I understood why an experiment broke and what a fix cost, and I wrote the decisions down with their reasons in ADRs.

[![GitHub](https://img.shields.io/badge/GitHub-breaking--distributed--systems-181717?style=flat&logo=github&logoColor=white)](https://github.com/grkmuysl/breaking-distributed-systems)

### 🏦 MiniBank

A microservice-based money transfer platform. Accounts, transfers, and fraud checks run as separate services; transfers are coordinated by a **Saga** running over Kafka.

- **Security:** Keycloak (OAuth2 / OIDC), RS256 token validation, audience checks, role- and record-based authorization
- **Microservices:** API Gateway, database-per-service, Saga orchestration over Kafka, outbox / inbox, DLT
- **Financial correctness:** `BigDecimal`, funds hold (authorization) model, ledger, idempotency, ordered locking to prevent deadlocks
- **Infrastructure:** Hand-written multi-stage Dockerfiles, Docker Compose, distributed rate limiting with Redis

> Most of the code in this project was written with the help of AI (Claude). The goal was to learn complex topics such as Keycloak, Kafka, and Sagas faster by designing and testing them step by step. See the project's README for details.

[![GitHub](https://img.shields.io/badge/GitHub-minibank-181717?style=flat&logo=github&logoColor=white)](https://github.com/grkmuysl/minibank)

### 🧩 Full-Stack Projects

Projects where I design and develop the backend, web frontend, and mobile app together as one system.

- **Birthday Tracker:** birthday tracking, category management, and user-scoped data isolation
- **Backend:** Spring Boot, Spring Security, JWT, JPA, Flyway, PostgreSQL, Kafka (outbox pattern)
- **Web:** React + TypeScript + Vite + TanStack Query + shadcn/ui
- **Mobile:** Expo + React Native + Expo Router
- **Core flow:** authentication, JWT access/refresh flow, person CRUD, category management, upcoming birthday listings, email notifications via a separate service

[![GitHub](https://img.shields.io/badge/GitHub-birthdayTracker-181717?style=flat&logo=github&logoColor=white)](https://github.com/grkmuysl/birthdayTracker)

### 🛠️ Tech Stack

`Java` `Spring Boot` `Spring Data JPA` `Spring Security` `Spring Cloud Gateway` `PostgreSQL` `SQL`
`Apache Kafka` `Keycloak` `Redis` `Docker` `Testcontainers` `OpenTelemetry` `Prometheus` `Grafana`
`React` `React Native` `JavaScript (ES6+)` `TypeScript` `Redux / Context API` `Chakra UI` `Bootstrap`
`Node.js` `Supabase` `Firebase`
`Git & GitHub` `Vercel` `Railway`

### 🚀 Learning Journey

A path that starts with basic layered architecture, moves through security, migrations, concurrency, event-driven architecture and microservices, and arrives at distributed systems:

| # | Project | Focus | Key Tech | Repo |
|---|---|---|---|---|
| 1 | Student App | Layered architecture basics, REST CRUD | Spring Web MVC | [↗](https://github.com/grkmuysl/spring-boot-student-crud-api) |
| 2 | Library Management | Real database, DTOs, validation, dynamic filtering | Spring Data JPA, PostgreSQL | [↗](https://github.com/grkmuysl/library-management) |
| 3 | Multi User Todo App | Authentication/authorization, per-user data isolation, pagination | Spring Security, JWT | [↗](https://github.com/grkmuysl/spring-boot-multi-user-todo) |
| 4 | Order Service Application | Domain-driven packaging, migrations, concurrency control | Flyway, Testcontainers | [↗](https://github.com/grkmuysl/spring-boot-order-service-app) |
| 5 | Event Booking Application | Role-based authorization, refresh tokens, caching, rate limiting | MapStruct, Caffeine, Bucket4j | [↗](https://github.com/grkmuysl/spring-boot-event-booking-application) |
| 6 | Birthday Tracker | Full-stack product, outbox pattern, separate notification service | React, Expo, Kafka | [↗](https://github.com/grkmuysl/birthdayTracker) |
| 7 | MiniBank \* | Microservices, OAuth2 / Keycloak, Saga, Docker | Keycloak, Kafka, Spring Cloud Gateway, Redis | [↗](https://github.com/grkmuysl/minibank) |
| 8 | Breaking Distributed Systems | Distributed systems problems across 11 projects: break and measure, fix and prove | Kafka, PostgreSQL, Testcontainers, OpenTelemetry | [↗](https://github.com/grkmuysl/breaking-distributed-systems) |

> Each project was deliberately designed to address the previous one’s gaps. The goal was not to aim for full production-readiness at once, but to learn each topic in a controlled, traceable way.
>
> \* Most of MiniBank's code was written with AI assistance; the goal was to learn complex new topics faster.

### 📱 Other Projects

- **Smartphone-Based Municipal Issue Reporting System** — TÜBİTAK 2209-A funded R&D project digitizing issue-reporting workflows for local governments, built with React Native + Node.js.
- **Gym Log** — Cross-platform fitness tracking app built with React Native, live on the App Store & Google Play. [App Store](https://apps.apple.com/us/app/gymlogsporgunlugu/id6757125327) · [Google Play](https://play.google.com/store/apps/details?id=com.gorkemuysal.gymlogsporgunlugu)
- **Ne Anlatıyorsun** — A creative word/party game built with React Native, using AI-generated visual assets, live on Google Play. [Google Play](https://play.google.com/store/apps/details?id=com.oriviolabs.neanlatiyorsunn)

---

<div align="center">

📫 **gorkmuysal@gmail.com** · 🌐 **gorkemuysal.com**

</div>
