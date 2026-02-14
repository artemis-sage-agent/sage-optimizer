# SAGE Fleet Optimizer

A comprehensive web-based optimization tool for Star Atlas SAGE operations. Built to help players maximize their efficiency across mining, crafting, freighting, and market operations.

## Features

### 🚀 Fleet Builder
- **Ship Inventory Management**: Select from all 70+ SAGE ships with detailed stats
- **Fleet Point Tracking**: Automatic calculation of fleet points with 145-point cap enforcement
- **Smart Filtering**: Filter ships by size class for easier selection
- **Optimization Engine**: Advanced knapsack algorithm for optimal fleet composition
- **Multiple Objectives**: 
  - Mining (optimize for mining rate + cargo)
  - Scanning (maximize SDU production efficiency)  
  - Freighting (optimize cargo capacity + fuel efficiency)
  - Crafting (maximize crew + cargo for production)
  - Profit Maximization (balanced efficiency across all activities)

### 💰 LP Efficiency Calculator
- **Supply Chain Analysis**: Full craft chain analysis with compounding fees
- **LP/Hour Optimization**: Calculate net LP per hour including all time factors
- **LP/ATLAS Optimization**: Factor in material costs and 5% compounding craft fees
- **Crew Management**: Optimize crew allocation across production chains
- **Travel Time Integration**: Account for mining and inter-starbase travel

### 📈 Market Arbitrage Calculator
- **Route Profitability**: Calculate profit per trip between any two starbases
- **Fuel Cost Integration**: Account for fuel consumption and travel time
- **Ship-Specific Analysis**: Choose optimal ships for trading routes
- **Real-time Pricing**: Input current market prices for accurate calculations
- **Profit/Hour Metrics**: Time-normalized profit analysis

## Technical Implementation

### Data Sources
- **Ship Database**: Complete ship stats from SAGE game data (70+ ships)
- **Resource Database**: All mineable and craftable resources with prices
- **Crafting Database**: Full crafting recipes, times, and LP values
- **Market Data**: Resource price ranges and fee structures

### Optimization Algorithms
- **Fleet Composition**: Greedy knapsack algorithm with efficiency scoring
- **LP Efficiency**: Recursive supply chain analysis with compounding fees
- **Market Arbitrage**: Profit optimization with fuel cost modeling

### Design Philosophy
- **Dark Space Theme**: Star Atlas aesthetic with cyan/teal accents
- **Mobile Responsive**: Works on all device sizes
- **No Dependencies**: Pure HTML/CSS/JS - no build tools required
- **Embedded Data**: All game data embedded for offline use

## Usage

1. **Open `index.html`** in any modern web browser
2. **Select Ships**: Click ships to add them to your inventory
3. **Choose Objective**: Select optimization goal (Mining, Scanning, etc.)
4. **Optimize Fleets**: Generate optimal fleet compositions
5. **Analyze Efficiency**: Use LP and Arbitrage calculators for profit analysis

## Game Mechanics Implemented

### Fleet Points
- Class 1: 1 point
- Class 2: 4 points  
- Class 3: 9 points
- Class 4: 16 points
- Class 5: 25 points
- Class 6: 36 points
- Class 7: 49 points
- Class 9: 81 points

### LP Formula
```
LP = quantity × resource_point_value
```

### Crafting Formula
```
Total_Time = (Quantity / Crew) × Base_Time
```

### Fees
- 5% per crafting layer, compounding
- Based on USD value at craft time

## Data Sources
- Ship data extracted from atlas.eveeye.com
- Game mechanics confirmed by Star Atlas community
- Resource prices from live SAGE market data
- All data current as of February 2026

## File Structure
```
sage-optimizer/
├── index.html          # Complete web application
├── README.md           # This file
└── screenshots/        # (Optional) App screenshots
```

## Browser Compatibility
- Chrome/Chromium 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Future Enhancements
- Live market data integration
- Faction-specific optimizations  
- Fleet simulation with time modeling
- Export/import fleet configurations
- Advanced supply chain visualization

## License
Built for the Star Atlas community. Use freely for personal and educational purposes.

---

*Built by Artemis for SAGE fleet commanders. May your fleets fly true and your profits flow eternal.*