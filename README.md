<div align="center">

# QuickBill

**Offline-first invoicing and mini-CRM for entrepreneurs, freelancers and WhatsApp/Instagram sellers.**
From informal to professional invoicing, with or without internet.

[![App Store](https://img.shields.io/badge/App_Store-Download-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/vn/app/quickbill-offline-invoices/id6761717499)

**Status:** 🟢 Live on the App Store · Free
**Origin:** my final project for Harvard CS50x

</div>

## Screenshots

<img src="assets/quickbill-9.jpg" width="180"> <img src="assets/quickbill-6.jpg" width="180"> <img src="assets/quickbill-7.jpg" width="180"> <img src="assets/quickbill-8.jpg" width="180"> <img src="assets/quickbill-10.jpg" width="180">

## The problem

Small businesses need fast invoices, but cloud-first tools are slow, expensive or unusable without a connection.

## Features

- Invoices, quotes and client management in one app
- Works fully offline: create and edit without a connection
- Automatic sync when the connection returns
- PDF export shared by email or WhatsApp
- AI receipt scanning from photos
- Revenue and expense dashboards, unpaid invoice tracking
- Multi-language, multi-currency, native dark mode

## Architecture

```mermaid
flowchart LR
    A[Mobile app] --> B[(Local SQLite)]
    A --> D[Receipt scanning]
    B <-->|sync when online| C[(Supabase / PostgreSQL + RLS)]
    A --> P[PDF → email / WhatsApp]
```

- **Local-first:** every read and write hits SQLite, so the app never blocks on the network.
- **Sync engine:** local changes are pushed to Supabase and remote changes pulled when online.
- **Security:** Row Level Security on every table; each user only sees their own data.
- **AI is additive:** basic billing works without it.
- **WhatsApp sharing** follows how small businesses actually exchange documents.

## Tech stack

React Native · Expo · TypeScript · expo-sqlite · Supabase (PostgreSQL, Row Level Security)

## My role

Product design, architecture, full development and App Store release.

## Next steps

- Recurring invoices
- Business profile templates
- Android release

---

> Source code is private. Contact me for a technical walkthrough: **nourdevtd@gmail.com** · [Portfolio](https://nourdevtd.chariinfo.com/)
