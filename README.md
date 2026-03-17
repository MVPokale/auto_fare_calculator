# 🛺 Pune Auto Fare Calculator

Official auto-rickshaw fare calculator for Pune, Maharashtra based on the tariff card effective from 01/02/2025.

## 🌐 Live Demo
[View Live App](https://YOUR-USERNAME.github.io/pune-auto-fare/)

## ✨ Features

- ✅ **Accurate fare calculation** based on official Maharashtra RTO rates
- ✅ **Minimum fare:** ₹26.00
- ✅ **Per km rate:** ₹17.14 (rounded to nearest rupee)
- ✅ **Night charges:** 25% additional (12 AM - 5 AM)
- ✅ **Waiting charges:** 10% of fare per minute
- ✅ **Luggage charges:** ₹6 per large package (>60×40 cm)
- ✅ **Customizable rates** in settings
- ✅ **Works offline** after first load
- ✅ **Mobile-friendly** PWA design
- ✅ **Black & Yellow** Pune auto theme

## 📱 How to Use

1. Enter the distance in kilometers
2. Optionally add waiting time in minutes
3. Select night charges if traveling between 12 AM - 5 AM
4. Select luggage if carrying large items
5. Click "Calculate Fare"

## ⚙️ Settings

Tap the settings icon (⚙️) to customize:
- Base fare
- Per km rate
- Night charge percentage
- Luggage charge
- Waiting charge percentage
- Reset to official rates

## 🚀 Deployment Instructions

### Deploy to GitHub Pages:

1. **Create a new repository** on GitHub
2. **Upload** the `index.html` file
3. Go to **Settings** → **Pages**
4. Select **Branch: main** and **Folder: / (root)**
5. Click **Save**
6. Your app will be live at: `https://YOUR-USERNAME.github.io/REPO-NAME/`

### Alternative: Deploy to Netlify

1. Go to [Netlify](https://netlify.com)
2. Drag and drop the `index.html` file
3. Done! Get instant URL

## 📄 Official Tariff

Based on Maharashtra Motor Vehicle Department tariff card (w.e.f. 01/02/2025)

**Fare Calculation Method:**
- **Formula:** Fare = Distance × ₹17.14 (rounded to nearest rupee)
- **Minimum Fare:** ₹26 (applies when calculated fare is less than ₹26)
- **Rounding:** Up to 49 paise → neglected | 50 paise and above → rounded up

**Examples:**
- **1.0 km** → 1.0 × 17.14 = 17.14 → **₹26** (minimum applied)
- **1.5 km** → 1.5 × 17.14 = 25.71 → **₹26** (minimum applied)
- **2.0 km** → 2.0 × 17.14 = 34.28 → **₹34**
- **2.4 km** → 2.4 × 17.14 = 41.13 → **₹41** (PDF example)
- **3.6 km** → 3.6 × 17.14 = 61.70 → **₹62** (PDF example)
- **5.0 km** → 5.0 × 17.14 = 85.70 → **₹86**

## 📝 License

This is an unofficial calculator based on public tariff data. Always verify with the official meter reading.

## 🛠️ Tech Stack

- Pure HTML, CSS, JavaScript
- LocalStorage for offline data
- PWA-ready
- No dependencies

---

Made with ❤️ for Pune
