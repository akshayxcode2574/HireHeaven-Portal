# 🚀 HireHeaven: Microservices Job Portal

A full-stack job portal built with a **microservices architecture**. Recruiters post jobs and manage applicants, jobseekers apply and track their applications, and status updates reach jobseekers by email asynchronously through **Kafka**. It also has AI-powered tools (career guide and resume analyser) and a premium subscription with Razorpay.

## ✨ Features

### 👤 Authentication
- Jobseeker and recruiter registration and login
- JWT-based authentication, shared across all services
- Forgot password / reset password via email

### 🏢 Recruiter
- Add company details with logo upload
- Post, manage and delete jobs
- View all applicants for a job
- Update application status (e.g. shortlisted, rejected)

### 🙋 Jobseeker
- Profile with skills and resume upload
- Browse and apply to jobs
- Track the status of every application

### 📧 Email Notifications
- Application status updates and password reset emails
- Event-driven: services publish events to **Kafka**, and a mail consumer sends them over SMTP
- The main request never waits for the email to be sent

### 🤖 AI Tools (Google Gemini)
- **AI Career Guide**: personalised career suggestions based on your skills
- **AI Resume Analyser**: upload a resume and get feedback and improvements

### 💳 Premium Subscription
- Payments and subscriptions with **Razorpay** (test mode)

### ☁️ Media Handling
- Resume and company logo uploads stored on **Cloudinary**

## 🏗️ Architecture

The frontend talks to the backend services over HTTP. Every service uses the same PostgreSQL (Neon) database and the same `JWT_SEC` for authentication.

Email flow (asynchronous):

1. `auth` or `job` service publishes an event to **Kafka** (for example, password reset or application status update)
2. The mail consumer inside `utils` picks up the event from Kafka
3. `utils` sends the email using SMTP

Other integrations:

- `auth` uses **Redis**
- `utils` uses **Cloudinary** for file uploads and **Google Gemini** for AI features
- `payment` uses **Razorpay** for orders and subscriptions

| Service | Port | Responsibility |
|---|---|---|
| `frontend` | 3000 | Next.js UI |
| `auth` | 5000 | Register, login, JWT, password reset |
| `utils` | 5001 | Cloudinary uploads, Gemini AI, Kafka mail consumer |
| `user` | 5002 | Profiles, skills, applications |
| `job` | 5003 | Companies, jobs, applicants |
| `payment` | 5004 | Razorpay orders and subscriptions |

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| Frontend | Next.js, TypeScript |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL (Neon) |
| Messaging / Cache | Apache Kafka, Redis |
| DevOps | Docker |
| Third-party | Cloudinary, Google Gemini API, Razorpay, SMTP (Gmail) |

## 📁 Project Structure

```
HireHeaven-Portal/
├── frontend/          # Next.js app
├── services/
│   ├── auth/
│   ├── utils/
│   ├── user/
│   ├── job/
│   └── payment/
├── package.json       # root script to run everything together
└── .gitignore
```

## ⚙️ Run Locally

**Prerequisites:** Node.js, Docker Desktop, a Neon (Postgres) database, and accounts for Cloudinary, Google AI Studio, Razorpay (test mode) and a Gmail app password.

**1. Start Kafka and Redis in Docker**

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:4.1.0
docker run -d --name redis -p 6379:6379 redis
```

**2. Clone and install dependencies**

```bash
git clone https://github.com/akshayxcode2574/HireHeaven-Portal.git
cd HireHeaven-Portal
npm install

cd services/auth && npm install      # repeat for utils, user, job, payment
cd ../../frontend && npm install
```

**3. Create a `.env` file inside each service** (never commit these)

| Service | Variables |
|---|---|
| `auth` | `PORT`, `DB_URL`, `UPLOAD_SERVICE`, `JWT_SEC`, `Kafka_Broker`, `Frontend_Url`, `Redis_url` |
| `utils` | `CLOUD_NAME`, `API_KEY`, `API_SECRET`, `API_KEY_GEMINI`, `SMTP_USER`, `SMTP_PASS` |
| `user`, `job` | `PORT`, `DB_URL`, `UPLOAD_SERVICE`, `JWT_SEC` |
| `payment` | `PORT`, `Razorpay_Key`, `Razorpay_Secret`, `DB_URL`, `JWT_SEC` |

> `JWT_SEC` must be the same in every service, and `DB_URL` must point to the same database.

**4. Start everything with one command** (from the root folder)

```bash
npm run dev
```

This starts all 5 services and the frontend together using `concurrently`. Open **http://localhost:3000**.

## 🧪 End-to-End Flow Tested

Register → post job → apply → status email → resume analyser → payment → password reset

## 🔒 Security

- `.env` files and secrets are git-ignored. Rotate any key that has ever been exposed.
- Razorpay is used in **test mode** only.

## 👨‍💻 Author

**Akshay** ([@akshayxcode2574](https://github.com/akshayxcode2574))
