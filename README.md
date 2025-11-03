# 💳 Subscription Management System API

A **production-ready backend API** built to manage **user subscriptions and reminders** — designed for scalability, maintainability, and seamless integration with any frontend.

---

## 🚀 Overview

This project is a **Subscription Management System API** that enables developers to integrate subscription tracking, user authentication, and automated reminder workflows into their applications.

The API ensures:

* Secure user authentication using **JWTs**
* Scalable and modular architecture
* Integration with **MongoDB** for data persistence
* Automated email notifications using **Nodemailer**
* Workflow automation and API protection using third-party services

---

## ⚙️ Features

* 🔐 **JWT Authentication** — Register, log in, and authorize users securely.
* 📆 **Subscription Management** — Create, update, and track user subscriptions.
* 📧 **Email Reminders** — Send automated subscription renewal reminders via **Nodemailer**.
* ⚙️ **Upstash Integration** — Manage background workflows and reminder scheduling.
* 🛡️ **Arcjet Protection** — Prevent abuse, block bots, and enforce API rate limits.
* 🧰 **HTTPie Support** — Test and debug API endpoints as an alternative to Postman.
* 🧱 **Modular Architecture** — Clean folder structure for routes, controllers, models, and middleware.
* 🛠️ **Production-Ready Setup** — Includes error handling, logging, and environment configurations.

---

## 🧩 Tech Stack

| Layer                          | Technology                             |
| ------------------------------ | -------------------------------------- |
| Backend Framework              | **Node.js**, **Express.js**            |
| Database                       | **MongoDB** (via Mongoose ORM)         |
| Authentication                 | **JWT (JSON Web Tokens)**              |
| Workflow Management            | **Upstash**                            |
| Bot Protection / Rate Limiting | **Arcjet**                             |
| Email Notifications            | **Nodemailer**                         |
| API Testing                    | **HTTPie**                             |
| Deployment                     | **Oracle VPS**, **AWS**, or **Vercel** |

---

## 🧠 Project Structure

```
📦 subscription-management-api
 ┣ 📂 src
 ┃ ┣ 📂 config        # Environment variables & DB setup
 ┃ ┣ 📂 models        # Mongoose schemas & models
 ┃ ┣ 📂 routes        # API route definitions
 ┃ ┣ 📂 controllers   # Core business logic
 ┃ ┣ 📂 middleware    # Authentication, validation, rate-limiting
 ┃ ┗ 📂 utils         # Helper functions (email, scheduler, etc.)
 ┣ 📜 .env.example
 ┣ 📜 package.json
 ┣ 📜 README.md
 ┗ 📜 server.js
```

---

## 🧪 Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/vinayakch09/SubsTracker.git
   cd subs-tracker
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set environment variables**
   Create a `.env` file using `.env.example` as a template and add your credentials (JWT secret, MongoDB URI, Upstash tokens, etc.).

4. **Run the server**

   ```bash
   npm run dev
   ```

   The server will start at `http://localhost:5000`.

---

## 📈 Future Improvements

* Add analytics for subscription metrics
* Implement role-based access control (RBAC)
* Introduce webhook support for third-party integrations
* Build an admin dashboard interface

---

## 🧑‍💻 Contributing

Contributions are always welcome!
Fork this repo and submit a pull request to improve functionality, documentation, or structure.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

> Built with ❤️ to deliver a scalable, secure, and automated subscription management experience.
