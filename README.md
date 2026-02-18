# 🎄 Christmas Countdown Timer (Santa is Coming!)

A festive countdown timer that shows how many **days, hours, minutes, and seconds** are left until Christmas. The app includes a snowfall-style particle background, a holiday song you can start with a button, and a final “Merry Christmas!” message when the countdown reaches zero.

---

## ✨ Features

- **Live countdown** to Christmas (days / hours / minutes / seconds)
- Automatically updates every second using `setInterval`
- Displays a **MERRY CHRISTMAS!!! HO! HO! HO!** message when the countdown ends
- **Holiday music** with a play button
- **Snow-like particle animation** using `particles.js`
- Responsive, simple UI with custom fonts

---

## 🧰 Built With

- **HTML5**
- **CSS3**
- **JavaScript (Vanilla)**
- **particles.js** (background animation)
- **Google Fonts** (Montserrat, Staatliches)

---

## 📁 Project Structure

```txt
christmas-countdown/
├─ index.html
├─ style.css
├─ index.js
├─ song.mp3
└─ (optional images/assets)
```
---

## 🚀 How to Run Locally
**Option 1 — Open directly**

Open index.html in your browser.

**Option 2 — Use VS Code Live Server (recommended)**

1. Open the project folder in **VS Code**

2. Install **Live Server**

3. Right-click index.html

4. Click **Open with Live Server**

---

## 🕒 Countdown Logic

- The app calculates the time difference between **now** and the target date:
December 25, 2026 00:00

- It converts milliseconds into days, hours, minutes, and seconds.

- When the timer reaches 0, it:

  - Stops the interval

  - Sets all counters to 0

  - Updates the title text and applies a red style class

---

## 🎵 Audio

The app includes background music:

- Audio element: #myAudio

- Play button: #myButton

Note: Some browsers block autoplay. Using a button click ensures audio can play.

---

## 🎯 Purpose of This Project

This project demonstrates frontend skills including:

- Working with Dates and countdown timers

- DOM manipulation and UI updates

- Event listeners (button controls)

- Integration of third-party libraries (particles.js)

- Building a themed mini-app with interactive visuals

---

## 👩‍💻 Author

Viktoriia Adasynska

Frontend Developer
