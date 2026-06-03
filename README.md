# 🚀 PET Logistics UI + E2E Automation Framework

---

## 📌 Overview

Full-cycle E2E test automation framework simulating a production-like logistics system.  
Built to demonstrate SDET-level engineering practices across UI, API, and CI/CD layers.

---

## 🎯 What This Project Covers

- End-to-end business workflows (booking, pet shipping, logistics)
- UI + API + data consistency validation
- CI/CD-integrated test execution
- Reproducible Docker-based runs

---

## 🧠 Architecture Flow

```mermaid
flowchart TD
    A[PET UI: React + Vite + Ant Design] --> B[Vite PET API Stub: /api/*]
    B --> C[In-memory PetStore: points, pet ships, bookings, daycare, movers]
    C --> D[Playwright E2E: TypeScript + Page Objects + fixtures]
    D --> E[Auth Projects: role smoke + storageState session setup]
    E --> F[Logistics Web Specs: booking, points, reports, pet shipping, movers, daycare]
    F --> G[Reports: JUnit + Allure + Playwright traces]
    G --> H[Docker Compose: PET UI + Playwright container]
    H --> I[GitHub Actions: GHCR image + matrix E2E per spec]

    J[Optional full stack compose] --> K[Postgres + API gate + PET UI + E2E]
    K --> D
```
---

## 🧪 Core Practices

- Page Object Model (POM)
- Persistent auth via `storageState`
- Stable `data-testid` selectors
- Isolated test data lifecycle
- Allure reporting + Playwright traces
  
---

## 🚀 Quick Start

```bash
npm install && npm install --prefix pet-app
cp .env.example .env && cp pet-app/.env.example pet-app/.env

npm run pet:dev   # start UI
npm run e2e       # run full E2E suite

```
---

## 🧩 Tech Stack

- **Automation:** Playwright Test + TypeScript, Page Object Model, project dependencies, `storageState`
- **UI:** React 18 + Vite 5 + Ant Design 5 + React Router
- **Maps & UX:** Leaflet / React Leaflet, Sonner notifications, Day.js
- **API Stub:** Vite plugin with REST-like `/api/*` endpoints and in-memory `PetStore`
- **Test Data:** Root-level `fixtures/`, reset/seed API endpoints, isolated scenario data
- **CI/CD:** GitHub Actions, GHCR PET UI image, matrix E2E execution per logistics spec
- **Containers:** Docker, Docker Compose, Playwright container, optional Postgres full-stack compose
- **Reporting:** JUnit, Allure Playwright, Playwright traces/screenshots on failure
---

## 💡 Engineering Highlights

- Designed automation framework from scratch  
- Implemented CI/CD-integrated test execution  
- Built reusable session-based authentication strategy  
- Validated UI + API + data consistency in E2E flows  
- Ensured reproducibility via Dockerized environment  

---

## 📚 Why This Project Matters

This project reflects a shift from execution to engineering mindset:

- from running tests  
- to designing reliable validation systems
  
  test execution → quality engineering → system validation

**Core focus:**
architecture • maintainability • reliability • CI/CD integration  
