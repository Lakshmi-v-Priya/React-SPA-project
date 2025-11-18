**main.jsx**
```
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import { BrowserRouter } from "react-router-dom";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

**App.jsx**
```
import { Routes, Route, Link, Navigate } from "react-router-dom";
import { useState } from "react";

function App() {
  const [logged, setLogged] = useState(false);

  return (
    <div style={{ padding: 20 }}>
      <nav style={{ marginBottom: 20 }}>
        <Link to="/" style={{ marginRight: 10 }}>Home</Link>
        <Link to="/login" style={{ marginRight: 10 }}>Login</Link>
        <Link to="/dashboard/profile">Dashboard</Link>
      </nav>

      <Routes>

        {/* Home */}
        <Route path="/" element={<h1>Home Page</h1>} />

        {/* Login Page */}
        <Route
          path="/login"
          element={<Login logged={logged} setLogged={setLogged} />}
        />

        {/* Protected Dashboard */}
        <Route
          path="/dashboard/*"
          element={
            logged ? <Dashboard /> : <Navigate to="/login" replace />
          }
        />

      </Routes>
    </div>
  );
}

function Login({ logged, setLogged }) {
  return (
    <div>
      <h1>Login</h1>

      {logged ? (
        <p>You are already logged in!</p>
      ) : (
        <button onClick={() => setLogged(true)}>Click to Login</button>
      )}
    </div>
  );
}

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>

      <nav style={{ marginBottom: 20 }}>
        <Link to="profile" style={{ marginRight: 10 }}>Profile</Link>
        <Link to="settings" style={{ marginRight: 10 }}>Settings</Link>
        <Link to="notifications">Notifications</Link>
      </nav>

      <Routes>
        <Route path="profile" element={<h2>Profile Page</h2>} />
        <Route path="settings" element={<h2>Settings Page</h2>} />
        <Route path="notifications" element={<h2>Notifications Page</h2>} />
      </Routes>
    </div>
  );
}

export default App;
```
**output**:

<img width="844" height="668" alt="image" src="https://github.com/user-attachments/assets/ffaedd62-0de4-4db0-a9ce-63aee0de149e" />
