<div align="center">

# SAK3R Coaching Platform

**A full-stack platform connecting competitive gaming players with professional coaches.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-%E2%86%92-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://saker-coaching.vercel.app/)
[![Status](https://img.shields.io/badge/Status-Live%20%26%20Active-brightgreen?style=for-the-badge)]()
[![Deployments](https://img.shields.io/badge/Deployments-20%2B-blue?style=for-the-badge)]()

> ⚠️ **Showcase repository only.** Source code is private to protect business logic and security configurations. The live platform is publicly accessible.

</div>

---

## 📖 What Is SAK3R Coaching?

SAK3R Coaching is a production-grade web platform built for competitive gaming communities. It allows players to book sessions with verified coaches, track their rank progression, and receive real-time updates — all within a secure, multi-role environment managed by platform owners.

Think of it as a structured coaching marketplace with a custom rank economy built on top.

---

## ✨ Core Features

### For Players
- Browse available coaches and book sessions
- Track rank points and progression over time
- Receive real-time session updates and notifications
- Secure payment checkout

### For Coaches
- Manage session availability and schedule
- View assigned players and session history
- Role-specific dashboard with performance overview

### For Platform Owners / Admins
- Full admin control via owner dashboard
- Manage users, coaches, sessions, and platform settings
- Monitor activity and enforce role-based access

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React, Vite |
| **Backend** | Node.js, Express.js |
| **Authentication** | JWT (JSON Web Tokens) |
| **Database** | MongoDB |
| **Security** | Rate limiting middleware, Snyk automated scanning |
| **Payments** | Stripe payment integration |
| **CI/CD & Hosting** | GitHub Actions → Vercel |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────┐
│              React + Vite Frontend           │
│  Role-based UI: Customer / Coach / Owner     │
│  NotificationBell · Rank Point System        │
└─────────────────────┬───────────────────────┘
                      │ REST API
┌─────────────────────▼───────────────────────┐
│           Express.js Backend (Node)          │
│  JWT Auth · Rate Limiting · Payment API      │
│  Owner Controller · Snyk Security Scanning   │
└─────────────────────┬───────────────────────┘
                      │
┌─────────────────────▼───────────────────────┐
│                  MongoDB                     │
│     Users · Sessions · Ranks · Payments      │
└─────────────────────────────────────────────┘
```

**Key design decisions:**
- **Multi-role access control** — `customer`, `coach`, and `owner` roles with separate permission scopes throughout the stack
- **Real-time notifications** — custom `NotificationBell` component pushes live session updates without page refresh
- **Security-first** — JWT auth on all protected routes, rate limiting to prevent abuse, and automated Snyk scanning on every deployment
- **Continuous deployment** — 20+ production releases via GitHub CI/CD pipeline to Vercel with zero manual steps

---

## 🔗 Live Platform

**→ [https://saker-coaching.vercel.app/](https://saker-coaching.vercel.app/)**

The platform is live and fully functional. You can explore the interface directly.

---

## 👤 Developer

Built and maintained by **Abdullah A. Muhaisen** — Full-Stack Developer & Computer Engineering Student.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sak3r/)
[![GitHub](https://img.shields.io/badge/GitHub-SAK3Rttv-%23121011.svg?style=flat-square&logo=github&logoColor=white)](https://github.com/SAK3Rttv)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:engabdullahsak@gmail.com)

---

*For collaboration inquiries or platform access, reach out via LinkedIn or email.*
