<h1 align="center">🏢 Building Management Web</h1>

<p align="center">
  Admin dashboard for a smart IoT building — manage rooms and tenants, monitor electricity &amp; water meters in real time, track payments, calibrate sensors and send notifications to residents.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white" alt="Node.js 18+">
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5">
  <img src="https://img.shields.io/badge/EJS-templates-B4CA65" alt="EJS">
  <img src="https://img.shields.io/badge/Firebase-RTDB%20%7C%20FCM-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/LoRaWAN-ChirpStack-0091EA" alt="LoRaWAN">
  <img src="https://img.shields.io/badge/License-ISC-blue" alt="ISC">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/69c038b0-435f-44f4-8d11-70cb26ca6cf2" width="90%" alt="Room management dashboard">
</p>

---

## Table of contents

- [About](#about)
- [Features](#features)
- [System overview](#system-overview)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Firebase data structure](#firebase-data-structure)
- [Project structure](#project-structure)
- [Screenshots](#screenshots)
- [Production checklist](#production-checklist)
- [License](#license)

## About

Part of a smart building management system developed at **HCMC University of Technology and Education (HCMUTE)**, 2025.

| Part | Repository |
|---|---|
| 🖥️ Manager dashboard | **this repo** |
| 📱 Resident Android app | [Building-Management-App](https://github.com/Shuzukochan/Building-Management-App) |

Each room has battery-powered **LoRaWAN** nodes measuring electricity and water. Readings reach Firebase Realtime Database through a LoRaWAN gateway and network server; this web app lets building managers see the data live, bill residents and configure the devices.

## Features

### 🏠 Room management
- Add / edit / delete rooms; status **Vacant · Occupied · Maintenance**
- Manage tenants and the phone numbers that can log in to the resident app
- Attach **electricity**, **water** or **custom** nodes to each room
- Search and filter rooms by status and floor

### 📡 Real-time monitoring
- Live meter readings, battery level and **online / warning / offline** status for every node
- Gateway status via the LoRaWAN network server API
- **Alerts:** over-current (> 25 A) and water leak, with acknowledgement and cooldown
- Monthly totals for the whole building

### 📊 Statistics
- Electricity and water charts per room or for all rooms
- **Day** or **Month** view with a custom date range (Chart.js)

### 💰 Payments
- Monthly bill per room from usage × price
- Paid / unpaid / overdue overview and total revenue
- Mark a bill as paid manually, see unpaid previous months

### 🔔 Notifications & feedback
- Send push notifications (FCM) to a **room**, a **floor** or the **whole building**
- Notification history stored for each room (shown in the app)
- Real-time **feedback inbox** from residents (supports anonymous feedback)

### ⚙️ Settings & calibration
- Electricity and water **prices** with effective date
- Sensor **calibration** — initial calibration and error correction (offset & coefficient) for each node
- Change the **reporting period** of a node remotely (LoRaWAN downlink)
- Device **timeout** used to decide when a node is offline

### 👥 Multi-building & admin accounts
- Several buildings in one system; switch building from the sidebar
- Roles: **super admin** (all buildings, manage admins &amp; buildings) and **admin** (assigned buildings)
- Passwords hashed with bcrypt, session-based login

## System overview

```mermaid
flowchart LR
    subgraph Room
      E[⚡ Electric node]
      W[💧 Water node]
    end
    E & W -- LoRaWAN --> GW[Gateway]
    GW --> NS[LoRaWAN network server<br/>ChirpStack API]
    NS --> DB[(Firebase<br/>Realtime Database)]
    DB <--> WEB[🖥️ This web app]
    WEB -- downlink: period / calibration --> NS
    WEB -- notifications --> FCM[Firebase Cloud Messaging]
    DB <--> APP[📱 Resident app]
    FCM --> APP
```

## Tech stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express 5, express-session |
| Views | EJS templates, Bootstrap 5, Ant Design, Font Awesome |
| Charts | Chart.js + chartjs-plugin-datalabels |
| Database | Firebase Realtime Database (Admin SDK on the server, client SDK for live updates) |
| Notifications | Firebase Cloud Messaging (topics) |
| Auth | Admin accounts in RTDB, bcrypt password hashing |
| IoT | LoRaWAN network server REST API (ChirpStack) via axios |
| Dates | Day.js |

## Getting started

### Requirements

- **Node.js 18+** (required by Express 5 and firebase-admin 13)
- A Firebase project with **Realtime Database** and **Cloud Messaging**
- *(Optional)* a ChirpStack-compatible LoRaWAN network server for device status and downlinks

### 1. Clone & install

```bash
git clone https://github.com/Shuzukochan/Building-Management-Web.git
cd Building-Management-Web
npm install
```

### 2. Configure `.env`

Copy `.env.example` to `.env` and fill it in:

| Variable | Where to get it |
|---|---|
| `DATABASE_URL` | Firebase Console → Realtime Database URL |
| `FIREBASE_API_KEY`, `FIREBASE_APP_ID`, `FIREBASE_MESSAGING_SENDER_ID`, `FIREBASE_AUTH_DOMAIN` | Project settings → Your apps → Web app config |
| `FIREBASE_TYPE` … `FIREBASE_CLIENT_X509_CERT_URL` | Project settings → **Service accounts** → *Generate new private key* (copy each field of the JSON) |
| `NODE_QUEUE_API_TOKEN` | API token of your LoRaWAN network server |
| `SESSION_SECRET` | Any long random string *(not in `.env.example` — add it yourself)* |

> [!NOTE]
> The LoRaWAN API base URL and application ID are set in `routes/api.js` and `controllers/settingsController.js`, and the Firebase `projectId` for the browser in `routes/api.js` (`/api/firebase-config`). Change them to match your own servers.

### 3. Run

```bash
npm start
```

Open **http://localhost:3000**.

> `npm run dev` uses `NODE_ENV=development node app.js`, which only works in bash / macOS / Linux shells. On Windows use `npm start`.

### 4. Create the first admin

On a fresh database, create the default super admin once:

```bash
curl -X POST http://localhost:3000/api/create-sample-admin
```

Log in with **`admin` / `admin123`**, then change the password immediately (sidebar → 🔑).

### Deploy with PM2

```bash
npm install -g pm2
pm2 start app.js --name building-management
pm2 save
pm2 startup
```

## Firebase data structure

```
admins/
  {username}/         password (bcrypt), role ("super_admin" | "admin"), building_ids[]

phone_to_room/
  {phone}/            buildingId, roomId, name

buildings/
  {buildingId}/
    name
    price_electric, price_electric_updated_at
    price_water,    price_water_updated_at
    service_feedbacks/
    rooms/
      {roomId}/
        tenants/{id}/        name, phone
        nodes/{nodeId}/
          type               # electricity | water | custom
          lastData/          electric | water | value, batt, current, leak
          calibration/       offset, calibrationFactor, firstSensorValue, firstActualValue, calibratedAt
        history/{yyyy-MM-dd}/  electric, water
        payments/{yyyy-MM}/    amount, status, timestamp
        notifications/{id}/    message, timestamp, sentBy, isRead
```

FCM topics: `{buildingId}` (whole building), `room_{roomId}` (one room), `{buildingId}_floor_{n}` (one floor).

## Project structure

```
app.js                  # Express app, page routes, session
config/database.js      # Firebase Admin initialisation
routes/                 # auth, api, rooms
controllers/            # dashboard, rooms, nodes, gateway, payments,
                        # statistics, notifications, settings, auth
services/               # admin accounts, phone mapping, statistics
middleware/auth.js      # requireAuth (session check)
views/
├── login.ejs, dashboard.ejs, statistic.ejs, payments.ejs,
│   settings.ejs, admin.ejs, about.ejs, privacy.ejs
└── partials/           # components, modals, scripts, styles per page
```

## Screenshots

| Login | Statistics |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/48d9fb6b-a3aa-49ff-b783-c6f29080e100" width="420" alt="Login"> | <img src="https://github.com/user-attachments/assets/23a8bd06-83df-492c-992a-18af21a081f8" width="420" alt="Statistics"> |
| **Payments** | **Calibration & settings** |
| <img src="https://github.com/user-attachments/assets/8fc628e4-f8ff-4700-9174-921850ed2ad5" width="420" alt="Payments"> | <img src="https://github.com/user-attachments/assets/7d83d879-3431-467e-84c3-ef5e3ca94101" width="420" alt="Calibration"> |
| **Admin & building management** | |
| <img src="https://github.com/user-attachments/assets/7c5933dd-b4f7-4e00-8c1f-b7a431efdd23" width="420" alt="Admin management"> | |

## Production checklist

Recommended hardening before deploying publicly:

- Change the default **`admin123`** password, and remove or protect `POST /api/create-sample-admin` and `POST /api/migrate-database` — both work without login.
- Set a strong **`SESSION_SECRET`** (a placeholder is used if it is missing) and serve the site over **HTTPS**.
- Never commit `.env` — it contains the Firebase service-account private key.
- Restrict **Firebase Realtime Database rules**; the dashboard reads data from the browser with the client SDK.

## Contact

- Email: shuzukochan@gmail.com
- Issues: [GitHub Issues](https://github.com/Shuzukochan/Building-Management-Web/issues)

## License

Released under the [ISC License](LICENSE) · © 2024 Shuzukochan
