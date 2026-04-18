# React Router Example — Module 6, Week 3, Day 2

A React app demonstrating React Router DOM v6 features: BrowserRouter, Routes, Route, Link, Outlet, useParams, and nested routes.

## 🚀 Getting Started

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📦 Dependencies

| Package | Version |
|---|---|
| react | ^18.2.0 |
| react-dom | ^18.2.0 |
| react-scripts | 5.0.1 |
| history | ^5.3.0 |
| react-router-dom | ^6.8.0 |

---

## 🗺️ Routes

| URL | Component | Description |
|---|---|---|
| `/` | `Home` | Home view |
| `/about` | `About` | About view |
| `/posts` | `Posts` + `PostLists` | Blog list (nested route) |
| `/posts/:slug` | `Posts` + `Post` | Individual blog post (dynamic param) |

---

## 💡 Key Concepts Demonstrated

- **BrowserRouter** — wraps the app to enable routing
- **Routes / Route** — declarative route matching (v6 style)
- **Link** — client-side navigation without page reload
- **Outlet** — renders nested child routes inside a parent layout
- **useParams** — reads dynamic URL parameters (`:slug`)
- **Nested Routes** — `PostLists` and `Post` nested inside `Posts`

---

## 📁 Project Structure

```
src/
├── App.js      # All components and routing in one file (as per demo instructions)
└── index.js    # React 18 entry point
```

---

## 📝 Submission

- **Due:** Today 10:30 PM PT
- **Submit:** Post GitHub link on GAP Week 7 Day 2 Exercise
