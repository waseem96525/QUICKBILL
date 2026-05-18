# QuickBill POS

A modern, fast, and beautiful Point of Sale (POS) system built with vanilla HTML, CSS, and JavaScript. Perfect for small businesses, cafes, and retail stores.

![QuickBill POS](https://img.shields.io/badge/POS-Ready-brightgreen)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black)
![License](https://img.shields.io/badge/License-MIT-blue)

## ✨ Features

- 🛒 **Smart Cart** - Add products, adjust quantities, apply discounts
- 💳 **Multiple Payments** - Cash, Card, UPI with change calculation
- 🧾 **Professional Receipts** - Print-ready thermal receipts with shop details
- 📊 **Dashboard & Reports** - Sales analytics, top products, low stock alerts
- ⚙️ **Customizable Settings** - Shop name, address, GSTIN, footer messages
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile
- 💾 **Persistent Data** - Everything saved in browser localStorage

## 🚀 Quick Deploy

### Deploy to Vercel (Recommended)

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin YOUR_REPO_URL
   git push -u origin main
   ```

2. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click **"New Project"**
   - Import your GitHub repository
   - Vercel auto-detects it's a static site
   - Click **"Deploy"**

3. **Done!** Your POS is live at `https://your-project.vercel.app`

### Alternative: Direct Deploy

You can also deploy directly without Git:
1. Go to [vercel.com/import](https://vercel.com/import)
2. Drag and drop the project folder
3. Deploy instantly

## 🛠️ Local Development

No build step required! Just open the file:

```bash
# Option 1: Open directly
open index.html

# Option 2: Use a local server (recommended)
npx serve .
# or
python -m http.server 8000
```

Then visit `http://localhost:8000`

## 📋 How to Use

### First Time Setup
1. Click **Settings** (gear icon)
2. Enter your shop name, address, phone, GSTIN
3. Set a custom footer message
4. Save settings

### Adding Products
1. Click the **"+" Add** button
2. Fill in product details (name, price, category, stock)
3. Optionally add offers (percentage or fixed discount)
4. Click **Save Product**

### Processing a Sale
1. Click products to add them to cart
2. Adjust quantities using +/- buttons
3. Apply item discounts or cart-wide discount
4. Select payment method (Cash/Card/UPI)
5. For Cash: enter amount received to calculate change
6. Click **Complete Sale**
7. Print the professional receipt

### Viewing Reports
- Click **Reports** for sales overview, top products, category breakdown
- Click **Dashboard** for KPIs, low stock alerts, and stock report

## 🖨️ Printing Receipts

Receipts are optimized for 80mm thermal printers:
- Click **Print** on any completed sale
- Or use **Reprint** to reprint the last bill
- Works with both thermal and regular printers

## 🛡️ Data & Privacy

- All data stored locally in browser (`localStorage`)
- No external servers or databases
- Clear data anytime from Reports → "Clear All Data"
- Export/import coming in future versions

## 🛠️ Tech Stack

- **Frontend**: Pure HTML5 + Tailwind CSS + Font Awesome
- **Storage**: Browser localStorage (no backend needed)
- **Print**: Native browser print with custom CSS
- **Deployment**: Static hosting (Vercel, Netlify, GitHub Pages)

## 📱 Browser Support

Works in all modern browsers:
- Chrome / Edge (recommended)
- Firefox
- Safari

## 🤝 Contributing

This is a single-file app - feel free to fork and customize!

## 📄 License

MIT License - Free to use for personal and commercial purposes.

---

**Made with ❤️ for small businesses**

Deployed on [Vercel](https://vercel.com)
