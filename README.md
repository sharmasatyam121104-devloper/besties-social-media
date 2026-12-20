<div align="center">

# 🌐 Besties

### Full-Stack Real-Time Social Media, Messaging & WebRTC Calling Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_App-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://besties-ui-wheat.vercel.app/)
[![Repository](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sharmasatyam121104-devloper/besties-social-media)
[![License](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)](https://github.com/sharmasatyam121104-devloper/besties-social-media/pulls)

<p align="center">
  <a href="https://besties-ui-wheat.vercel.app/"><strong>🚀 Live Demo</strong></a> •
  <a href="#-key-features"><strong>Features</strong></a> •
  <a href="#-system-architecture"><strong>Architecture</strong></a> •
  <a href="#-tech-stack"><strong>Tech Stack</strong></a> •
  <a href="#-local-setup"><strong>Setup</strong></a> •
  <a href="#-cicd-pipeline"><strong>CI/CD</strong></a>
</p>

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-S3_|_EC2_|_Amplify-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

## 📖 Overview

**Besties** is a modern, full-stack social media platform built with **React, TypeScript, Node.js, Express, MongoDB, Socket.IO, WebRTC, and AWS**. It enables users to connect with friends, share media-rich posts, chat in real time with live presence tracking, and make peer-to-peer voice & video calls.

This project demonstrates production-oriented full-stack engineering including **JWT authentication**, **AWS S3 pre-signed URL uploads**, **event-driven Socket.IO communication**, **WebRTC signaling with Twilio STUN/TURN integration**, and **automated CI/CD workflows**.

---

## 🔗 Live Links

| Service | Link |
| :--- | :--- |
| **Live Frontend** | [besties-ui-wheat.vercel.app](https://besties-ui-wheat.vercel.app/) |
| **Source Code** | [github.com/sharmasatyam121104-devloper/besties-social-media](https://github.com/sharmasatyam121104-devloper/besties-social-media) |

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Authentication & Security</h3>
      <ul>
        <li>User Registration & Login</li>
        <li>JWT Authentication with Refresh Middleware</li>
        <li>Protected Frontend Routes & Guards</li>
        <li>Persistent User Sessions</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📰 Social & Post System</h3>
      <ul>
        <li>Create Posts with Image Upload Support</li>
        <li>Personal Profile Management</li>
        <li>View User Posts & Feed</li>
        <li>Like & Interact with Posts</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤝 Friend Network</h3>
      <ul>
        <li>Send & Accept Friend Requests</li>
        <li>View Connected Friends List</li>
        <li>Smart Friend Suggestions</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>💬 Real-Time Messaging</h3>
      <ul>
        <li>One-to-One Instant Chat</li>
        <li>Low-Latency Message Delivery</li>
        <li>Live Online / Offline Presence Status</li>
        <li>Dedicated Socket.IO Modules</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📞 Voice & Video Calling</h3>
      <ul>
        <li>Peer-to-Peer Voice & Video Calls</li>
        <li>WebRTC Media Streaming</li>
        <li>Socket.IO Signaling Server</li>
        <li>Twilio Integration Support</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>☁️ Cloud Storage & DevOps</h3>
      <ul>
        <li>AWS S3 Media Storage</li>
        <li>Secure Pre-Signed URL Uploads</li>
        <li>Swagger API Documentation</li>
        <li>Automated GitHub Actions CI/CD</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, Socket.IO Client, WebRTC |
| **Backend** | Node.js, Express.js, TypeScript, Socket.IO, Swagger |
| **Database** | MongoDB Atlas |
| **Cloud & Media** | AWS S3 (Pre-Signed URLs), Twilio |
| **Hosting & CI/CD** | Vercel, AWS Amplify, AWS EC2, GitHub Actions |

---

## 🏗 System Architecture

```mermaid
flowchart TB
    U[👤 User Browser] --> FE[React + TypeScript + Vite Frontend]
    FE -->|REST API / JWT| BE[Express + TypeScript Backend]
    FE <-->|Real-Time Chat & Presence| SIO[Socket.IO Server]
    FE <-->|Signaling| WS[WebRTC Signaling Socket]
    FE <-->|P2P Audio / Video| RTC[WebRTC Peer Connection]
    FE -->|Direct Upload via Pre-Signed URL| S3[(AWS S3 Bucket)]
    BE --> DB[(MongoDB Atlas)]
    BE --> TW[Twilio TURN/STUN]
    BE -->|Generate Pre-Signed URL| S3
```

---

## 📂 Project Structure

<details>
<summary><strong>Click to expand repository structure</strong></summary>

```text
besties-social-media/
│
├── besties-backend/
│   ├── src/
│   │   ├── controller/
│   │   │   ├── auth.controller.ts
│   │   │   ├── chat.controller.ts
│   │   │   ├── friend.controller.ts
│   │   │   ├── post.controller.ts
│   │   │   ├── storage.controller.ts
│   │   │   └── twilio.controller.ts
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts
│   │   │   └── refresh.middleware.ts
│   │   ├── model/
│   │   ├── routes/
│   │   ├── socket/
│   │   │   ├── chat.socket.ts
│   │   │   ├── status.socket.ts
│   │   │   └── video.socket.ts
│   │   ├── swagger/
│   │   ├── util/
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
└── besties/
    ├── public/
    │   ├── audio/
    │   └── photos/
    ├── src/
    │   ├── components/
    │   │   ├── app/
    │   │   └── shared/
    │   ├── guards/
    │   ├── lib/
    │   ├── Context.tsx
    │   ├── App.tsx
    │   └── main.tsx
    ├── package.json
    └── vite.config.ts
```

</details>

---

## 🚀 Local Setup

### 1. Clone the Repository

```bash
git clone [https://github.com/sharmasatyam121104-devloper/besties-social-media.git](https://github.com/sharmasatyam121104-devloper/besties-social-media.git)
cd besties-social-media
```

### 2. Install Dependencies

```bash
# Backend
cd besties-backend
npm install

# Frontend
cd ../besties
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in both `besties-backend/` and `besties/`.

#### Backend (`besties-backend/.env`)

| Variable | Description |
| :--- | :--- |
| `NODE_ENV` | Environment mode (`development` / `production`) |
| `PORT` | Server port |
| `DB` | MongoDB Atlas connection URI |
| `CLIENT` | Allowed frontend origin URL |
| `SERVER` | Backend server base URL |
| `AUTH_SECRET` | Secret key for signing JWT tokens |
| `AWS_ACCESS_KEY_ID` | AWS IAM access key ID |
| `AWS_SECRET_ACCESS` | AWS IAM secret access key |
| `S3_BUCKET` | AWS S3 bucket name |
| `REGION` | AWS region for S3 |
| `S3_URL` | Base URL for accessing S3 media |
| `TWILIO_SID` | Twilio Account SID |
| `TWILIO_AUTH_TOKEN` | Twilio Auth Token |

#### Frontend (`besties/.env`)

| Variable | Description |
| :--- | :--- |
| `VITE_SERVER` | Backend API base URL |
| `VITE_S3_URL` | AWS S3 media base URL |

### 4. Run Locally

```bash
# Start Backend (in one terminal)
cd besties-backend
npm run dev

# Start Frontend (in another terminal)
cd besties
npm run dev
```

---

## 🔄 CI/CD Pipeline

```text
Frontend:  GitHub (main branch) ──▶ GitHub Actions ──▶ AWS Amplify / Vercel
Backend:   GitHub (main branch) ──▶ GitHub Actions ──▶ AWS EC2
```

- **Frontend:** Every push to the `main` branch automatically triggers the frontend build & deployment workflow.
- **Backend:** Changes pushed to `main` are automatically deployed to the **AWS EC2** instance via GitHub Actions.

---

## 🗺 Roadmap & Future Enhancements

- [ ] Group Chat
- [ ] Group Voice Calls
- [ ] Group Video Calls
- [ ] Push Notifications
- [ ] Message Read Receipts
- [ ] Story Feature
- [ ] Post Comments
- [ ] Enhanced User Search

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "feat: add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 👨‍💻 Author

**Satyam Sharma**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/satyam-sharma-dev04/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sharmasatyam121104-devloper)

---

<div align="center">

### ⭐ If you found this project useful, please consider giving it a star!

</div>
