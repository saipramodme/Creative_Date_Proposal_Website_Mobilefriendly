# 🌙 A Special Request — Mobile Edition

A cinematic, full-screen mobile date proposal website with a starry night theme, swipe-style slides, and a WhatsApp send button.

---

## ✏️ How to Customize

### Change the Name (Line 60)

Open `index.html` and go to **line 60**. You will see:

```html
<div class="s-name">Sowmya</div>
```

Replace `Sowmya` with your crush's name:

```html
<div class="s-name">Your Crush's Name</div>
```

> The name also appears later in the ticket section (search for `Sowmya` using **Ctrl+F** / **Cmd+F** to find and replace all occurrences).

---

### Change the WhatsApp Number

Open `index.html` and search for `wa.me` — you will find this line:

```
https://wa.me/917013484303?text=${msg}
```

Replace `917013484303` with your own number in this format:

```
https://wa.me/[CountryCode][PhoneNumber]?text=${msg}
```

**Examples:**

| Country | Number | What to write |
|---------|--------|---------------|
| India (+91) | 9876543210 | `wa.me/919876543210` |
| USA (+1) | 4155550100 | `wa.me/14155550100` |
| UK (+44) | 7911123456 | `wa.me/447911123456` |

> No spaces, dashes, or + symbol — just the country code followed by the number directly.

---

## 🌐 How to Find Your Live URL

### On GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Your live URL appears at the top:
   > ✅ *Your site is live at* `https://yourusername.github.io/repo-name`

### On the Actions Tab

1. Go to your repository
2. Click the **Actions** tab
3. 🟡 Yellow circle = still building, ✅ Green checkmark = live and ready
4. Once green, your site is ready to share

---

## 🚀 Deploying to Vercel (cleaner URL)

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **Add New Project**
3. Import this repository
4. Click **Deploy** — no settings needed
5. Your URL will look like: `https://your-repo-name.vercel.app`

> Every push to GitHub auto-redeploys the site on Vercel instantly.

---

## 📱 What Makes This Version Different

| Feature | Description |
|---|---|
| **Dark cinematic theme** | Deep starry night background, animated twinkling stars |
| **Full-screen slides** | Each step (Question → Date → Time → Confirmation) fills the whole phone screen |
| **Progress dots** | Shows which step Sowmya is on, like an Instagram story |
| **Teasing "No" button** | Doesn't run away — instead shows 5 cheeky messages, then disappears |
| **Ticket-style confirmation** | Final screen looks like a boarding pass with Guest, Date, Time & Host |
| **WhatsApp button** | Sends the chosen date and time straight to your WhatsApp |
| **Optimized for mobile** | No zooming, no horizontal scroll, fits any phone screen perfectly |

---

## 💬 How the WhatsApp Button Works

When she picks a date and time and taps **Confirm**, the final slide shows a ticket with her selections, plus a green **"Send to Sai 💌"** button. Tapping it opens WhatsApp with a pre-filled message like:

```
💕 It's a Date, Sai!

I'll meet you on Monday, 23 June 2026 at 7:00 PM 🌹

Can't wait! ✨
```

She just hits send and it lands in your WhatsApp instantly.

---

## 📁 File Structure

```
index.html   → The entire mobile website (HTML + CSS + JS in one file)
README.md    → This notes file
```

---

## 💡 Tips

- Send this link **directly via WhatsApp or text** for the best mobile experience
- Works great as a full-screen webpage — no app install needed
- To update the site: edit `index.html` on GitHub and commit — it redeploys automatically
- Pairs well with the desktop version in your other repo if you want both!
