# 박민호 · Park Minho

**GIS & Web Developer**

> 공간정보와 웹 개발을 결합해 실무 서비스를 구현합니다.
> _Building location-based services by combining spatial data with the web._

[![GitHub](https://img.shields.io/badge/GitHub-@minmin721-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/minmin721)

---

## About

- 공간정보(GIS)를 기반으로 지도와 위치 데이터를 다루는 웹 서비스를 만듭니다.
- Vue 3 프론트엔드와 Spring Boot 백엔드를 함께 개발하고, PostgreSQL/PostGIS로 공간 데이터를 설계·조회합니다.
- 웨어러블(Wear OS)과 실시간 통신(WebSocket)을 엮은 현장형 서비스를 구현한 경험이 있습니다.

## Tech Stack

| 구분 | 스택 |
| --- | --- |
| **Backend** | `Java` · `Spring Boot` · `MyBatis` · REST API |
| **Frontend** | `Vue 3` · `JavaScript` · `HTML/CSS` · Pinia · Vite |
| **Spatial & DB** | `PostgreSQL` · `PostGIS` · `GeoServer (WMS/WFS)` · Naver Maps API |
| **Mobile · Etc.** | `Kotlin (Wear OS)` · `Git` |
| **Studying** | `OpenLayers`, `Docker`|

## Featured Projects

### 🌊 ISeaU — 해수욕장 안전 통합 관제 서비스

`2025.10 – 2025.12` · 6인 팀 프로젝트 · **104 commits**
👉 [junha13/SIA-ISeaU-Project](https://github.com/junha13/SIA-ISeaU-Project)

해수욕장의 CCTV, SOS 신고, 해파리 제보, 응급처치 정보를 한 화면에서 관리하는 관제 서비스입니다.
관제 요원용 웹과 이용자용 앱, 그리고 웨어러블 기기를 하나의 흐름으로 연결했습니다.

- **Stack** — Vue 3 · Spring Boot(MyBatis) · PostgreSQL / PostGIS · GeoServer · Wear OS(Kotlin) · Firebase FCM
- **담당**
  - 웹 관제 화면 구현 — CCTV 모니터링(`CCTVMonitoring`), 통합 관제(`ControlTower`)
  - 긴급 SOS·신고 API와 신고 로그 처리(중복 제거, 반경 확장)
  - 응급처치·해파리 제보 기능(지도 위치 지정, 사진 저장)
  - PostGIS 공간 스키마 설계 — `geography(Point, 4326)` 기반 위치 컬럼 DDL 작성
  - Wear OS 워치 → 백엔드 심박·위치 데이터 전송 및 DB 저장

## Certifications

- **측량및지형공간정보기사** — Engineer Surveying and Geospatial Information
- **ADsP** — 데이터분석 준전문가 (Advanced Data Analytics Semi-Professional)
- **한국사능력검정시험 1급** — Korean History Proficiency Test, Level 1

---

<sub>이 저장소는 GitHub 프로필 README입니다. · This repository powers my GitHub profile README.</sub>
