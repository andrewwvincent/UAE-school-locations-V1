# UAE School Network - Strategic Expansion Map

Interactive map visualization of a strategic 122-school network across the UAE, featuring three tiers of educational institutions optimized for market positioning and geographic coverage.

## 🎯 Network Overview

- **Total Schools**: 122
- **Total Capacity**: 122,000 students
- **Annual Revenue**: $3.7 Billion
- **Geographic Coverage**: Dubai, Abu Dhabi, and surrounding areas

## 🏫 School Tiers

### 🏆 Flagship Alpha Schools (2)
- **Tuition**: $100,000 USD
- **Capacity**: 1,000 students each
- **Locations**: 
  - Dubai (Emirates Hills area)
  - Abu Dhabi (Saadiyat Island)
- **Positioning**: Ultra-premium, world-class facilities, global elite

### ⭐ Standard Alpha Schools (20)
- **Tuition**: $50,000 USD
- **Capacity**: 1,000 students each
- **Distribution**: 12 in Dubai, 8 in Abu Dhabi
- **Strategy**: Optimized placement to minimize distance to top 15% of schools by tuition
- **Target Market**: Premium international education segment

### 🎓 JV Schools (100)
- **Tuition**: $25,000 USD
- **Capacity**: 1,000 students each
- **Distribution**: 65 in Dubai, 35 in Abu Dhabi
- **Strategy**: Placed according to existing mid-tier private school distribution patterns
- **Target Market**: Upper-middle class families seeking quality education

## 📊 Market Analysis

### Dubai
- **77 schools total** (1 Flagship + 12 Alpha + 64 JV)
- Alpha schools target top 15% (32 schools, $24,612+ USD tuition)
- Market size: 50,748 students in target segment
- Positioning: +103% more expensive than target market average

### Abu Dhabi
- **45 schools total** (1 Flagship + 8 Alpha + 36 JV)
- Alpha schools target top 15% (17 schools, $14,278+ USD tuition)
- Market size: 20,297 students in target segment
- Positioning: +250% more expensive than target market average

## 🗺️ Interactive Features

- **Toggle Layers**: Show/hide each school tier independently
- **Detailed Popups**: Click any school for comprehensive information
- **Color-Coded Markers**: 
  - 🟡 Gold = Flagship Alpha
  - 🟣 Purple = Standard Alpha
  - 🟢 Green = JV Schools
- **Network Statistics**: Real-time overview in side panel

## 🚀 Viewing the Map

### Option 1: GitHub Pages
Simply visit the deployed GitHub Pages URL (after enabling in repository settings)

### Option 2: Local Hosting
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Then open: http://localhost:8000
```

### Option 3: Direct File
Open `index.html` directly in your web browser (some features may be limited)

## 📁 Files

- `index.html` - Main map interface
- `all_schools.json` - Complete school network data (122 schools)
- `README.md` - This file

## 🛠️ Technical Details

### Technologies Used
- **Leaflet.js** - Interactive mapping library
- **OpenStreetMap** - Base map tiles
- **Vanilla JavaScript** - No framework dependencies
- **Responsive Design** - Works on desktop and mobile

### Data Structure
Each school includes:
- Name and location (lat/lon)
- School tier and city
- Tuition and enrollment capacity
- For Alpha schools: cluster analysis data (target market size, tuition ranges, nearest competitors)
- For JV schools: placement rationale

### Optimization Methodology
- **Flagship Schools**: Strategic placement in wealthiest districts
- **Alpha Schools**: K-means clustering weighted by tuition and enrollment to minimize distance to top 15% of schools
- **JV Schools**: K-means clustering based on existing mid-tier private school distribution ($3k-$20k USD range)

## 📈 Strategic Insights

### Revenue Breakdown
| Tier | Schools | Revenue | % of Total |
|------|---------|---------|------------|
| Flagship | 2 | $200M | 5.4% |
| Alpha | 20 | $1,000M | 27.0% |
| JV | 100 | $2,500M | 67.6% |

### Geographic Distribution
| City | Flagship | Alpha | JV | Total |
|------|----------|-------|-----|-------|
| Dubai | 1 | 12 | 64 | 77 |
| Abu Dhabi | 1 | 8 | 36 | 45 |

### Market Positioning
- **Flagship**: Creating new ultra-premium tier (no direct competitors)
- **Alpha**: Premium positioning, 2-3x more expensive than target market
- **JV**: Competitive pricing in established mid-tier segment

## 📝 Data Sources

- Dubai Private Schools dataset (226 schools)
- ADEK Abu Dhabi Schools dataset (195 schools)
- Fuzzy-matched enrollment data
- Currency conversion: AED × 0.27 = USD

## 🔄 Updates & Maintenance

This map represents a strategic analysis as of November 2025. For updates or questions, please open an issue in the repository.

## 📄 License

This project is for strategic planning and analysis purposes.

---

**Created**: November 2025  
**Analysis Type**: Strategic Market Positioning  
**Geographic Focus**: United Arab Emirates (Dubai & Abu Dhabi)
