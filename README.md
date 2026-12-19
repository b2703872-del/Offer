# 📶 FREE 5GB DATA FOR NIGERIANS!

> New Year Special Gift For All Nigerians! Claim Your FREE 5GB Data for MTN, Airtel, Glo and 9mobile.

![Live](https://img.shields.io/badge/Status-Live-green)
![Made With](https://img.shields.io/badge/Made%20With-HTML%20%7C%20JS-blue)

## 🚀 Live Demo

**Your Vercel Link Here:** `https://your-name.vercel.app`

> After you deploy, replace the link above with your real Vercel link.

## ✨ How It Works

1.  Person opens your Vercel link
2.  Person puts phone number — network shows automatically (MTN, Airtel, Glo, 9mobile)
3.  Person presses **SAVE** — Share Pop-up shows for middle
4.  Person presses **SHARE ON WHATSAPP** — WhatsApp **APP** opens straight (no browser)
5.  Person presses **SHARE ON MESSENGER** — Messenger **APP** opens straight (no browser)
6.  Person shares, comes back to site — **Progress line moves BY ITSELF**
    - `0 -> 1 / 3 -> 2 / 3 -> 3 / 3`
    - It does NOT count instantly when they press SHARE
    - It counts only when they come back from App
    - It will NOT pass `3 / 3` (15 people)
7.  After 3 shares — **UNLOCK MY 5GB** shows

## 📁 Files Inside This Repo

| File | What It Does |
| :--- | :--- |
| `index.html` | Main website — FULL code |
| `server.js` | Server that serves `index.html` for Vercel, so 404 no show |
| `vercel.json` | Vercel settings — tells Vercel to use `server.js` |
| `package.json` | Node settings for Vercel |
| `README.md` | This file |

## 🌐 How To Deploy To Vercel (From GitHub)

1.  Upload all files to this GitHub repo (same folder, no sub-folder)
2.  Go to [vercel.com](https://vercel.com) → **Add New** → **Project**
3.  **Import Git Repository** → Select this repo
4.  Press **Deploy**
5.  Wait 1 minute → Your link go work, 404 go comot

## ⚙️ What You Need To Change

### 1. Vercel Link
You **DO NOT** need to change it.
Share link uses `window.location.href`, it will auto-use your Vercel link.

### 2. AdSense Ad
Open `index.html`, find:
