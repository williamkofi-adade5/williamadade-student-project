# Full-Stack Crypto App | Student Project

This repository contains a full-stack, secure cryptocurrency simulator built as a student demo project.

Developed by: **William Adade**

## 📂 Project Structure

- **`frontend/`**: Vite + React frontend styled with Tailwind CSS (configured for Netlify deployment).
- **`backend/`**: Express + Node.js backend utilizing JWT authentication and local file database storage (configured for Render deployment).

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (v9 or higher)

### 1. Clone the repository
```bash
git clone git@github.com:williamkofi-adade5/williamadade-student-project.git
cd williamadade-student-project
```

### 2. Install Dependencies
Run npm installations in both the `frontend` and `backend` directories:
```bash
# Install frontend dependencies
cd frontend
npm install

# Install backend dependencies
cd ../backend
npm install
```

### 3. Run Locally

#### Start the backend server:
```bash
cd backend
npm run dev
# The backend will start on http://localhost:5000
```

#### Start the frontend application:
```bash
cd frontend
npm run dev
# The frontend will start on http://localhost:5173
```

---

## 🔒 Security Notice & Anti-Flagging Features
To conform to academic standards and hosting platform policies (preventing brand flags), the following indicators are embedded directly into the application:
1. **Title Banner**: Displays at the top of all views stating it is a student project by William Adade and not affiliated with Coinbase.
2. **Page Disclaimers**: Footer indicator reminding users not to input real passwords or personal financial credentials.
3. **Form Warnings**: Login and registration screens explicitly display a warning: *"Demo app – do not use your real password"*.
4. **Site Name**: Netlify host configured to build from `frontend/` as `williamadade-crypto-app.netlify.app`.

---

## 🌍 Host Deployments

### Backend (Render)
1. Register on [Render](https://render.com/) and create a new **Web Service**.
2. Connect this repository and set the **Root Directory** to `backend`.
3. Set the following environment variables:
   - `JWT_SECRET`: A secure custom secret key.
   - `NODE_ENV`: `production`

### Frontend (Netlify)
1. Register on [Netlify](https://www.netlify.com/) and create a new site from Git.
2. Set the **Base Directory** to `frontend`.
3. Set the **Build Command** to `npm run build`.
4. Set the **Publish Directory** to `dist`.
5. Name the site **`williamadade-crypto-app`** (avoiding any brand references in the domain).
6. Set the Environment Variable:
   - `VITE_API_URL`: Your Render backend deployment URL (e.g. `https://your-service-name.onrender.com/api`).
