# 🏨 HostelEase — Hostel Management System

A modern **Hostel Management System** designed to simplify and automate hostel administration. It provides a centralized platform for managing students, out-passes/home-passes, daily attendance, complaints, mess menus, notices, and automated email notifications.

## ✨ Features

### 👨‍🎓 Student Portal
* Student registration and login
* Apply for Day Out-Passes and Home-Passes
* View daily attendance records and history
* Submit and track hostel complaints
* View weekly mess menu and hostel notices

### 👨‍💼 Admin / Chief Warden Portal
* Approve or reject student registrations, or directly register students (with welcome email delivery)
* Approve or reject student out-passes and home-passes with warden notes
* Mark and manage daily student attendance
* Track and resolve hostel complaints
* Update weekly mess menu and publish/delete notices
* Configure SMTP settings for live email notifications (with built-in HTML email preview fallback)

### 🛡️ Security Portal
* Verify approved student out-passes and home-passes at the gate

## 🛠️ Technologies Used

* **Frontend:** HTML5, CSS3, Vanilla JavaScript, Vite (`http://localhost:3000`)
* **Backend:** Python, FastAPI, Uvicorn, Pydantic (`http://127.0.0.1:8000`)
* **Database:** SQLite (`backend/hostel.db`) with automatic `localStorage` fallback in offline mode
* **Email:** Python `smtplib` (configurable via `backend/.env` or the in-app Settings UI)

## 📂 Project Structure

```text
Hostel-management-system/
│
├── backend/
│   ├── main.py             # FastAPI application & REST API endpoints
│   ├── database.py         # SQLite schema initialization & initial seed data
│   ├── mailer.py           # Welcome email HTML generator & SMTP/preview sender
│   ├── requirements.txt    # Python dependencies (fastapi, uvicorn, pydantic)
│   ├── run.bat             # Windows script to start the FastAPI server
│   ├── .env.example        # Sample SMTP environment configuration
│   └── hostel.db           # SQLite database (auto-created on startup)
│
├── css/
│   ├── main.css
│   ├── components.css
│   └── dashboard.css
│
├── js/
│   ├── api.js              # Backend API client & health check
│   ├── storage.js          # SQLite sync + localStorage fallback
│   ├── auth.js             # Authentication & session handling
│   ├── app.js              # App bootstrap & routing
│   ├── admin.js            # Warden/Admin portal views & actions
│   ├── student.js          # Student portal views & actions
│   ├── security.js         # Security guard portal views
│   └── settings.js         # SMTP & profile settings UI
│
├── index.html
├── package.json
├── vite.config.js
├── start-tunnel.bat
└── README.md
```

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Sujagayakwad/Hostel-management-system.git
cd Hostel-management-system
```

### 2. Backend Setup (FastAPI + SQLite)

1. Install Python dependencies:
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

2. *(Optional)* Configure SMTP email credentials by copying `backend/.env.example` to `backend/.env`:
   ```env
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=your_email@gmail.com
   SMTP_PASSWORD=your_app_password
   SMTP_FROM=HostelEase <no-reply@hostel.com>
   ```
   > When `SMTP_USER` is left empty or as the default placeholder, HostelEase automatically returns the rendered HTML email for preview in the UI.

3. Start the backend server:
   * **Windows:** Double-click `backend/run.bat` or run `.\backend\run.bat`
   * **CLI:**
     ```bash
     cd backend
     python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
     ```
   The API will be available at `http://127.0.0.1:8000` and interactive Swagger docs at `http://127.0.0.1:8000/docs`.

### 3. Frontend Setup (Vite)

From the project root:
```bash
npm install
npm run dev
```
The frontend will be available at `http://localhost:3000`.

## 🔐 Default Seeded Accounts

On first startup, `backend/database.py` automatically seeds `backend/hostel.db` with sample accounts:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Chief Warden (Admin)** | `admin@hostel.com` | `admin123` |
| **Security Guard** | `security@hostel.com` | `security123` |
| **Student** | `rahul@hostel.com` | `student123` |
| **Student** | `priya@hostel.com` | `student123` |

## 🔌 Backend API Endpoints

| Area | Endpoints |
| :--- | :--- |
| **Health & SMTP** | `GET /api/health`, `GET /api/smtp-config`, `POST /api/smtp-config`, `POST /api/smtp-config/test` |
| **Auth** | `POST /api/auth/login`, `POST /api/auth/register`, `POST /api/students/register` |
| **Users** | `GET /api/users`, `GET /api/users/{user_id}`, `PUT /api/users/{user_id}`, `DELETE /api/users/{user_id}` |
| **Passes** | `GET /api/passes`, `POST /api/passes`, `PUT /api/passes/{pass_id}` |
| **Complaints** | `GET /api/complaints`, `POST /api/complaints`, `PUT /api/complaints/{comp_id}` |
| **Attendance** | `GET /api/attendance`, `POST /api/attendance` |
| **Mess Menu** | `GET /api/mess-menu`, `PUT /api/mess-menu/{day}` |
| **Notices** | `GET /api/notices`, `POST /api/notices`, `DELETE /api/notices/{notice_id}` |

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m "Add new feature"`)
4. Push the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

---

This project is developed for **educational and academic purposes**.

## 👨‍💻 Author

**Sujal Gayakwad**

---

⭐ If you find this project useful, consider giving it a **star** on GitHub!
