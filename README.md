# 🗳️ Real-Time Poll Rooms

A full-stack web application that allows users to create polls, share them via a link, and view live voting results in real time.
This project was built as part of a Full-Stack Assignment focused on real-time systems, persistence, and fair voting mechanisms.

---

## 🚀 Overview

Real-Time Poll Rooms lets anyone:

* Create a poll with multiple options
* Share a unique link with others
* Vote once on a poll
* Watch results update instantly without refreshing

The main goal of this project is to deliver a simple, stable, and scalable real-time voting experience.
The app follows the assignment requirements such as persistence, fairness controls, and real-time updates. 

---

## ✨ Features

✅ Poll Creation

* Create polls with a question and at least 2 options
* Automatic shareable link generation

✅ Join by Link

* Anyone with the URL can open and vote

✅ Real-Time Results

* Live updates across all connected users
* No manual refresh required

✅ Fairness / Anti-Abuse

* Prevents repeated or unfair voting (see section below)

✅ Persistent Data

* Polls and votes remain saved after refresh
* Links remain accessible later

---

## 🧠 Fairness / Anti-Abuse Mechanisms

This project includes the following protections:

### 1. One Vote per User Session

* Each device/session can vote only once.
* Prevents rapid repeated voting from the same browser.

**Limitations:** Users may bypass using different browsers/devices.

### 2. IP / Local Storage Vote Tracking

* Votes are validated using IP or stored identifiers.
* Helps reduce spam voting.

**Limitations:** VPN usage may bypass this protection.

> These mechanisms aim to reduce abuse while keeping the app simple and user-friendly.

---

## ⚙️ Tech Stack

Replace this section with your actual stack:

* **Frontend:** [React / Next.js / Vanilla JS / etc.]
* **Backend:** [Node.js / Express / Firebase / etc.]
* **Database:** [MongoDB / PostgreSQL / Supabase / etc.]
* **Realtime:** [WebSockets / Socket.io / Firebase Realtime / etc.]
* **Deployment:** [Vercel / Render / Netlify / Railway / etc.]

---

## 🛠️ Installation & Setup

Clone the repository:

```bash
git clone https://github.com/your-username/real-time-poll-rooms.git
cd real-time-poll-rooms
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open:

```
http://localhost:3000
```

---

## 🌐 Live Demo

👉 Public URL: **[ADD DEPLOYED LINK HERE]**

---

## ⚡ Edge Cases Handled

* Prevent voting without selecting an option
* Handling duplicate votes
* Poll updates while users join/leave
* Empty or invalid poll creation inputs
* Persistence after refresh

---

## ⚠️ Known Limitations

* Basic anti-abuse only (not fully secure against advanced attacks)
* Scaling may require message queues or caching
* UI optimizations can be improved

---

## 🔮 Future Improvements

* Authentication system
* Advanced analytics dashboard
* Better anti-bot protection
* Poll expiration timers
* Mobile-first UI enhancements

---

## 📄 Assignment Notes

This project satisfies the core requirements:

* Poll creation & shareable link
* Real-time voting updates
* Persistence of polls and votes
* Fairness controls against abuse
* Public deployment URL

(See assignment instructions for full criteria.) 

---

## 👨‍💻 Author

**Mohammad Saad Ahmed**

If you found this project helpful, feel free to ⭐ the repo!
