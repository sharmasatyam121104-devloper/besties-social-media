# Besties - Full Stack Social Media Platform

A modern social media platform built with **React, TypeScript, Node.js, Express, MongoDB, Socket.IO, WebRTC, and AWS**.

Besties enables users to connect with friends, share posts, chat in real time, and communicate through voice and video calls. The application demonstrates real-world full-stack development concepts including authentication, cloud storage, real-time communication, WebRTC, and CI/CD deployment pipelines.

---

## Live Deployment

### Frontend

### Backend API

### Repository

https://github.com/sharmasatyam121104-devloper/besties-social-media

---

## Features

### Authentication

* User Registration
* User Login
* JWT Authentication
* Protected Routes
* Persistent Sessions

### Social Features

* Create Posts
* Image Upload Support
* Personal Profile Management
* View User Posts
* Like Posts

### Friend System

* Send Friend Requests
* Accept Friend Requests
* View Friends List
* Friend Suggestions

### Real-Time Messaging

* One-to-One Chat
* Instant Message Delivery
* Online/Offline Status
* Socket.IO Integration

### Voice & Video Calling

* Voice Calling
* Video Calling
* WebRTC Peer-to-Peer Communication
* Socket.IO Signaling Server

### Cloud Storage

* AWS S3 Integration
* Secure Uploads using Pre-Signed URLs

### Deployment & DevOps

* Frontend Hosted on AWS Amplify
* Backend Hosted on AWS EC2
* GitHub Actions CI/CD Pipeline
* Automatic Deployment Workflow

---

## Tech Stack

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS
* Socket.IO Client
* WebRTC

### Backend

* Node.js
* Express.js
* TypeScript
* Socket.IO

### Database

* MongoDB Atlas

### Cloud & DevOps

* AWS S3
* AWS Amplify
* AWS EC2
* GitHub Actions

---

## Project Structure

```text
besties-social-media
│
├── besties-backend
│   │
│   ├── src
│   │   ├── controller
│   │   │   ├── auth.controller.ts
│   │   │   ├── chat.controller.ts
│   │   │   ├── friend.controller.ts
│   │   │   ├── post.controller.ts
│   │   │   ├── storage.controller.ts
│   │   │   └── twilio.controller.ts
│   │   │
│   │   ├── middleware
│   │   │   ├── auth.middleware.ts
│   │   │   └── refresh.middleware.ts
│   │   │
│   │   ├── model
│   │   ├── routes
│   │   ├── socket
│   │   │   ├── chat.socket.ts
│   │   │   ├── status.socket.ts
│   │   │   └── video.socket.ts
│   │   │
│   │   ├── swagger
│   │   ├── util
│   │   └── index.ts
│   │
│   ├── package.json
│   └── tsconfig.json
│
└── besties
    │
    ├── public
    │   ├── audio
    │   └── photos
    │
    ├── src
    │   ├── components
    │   │   ├── app
    │   │   └── shared
    │   │
    │   ├── guards
    │   ├── lib
    │   ├── Context.tsx
    │   ├── App.tsx
    │   └── main.tsx
    │
    ├── package.json
    └── vite.config.ts
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/sharmasatyam121104-devloper/besties-social-media.git
cd besties-social-media
```

### Install Backend Dependencies

```bash
cd besties-backend
npm install
```

### Install Frontend Dependencies

```bash
cd ../besties
npm install
```

---

## Environment Variables

### Backend (.env)

```env
NODE_ENV=

DB=

PORT=

CLIENT=

AUTH_SECRET=

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS=

S3_BUCKET=
REGION=
S3_URL=

SERVER=

TWILIO_SID=
TWILIO_AUTH_TOKEN=
```

### Frontend (.env)

```env
VITE_SERVER=
VITE_S3_URL=
```

---

## Running Locally

### Start Backend

```bash
cd besties-backend
npm run dev
```

### Start Frontend

```bash
cd besties
npm run dev
```

---

## Architecture Overview

User
↓
React + TypeScript Frontend
↓
Express + TypeScript Backend
↓
MongoDB Atlas

Real-Time Layer:
Socket.IO

Media Storage:
AWS S3 (Pre-Signed URLs)

Voice & Video:
WebRTC + Socket.IO Signaling

Deployment:
AWS Amplify + AWS EC2 + GitHub Actions

---

## CI/CD Pipeline

### Frontend

GitHub → GitHub Actions → AWS Amplify

Every push to the main branch automatically triggers deployment of the frontend application.

### Backend

GitHub → GitHub Actions → AWS EC2

The backend is automatically deployed to the EC2 instance through the configured CI/CD workflow.

---

## Future Enhancements

* Group Chat
* Group Voice Calls
* Group Video Calls
* Push Notifications
* Message Read Receipts
* Story Feature
* Post Comments
* User Search Improvements

---

## Author

### Satyam Sharma

LinkedIn:
https://www.linkedin.com/in/satyam-sharma-dev04/

GitHub:
https://github.com/sharmasatyam121104-devloper

---

## Support

If you like this project, consider giving it a ⭐ on GitHub.
Contributions, suggestions, and feedback are always welcome.
