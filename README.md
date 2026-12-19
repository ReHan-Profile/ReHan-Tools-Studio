<div align="center">

<img src="logo.png" alt="ReHan Tools Studio" width="220" />

# 🧰 ReHan Tools Studio
### Powered by ReHan GaMer 🎮

**GIF Studio · Image → Video · Smart Tools · Games**
**Sab Kuch Ek Jagah — Ek Hi Offline File Mein**

[Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Web-4dff2a?style=for-the-badge)
[Offline](https://img.shields.io/badge/Works-100%25%20Offline-ff7a2b?style=for-the-badge)
[Size](https://img.shields.io/badge/Size-Only%20~174%20KB-0b1220?style=for-the-badge)
[Free](https://img.shields.io/badge/100%25-Free-00d4ff?style=for-the-badge)

[✨ Features](#-features) • [🎮 Tools](#-rehan-gamer--smart-tools) • [🎮 Games](#-games--chat) • [📢 Ads](#-ads-setup-important) • [🚀 Run Live](#-run-on-github-pages) • [📦 Android AAB](#-android-build-capacitor)

</div>

---

> **A single-file offline app (`index.html`): GIF Studio, Image → Video, and a set of smart tools. Everything runs on the device. Ready to wrap as an Android app (AAB) with Capacitor.**
>
> **ایک ہی فائل (`index.html`) والی آف لائن ایپ: GIF اسٹوڈیو، امیج سے ویڈیو، اور اسمارٹ ٹولز۔ سب کچھ فون پر چلتا ہے۔ Capacitor کے ذریعے اینڈرائیڈ ایپ (AAB) بنانے کے لیے تیار ہے۔**

---

## ✨ Features / خصوصیات

### 🎬 GIF Studio - Sab Se Powerful

- 🖼️ **Images + Videos → GIF / WebM** - Sharp, Clear, No Blur
- 🎥 **Image → Video** - Ek Photo se "Living" Looping Video banao
- 🎨 **16 Colour Looks** - Teal & Orange, Noir, Cyberpunk, HDR Punch, Bleach Bypass, Rose Gold aur bohot saare
- 🔄 **13 Transitions** - Cross Fade, Dip, Slide, Push, Wipe, Zoom, Circle, Glitch, Flash, Blinds, Spin, Door Split, Hard Cut
- 🌦️ **Weather Effects** - Fog, Storm, Rain, Snow, Wind, Sun Rays, Dust, Embers, Fireflies
- ✨ **Overlays** - Soft, Golden, Silver aur Rainbow Stars, Hearts, Rainbow Hearts, Butterflies, Storm Flash
- 💧 **Visible Watermark** - Har download par, Rewarded Ad dekh kar remove ho jata hai
- ©️ **Copyright Line** - Downloaded GIF, PNG aur JPG files ke andar likhi jati hai

---

## 🎮 ReHan GaMer - Smart Tools

| Tool | Kya Karta Hai? |
| :--- | :--- |
| 💱 **Unit + Currency** | Unit Converter + Live Currency Rates - Offline me Last Saved Rates |
| 🔑 **Password Gen + Eye** | Strong Password Generator + Eye se Show / Hide |
| ₿ **Crypto Live Rates** | BTC, ETH, USDT, SOL, BNB - USD + PKR me, 24h Change, Mini Chart, Har 30 Sec Refresh |
| 🎤 **Text To Speech** | English / Urdu, Male, Female, Boy, Girl Voices, Speed Slider - Device Voices use hoti hain |
| 🗜️ **Image Compressor** | High / Medium / Low, WhatsApp + TikTok Sizes, Before / After Size |
| 🔄 **Image Converter** | JPG ⇄ PNG ⇄ WebP - Full Resolution me |
| 🎨 **Color Picker** | HEX, RGB, HSL, One-Tap Copy |
| 💰 **Discount Calc** | Price, Discount aur Tax - Ek saath |
| ⏱️ **Stopwatch, Timer, BMI, Word Counter** | Roz ke kaam ke Utilities |
| 🖼️ **Thumbnail Maker** | Sharp Titled Thumbnails - YouTube / TikTok ke liye |
| 🎂 **Age Calculator** | Years, Months, Days, Total Days + Hours, Day of Birth, Next Birthday Countdown |

---

## 🎮 ReHan GaMer Games & Chat

**Khel bhi, Seekh bhi!**

- 🧩 **Memory Game**
- 🧮 **Math Blitz**
- ⚡ **Reflex Game**
- ❌ **Tic-Tac-Toe** - Computer ke saath
- 🔢 **Number Guess**
- ❓ **Quiz Game**
- 🤖 **ReHan GaMer Chat** - Offline Chat, App ke baare me koi bhi sawal poochho

---

## 🔥 Final Polish in This Version / Is Version ki Tabdeeliyan

| Area | What Changed |
| :--- | :--- |
| **Branding** | Header now reads **Powered by ReHan GaMer** (exact capitals as in the reference screenshot) |
| **Rewarded Ad** | Watermark removal now uses a real **Rewarded Ad**. Reward sirf tab milega jab Ad poora dekha jaye |
| **Ad Safety** | Banner aur Rewarded Ads sirf **G-Rated (General Audience)** Ads maangte hain |
| **Banner Space** | Reserved area 50px se **60px** kar diya, taake Banner kabhi Content ko Cover na kare |
| **Effects** | Sizes ab Output Resolution ke saath scale hote hain, Preview aur Export 480p, 720p, 1080p par same lagenge |
| **Rain** | Drops ab Wind me Left jaane par Screen se bahar nahi jaati, Depth Layers (Far, Near) Natural lagte hain |
| **Stars** | Glow + 4-Point Sparkle, Brighter Twinkle |
| **Hearts** | Brighter Colours, Highlight, Gentle Sway |
| **Butterflies** | Wings ab Mid-Flap me gayab nahi hoti, Body add ki gayi |
| **GIF Smoothness** | Default **25 fps**, jo GIF exact time kar sakta hai (4 cs per frame). 20 fps bhi add hai |
| **Speed** | Sharpening ab har Frame par naya Buffer banane ke bajaye ek hi Buffer reuse karta hai |
| **Images** | Sab Embedded Images ab **WebP** hain. Favicon 14 KB → 4 KB, Emblem 37 KB → 13 KB, Logo 33 KB → 13 KB |
| **Size** | File **263 KB se 174 KB** ho gayi hai |

---

## 📢 Ads Setup (Important) / ایڈز سیٹ اپ

File abhi **Google TEST Ad IDs** use kar rahi hai. Google Play par Publish karne se pehle:

1. AdMob me apni App banao aur **App ID**, **Banner** Ad Unit ID aur **Rewarded** Ad Unit ID note karo.
2. `index.html` me `const ID={...}` ke andar `const Ads` me teeno Test IDs replace karo.
3. Android Project me bhi Test App ID replace karo (`AndroidManifest.xml`, meta-data `com.google.android.gms.ads.APPLICATION_ID`).
4. Usi Code me `isTesting:true` aur `initializeForTesting:true` ko Release Build ke liye `false` kar do.

### 🚫 Blocking Adult, Gambling and Alcohol Ads / نامناسب ایڈز کی روک تھام

App AdMob se sirf G-Rated Ads maangti hai. Poori Protection ke liye AdMob Console me bhi ye set karo, kyunki Categories ko poori tarah sirf Console hi Block kar sakta hai:

- AdMob → **Blocking controls** → **Sensitive categories** (apni App select karo)
- Block karo: **Sexual & Suggestive Content, Gambling & Betting, Alcohol, Dating, Politics**
- Ye Banner aur Rewarded Ad dono par lagu hoga.

### 🎁 How the Rewarded Ad Works / ریوارڈڈ ایڈ کیسے کام کرتا ہے

1. User **Watch Rewarded Ad to Remove Watermark** dabata hai.
2. Ad chalta hai. Agar User beech me band kar de ya Ad Load na ho, to **koi Reward nahi** milega aur Watermark rahega.
3. Agar Ad poora dekha jaye, to **sirf agla Download** bina Watermark ke hoga. Uske baad Watermark wapas aa jayega jab tak dobara Ad na dekha jaye.

Normal Browser me (No Capacitor) 5-Second Countdown wala Simulated Test Ad dikhaya jata hai.

---

## 🚀 Run on GitHub Pages - Live Karo

```bash
1. index.html aur README.md ko is Repo me Upload karo
2. Settings → Pages kholo, Branch: main, Folder: / (root) select karo, Save karo
3. App Live ho jayegi yahan par:
