# Alejandro Contreras Gómez

**Backend developer (Go) · Systems Engineer** from Baja California Sur, México.
I build APIs and the infrastructure behind them, and I like taking a project from an empty repo to production.

- B.S. in Computer Systems Engineering — ITS Ciudad Constitución (TecNM), graduating Feb 2027
- Led a 4-person team that rebuilt a stalled tourism platform from scratch and shipped it to production in 5 months
- Currently learning: CI/CD with GitHub Actions, cloud deployment, data pipelines
- **Open to junior backend / data roles: remote or in Baja California Sur**

## Tech stack

**Backend:** Go · REST · OpenAPI · JWT/JWKS · PostgreSQL · PostGIS · Redis
**Infra:** Docker · Docker Compose · Nginx · Linux
**Frontend & mobile:** TypeScript · React · React Native · Expo
**Data:** Python · pandas · numpy · SQLite · Jupyter
**Also:** C++ (Flex/Bison) · MicroPython · ESP32

## Featured projects

### Heritage-tourism platform (in production) — [live site](https://comondurismo.cdconstitucion.tecnm.mx)
Three independent Go services (identity, content, monitoring), each with its own PostgreSQL database, plus a web app, an admin panel and an offline-capable Android app built by a team of 4.
- Ed25519-signed JWTs verified via JWKS; cross-service events with the transactional outbox pattern
- Geospatial search with PostGIS · media on S3-compatible storage · Docker Compose behind Nginx
- **p95 of 36.6 ms on the catalog, 500 concurrent virtual users with zero errors**
- I led the team and wrote the entire backend (~66k lines of Go, 111 test files)
- Code: [go-identity-service](https://github.com/AlexCream/go-identity-service) · [go-content-service](https://github.com/AlexCream/go-content-service) · [go-monitoring-service](https://github.com/AlexCream/go-monitoring-service) · [tourism-platform-app](https://github.com/AlexCream/tourism-platform-app) (web and mobile client)

### [Darky](https://github.com/AlexCream/darky-social-backend) — blogging social network (team project)
Main contributor to the Go REST API (71 of 133 commits): feed by tags and followed users, posts and drafts, followers, reactions, bookmarks and moderation, with MySQL and MongoDB.

### [SKPP](https://github.com/AlexCream/skpp-lang) — a compiler for my own language
A full compiler in C++17: Flex/Bison parser → AST → semantic analysis → three-address code → MIPS assembly. Ships with its own desktop IDE.

### [Gesture-controlled car with on-device AI](https://github.com/AlexCream/gesture-car-esp32)
A neural network running **on an ESP32** classifies hand gestures from an MPU-6050 sensor and drives an RC car over Bluetooth LE.

### [Teachess](https://github.com/AlexCream/teachess) — a chess tutor for the desktop
Go + Wails + React app that plays against you with Stockfish, grades every move and explains your mistakes. Includes 5,500+ puzzles and interactive lessons.

### [darkyEconomic](https://github.com/AlexCream/darkyEconomic) — personal finance mobile app
100% local: React Native + Expo Router + TypeScript + SQLite, on-device accounts with hashed passwords, Android build with EAS.

## Certifications
Cisco CCNA: Introduction to Networks · CCNA: Switching, Routing & Wireless Essentials · Cisco Introduction to Data Science · IBM AI Fundamentals · IBM Cybersecurity Fundamentals — [Credly](https://www.credly.com/users/alejandro-contreras-gomez)

## Contact
[LinkedIn](https://www.linkedin.com/in/contreras-gomez-alejandro-2a02b32b7/) · [Credly](https://www.credly.com/users/alejandro-contreras-gomez)

Languages: Español (native) · English (advanced)
