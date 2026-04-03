# 💰 Ledger — Finance Dashboard

A modern, feature-rich financial dashboard for tracking income, expenses, and investment analytics with real-time data visualization and comprehensive insights.

---

## 🎯 Overview

**Ledger** is a professional-grade finance dashboard that provides:
- Real-time portfolio tracking
- Transaction management with advanced filtering
- Interactive data visualization with Chart.js
- Category-based expense analytics
- Multi-theme support (Dark/Light)
- Responsive design for all devices
- Role-based access control (Admin/Viewer)

Perfect for personal finance management, investment tracking, or as a template for financial applications.

---

## ✨ Key Features

### 📊 Dashboard Analytics
- **Summary Stats** — Portfolio value, monthly income, expenses, net worth
- **Trend Chart** — 12-month financial trends with interactive visualization
- **Donut Chart** — Expense distribution by category
- **Bar Chart** — Monthly spending comparison
- **Net Worth Tracker** — Track wealth accumulation over time
- **Recent Transactions** — Quick preview of latest activities

### 💳 Transaction Management
- Add, edit, and delete transactions
- Filter by category, type, date range
- Sort by any column (Click headers)
- Advanced search functionality
- Transaction history with full details
- Transaction type badges (Income/Expense)

### 🔍 Advanced Insights
- Spending patterns by category
- Top spending categories
- Income vs Expense analysis
- Budget recommendations
- Trend analysis over time
- Monthly breakdown

### ⚙️ Customization
- **Dark/Light Theme Toggle** — Easy on the eyes
- **Role Selection** — Admin or Viewer mode
- **Category Management** — Add custom categories
- **Data Export** — Export to CSV format
- **Responsive Design** — Works on desktop, tablet, mobile

### 🔐 Access Control
- Admin Role — Full access to all features
- Viewer Role — Read-only access
- Visual role indicators
- Role-based UI restrictions

---

## 🛠 Tech Stack

| Component | Technology |
|---|---|
| **Frontend** | HTML5, CSS3 (Custom Properties, Grid, Flexbox) |
| **Visualization** | Chart.js 4.4.1 |
| **JavaScript** | Vanilla ES6+ |
| **Fonts** | Outfit (UI), JetBrains Mono (data/code) |
| **Styling** | CSS-in-JS with design tokens |
| **Data Storage** | LocalStorage (Browser) |
| **Deployment** | Static HTML file |

---

## 📦 Installation & Setup

### Option 1: Direct Browser Opening
Simply open `finance-dashboard-v2 (1).html` in your modern web browser. No installation required!

### Option 2: Local Server (Recommended)

**Using Python:**
```bash
cd path/to/precious
python3 -m http.server 8000
# Navigate to: http://localhost:8000/finance-dashboard-v2\ \(1\).html
```

**Using Node.js:**
```bash
npx serve .
# Or: npx http-server
# Navigate to the provided local URL
```

**Using VS Code:**
1. Install "Live Server" extension
2. Right-click `finance-dashboard-v2 (1).html`
3. Select "Open with Live Server"

### Option 3: Deploy Online

**Firebase Hosting:**
```bash
npm install -g firebase-tools
firebase init hosting
# Add file to public folder
firebase deploy
```

**GitHub Pages:**
1. Push to GitHub repository
2. Enable GitHub Pages in repository settings
3. Select `main` branch as source

**Netlify Drag & Drop:**
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the HTML file
3. Automatic deployment

---

## 🚀 Quick Start

1. **Open the Dashboard**
   - Double-click `finance-dashboard-v2 (1).html` or use a local server

2. **Initial Setup**
   - Dashboard loads with sample data automatically
   - Review the Dashboard tab for overview
   - Data persists in browser LocalStorage

3. **Add Your First Transaction**
   - Click "+ New Transaction" button
   - Fill in: Amount, Category, Type (Income/Expense), Date, Description
   - Click "Save Transaction"

4. **Explore Features**
   - **Dashboard** — View overview and charts
   - **Transactions** — Manage all transactions
   - **Insights** — Analyze spending patterns
   - **Settings** — Adjust preferences (Theme, Role, Data)

5. **Manage Data**
   - Export to CSV: Click "Export" button
   - Clear all: Use browser DevTools LocalStorage or refresh + clear

---

## 📁 Project Structure

```
finance-dashboard-v2 (1).html
├── <head>
│   ├── Meta tags & viewport configuration
│   ├── Google Fonts (Outfit, JetBrains Mono)
│   ├── Chart.js library CDN
│   └── <style> (Complete CSS system)
│
├── <body>
│   ├── SVG Icon Sprite (45+ icons)
│   ├── Shell Layout
│   │   ├── Sidebar
│   │   │   ├── Logo & branding
│   │   │   ├── Navigation menu
│   │   │   ├── Settings (Theme, Role)
│   │   │   └── Version info
│   │   │
│   │   ├── Main Content
│   │   │   ├── Topbar (Title, actions)
│   │   │   └── Page content (pages)
│   │   │       ├── Dashboard page
│   │   │       ├── Transactions page
│   │   │       └── Insights page
│   │   │
│   │   └── Modal (Add/Edit transactions)
│   │
│   └── <script> (All JavaScript logic)
│       ├── Data initialization
│       ├── Utility functions
│       ├── Chart building
│       ├── Transaction management
│       ├── UI interactions
│       └── LocalStorage persistence
```

---

## 🎨 Design System

### Color Palette (Dark Mode)
```css
--cyan:   #00d4ff  (Accent primary)
--violet: #7c5cfc  (Accent secondary)
--grn:    #10d98a  (Positive/Income)
--red:    #ff4d6d  (Negative/Expense)
--amb:    #fbbf24  (Warning)
--blu:    #3b82f6  (Info)
```

### Spacing Scale
- `8px` → `--rs` (small, radius)
- `12px` → Default padding
- `16px` → `--rl` (large radius)
- `24px` → Page padding

### Typography
- **Display:** Outfit 700–800 (headings)
- **Body:** Outfit 400–600 (normal text)
- **Mono:** JetBrains Mono 400–600 (numbers, code)

---

## 🧑‍💻 Usage Guide

### Dashboard Page

The main overview with key metrics:

1. **Stat Cards** — Portfolio value, monthly income, expenses, net worth
2. **Trend Chart** — 12-month trend visualization
3. **Donut Chart** — Expense breakdown by category
4. **Bar Chart** — Monthly spending comparison
5. **Net Worth** — Cumulative wealth tracking
6. **Recent Txs** — Last 5 transactions

### Transactions Page

Full transaction management:

1. **Add Transaction** — Click "+ New Transaction"
   - Enter amount, category, type, date, description
   - Categories auto-populate based on transaction type

2. **Search & Filter**
   - Search box for quick lookup
   - Category and Type filters
   - Date range selector

3. **Sort** — Click any column header to sort

4. **Edit** — Click edit icon on any row

5. **Delete** — Click delete icon (with confirmation)

### Insights Page

Advanced analytics and patterns:

1. **Spending by Category** — Horizontal bar chart
2. **Top Categories** — Ranked spending breakdown
3. **Monthly Trends** — Income vs Expense monthly
4. **Budget Health** — Current vs target spend
5. **Recommendations** — Personalized insights

### Settings

Customize your experience:

1. **Theme Toggle** — Dark/Light mode
2. **Role Selection** — Admin/Viewer
3. **Data Export** — Download as CSV
4. **Clear Data** — Reset all transactions (warning dialog)

---

## 📊 Data Structure

### Transaction Object
```javascript
{
  id: "tx_1234567890",
  type: "expense",              // "expense" or "income"
  category: "food",             // Predefined categories
  amount: 45.99,                // Number (2 decimals)
  date: "2025-03-15",          // YYYY-MM-DD format
  description: "Lunch",         // Optional text
  tags: ["food", "dining"],     // Auto-generated
  timestamp: 1710432000000      // Unix milliseconds
}
```

### State Object
```javascript
ST = {
  theme: "dark",        // "dark" or "light"
  role: "admin",        // "admin" or "viewer"
  txs: [...],          // Array of transactions
  categories: {...},    // Category definitions
  ...
}
```

---

## 🔌 API Reference

### Core Functions

#### Navigation & UI
```javascript
goPage(page, el)              // Navigate to page (dashboard/transactions/insights)
toggleTheme()                 // Toggle dark/light mode
setRole(role)                 // Set user role (admin/viewer)
toggleSb()                    // Toggle sidebar on mobile
```

#### Transactions
```javascript
saveTx()                      // Save new or edited transaction
editTx(id)                    // Load transaction for editing
delTx(id)                     // Delete transaction with confirmation
```

#### Rendering
```javascript
buildDash()                   // Render entire dashboard
buildTrend()                  // Build trend chart
buildDonut(txs)              // Build donut chart
buildBarC()                   // Build bar chart
buildNetS()                   // Build net worth chart
buildRecent()                 // Render recent transactions
renderTx()                    // Render transactions table
renderInsights()              // Render insights page
```

#### Utilities
```javascript
fmt(n)                        // Format number with separator
catChip(cat)                  // Get category badge HTML
typeBadge(type)               // Get type badge HTML
showToast(msg, type)          // Show notification
```

---

## 💾 Data Persistence

All data is stored in **Browser LocalStorage**:
- Key: `ledger_st`
- Format: JSON
- Persists across sessions
- Clears when browser data is cleared

**Backup Your Data:**
```javascript
// Export to JSON
const data = JSON.stringify(ST);
console.log(data);  // Copy and save

// Import from JSON
// Manual update in DevTools or API call
```

---

## 🎮 Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Escape` | Close modal or sidebar |
| `Tab` | Navigate form fields |
| `Enter` | Submit form |
| `Ctrl+S` / `Cmd+S` | Save transaction (if in form) |
| `Ctrl+E` / `Cmd+E` | Export data |

---

## 🌐 Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)
- ⚠️ IE11 (Not supported)

---

## 📱 Responsive Breakpoints

| Breakpoint | Device | Changes |
|---|---|---|
| `1120px` | Large desktop | Full layout |
| `860px` | Tablet | Grid adjusts |
| `768px` | iPad/Small tablet | Sidebar overlay |
| `540px` | Mobile | Single column |

---

## 🛡️ Security & Privacy

- ✅ **Client-side only** — No data sent to servers
- ✅ **LocalStorage encryption** — Optional browser protection
- ✅ **No tracking** — Complete privacy
- ✅ **No cookies** — Data stays local
- ✅ **HTTPS recommended** — For deployment

**Data Export:** 
- Download as CSV for backup
- Import your own CSV (format required)

---

## 🐛 Troubleshooting

### Data Not Persisting?
- Check browser LocalStorage is enabled
- Clear cache and try again
- Use incognito/private mode to test

### Charts Not Showing?
- Ensure Chart.js CDN is accessible
- Check browser console for errors
- Try refreshing the page

### Sidebar Issues on Mobile?
- Tap hamburger menu to toggle
- Tap overlay to close
- Use responsive mode in DevTools to debug

### Slow Performance?
- Large datasets slow down rendering
- Archive old transactions
- Clear browser cache
- Use modern browser version

---

## 🚀 Customization Guide

### Add New Category
Edit the `CATS` object in the script:
```javascript
const CATS = {
  expense: ['Food', 'Transport', 'Utilities', 'YOUR_CATEGORY'],
  income: ['Salary', 'Freelance', 'Investment', 'YOUR_CATEGORY']
};
```

### Change Color Scheme
Update CSS variables in `:root`:
```css
:root {
  --cyan: #your-color;
  --violet: #your-color;
  --grn: #your-color;
  /* ... etc */
}
```

### Modify Chart Options
Edit `buildTrend()`, `buildDonut()`, etc. functions to customize colors, labels, animations.

### Add New Page
1. Create new page HTML with class `page`
2. Add navigation link in sidebar
3. Add page handler in `goPage()` function
4. Implement page rendering function

---

## 📈 Performance Tips

- **Limit transactions**: Archive or delete old entries quarterly
- **Use filters**: Narrow down datasets for faster rendering
- **Browser cache**: Enable caching for offline access
- **Optimize images**: If adding charts or logos
- **Minify code**: For production deployment

---

## 🤝 Contributing

Want to improve this project?

1. Fork and create a feature branch
2. Follow the existing code style
3. Test on multiple browsers
4. Document your changes
5. Submit a pull request

**Areas for contribution:**
- Multi-currency support
- Budget goals & tracking
- Bill reminders
- Receipt scanning
- Mobile app version
- Backend integration

---

## 📄 License

This project is provided as-is for personal and educational use.

**Attribution:**
- Chart.js — [Apache 2.0](https://github.com/chartjs/Chart.js/blob/master/LICENSE.md)
- Google Fonts — Open Source
- Icons & Design — Original creation

---

## 📞 Support & Contact

- **Issues**: Check browser console (F12) for errors
- **Questions**: Review this README and inline comments
- **Feedback**: Consider forking and customizing

---

## 🎓 Learning Resources

- [Chart.js Documentation](https://www.chartjs.org/docs/latest/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Variables Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/--*)
- [LocalStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [Financial Math](https://www.investopedia.com/)

---

## 🗺️ Roadmap

**Planned Features:**
- 📊 Advanced portfolio analytics
- 💰 Multi-currency support
- 🏦 Bank account syncing
- 📱 Mobile app (React Native)
- 🔔 Bill reminders
- 🎯 Budget goals
- 📈 Prediction algorithms
- 👥 Collaborative budgeting
- 🌐 Cloud sync

---

## 📋 Changelog

### v1.0.0 (Initial Release)
- ✅ Core dashboard with analytics
- ✅ Transaction management
- ✅ Dark/Light theme
- ✅ Role-based access
- ✅ CSV export
- ✅ Responsive design
- ✅ Chart.js integration

---

**Created:** 2025
**Last Updated:** April 2026
**Version:** 1.0.0

---

**Enjoy tracking your finances! 💚**
