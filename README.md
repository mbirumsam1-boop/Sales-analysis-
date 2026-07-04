# 📊 SalesIQ — Analytics Dashboard

A modern, fully-functional **sales analytics web application** built with vanilla JavaScript, Chart.js, and a beautiful dark theme. Perfect for businesses to analyze and visualize sales performance in real-time.

## ✨ Features

### KPI Cards
- **Total Revenue**: $842.3K with 14.3% growth
- **Total Orders**: 4,738 orders with 8.7% growth
- **Average Order Value**: $177 with 5.1% growth
- **Conversion Rate**: 3.8% with 1.2% decline

### Interactive Charts
- **Line Chart**: Revenue & Orders over 12 months
- **Doughnut Chart**: Sales breakdown by product category
- **Bar Chart**: Daily sales for last 30 days (this period vs previous)
- **Horizontal Bar Chart**: Sales by geographic region

### Data Tables
- **Top Products**: Ranked by revenue with units and revenue columns
- **Category List**: Interactive category breakdown with percentages

### Sparklines
- Weekly Average: $58.7K
- Present Day: $24.3K
- 30-Day Trend: +14.3%

### Additional Features
- 📱 Fully responsive design (mobile, tablet, desktop)
- 🎨 Modern dark theme with mint, amber, and rose accents
- ⏱️ Animated KPI counters on page load
- 📥 CSV export functionality
- 🔄 Period selector (7D, 30D, 90D, 1Y)
- 🧭 Navigation sidebar with menu items

## 🚀 Quick Start

1. **Clone or download this repository**
2. **Open `index.html` in your browser**
3. **No dependencies or build process required** — it works out of the box!

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox
- **JavaScript (ES6+)** - Data manipulation and interactions
- **Chart.js 4.4.1** - Data visualization
- **Google Fonts** - Inter & DM Mono typefaces

## 📊 Data Structure

### Monthly Data
```javascript
monthlyRevenue = [148200, 162400, ..., 271200]
monthlyOrders = [312, 341, ..., 568]
