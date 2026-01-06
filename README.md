# UK Budget Visualiser 2025-26

An interactive web application for visualizing and modelling the UK Government's budget for the fiscal year 2025-26, based on the **Office for Budget Responsibility (OBR) November 2025 Economic and Fiscal Outlook**.

![Budget Visualiser Screenshot](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![Data Source](https://img.shields.io/badge/Data-OBR%20Nov%202025-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 🌟 Features

- **📊 Interactive Sankey Diagram**: Visual flow from revenue sources through government budget to spending priorities
- **💰 Real-Time Budget Modeling**: Modify tax and spending figures to explore "what-if" scenarios
- **💾 Automatic Persistence**: Your modifications are saved automatically in browser localStorage
- **🔄 Reset Functionality**: One-click restore to official OBR November 2025 figures
- **♿ Fully Accessible**: ARIA labels, keyboard navigation, and screen reader support
- **📱 Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **✨ Professional Formatting**: Currency values displayed with commas and proper decimal places

## 📈 Data Source

All default budget figures are sourced from:
- **OBR Economic and Fiscal Outlook - November 2025** (Published: 26 November 2025)
- [View Official OBR Report](https://obr.uk/efo/economic-and-fiscal-outlook-november-2025/)
- [HM Treasury Budget Documents](https://www.gov.uk/government/organisations/hm-treasury)

### FY 2025-26 Summary

| Category | Amount (£bn) |
|----------|-------------|
| **Total Revenue** | £1,324 |
| **Total Spending** | £1,268 |
| **Fiscal Balance** | £56 surplus (default data) |

*Note: The actual OBR forecast projects borrowing of £138bn for 2025-26, reducing from £150bn in 2024-25.*

## 🚀 Quick Start

### Option 1: Open Locally
1. Download `budget_visualiser.html`
2. Double-click to open in your web browser
3. Start exploring and modifying the budget!

### Option 2: Deploy to Web Server
Upload `budget_visualiser.html` to any web server - no backend required! This is a 100% client-side application.

### Option 3: GitHub Pages
1. Fork this repository
2. Enable GitHub Pages in Settings > Pages
3. Set source to main branch
4. Access at `https://yourusername.github.io/repository-name/budget_visualiser.html`

## 📖 How to Use

### Viewing the Budget
- The **Sankey diagram** shows money flowing from income sources (left) through the UK Government Budget (center) to spending categories (right)
- **Hover over** any flow or node to see exact figures
- The **summary bar** at the top shows total income, spending, and the fiscal balance

### Modifying the Budget
1. **Edit values** by clicking on the number fields in the left panel
2. **Add new items** using the "+ Add Income Policy" or "+ Add Spending Item" buttons
3. **Remove items** by clicking the × button next to any budget line
4. Watch the diagram update in real-time!

### Saving and Resetting
- **Auto-save**: All your changes are automatically saved to your browser
- **Persistence**: Your custom budget will be there when you return
- **Reset**: Click "🔄 Reset to OBR Defaults" to restore official figures

## 🔧 Technical Details

### Technology Stack
- **Frontend**: Pure HTML5, CSS3, and vanilla JavaScript
- **Visualization**: Plotly.js for Sankey diagrams
- **Storage**: Browser localStorage API
- **No dependencies** required except Plotly CDN

### Browser Support
- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### File Structure
```
.
├── budget_visualiser.html    # Main application (single file)
├── README.md                  # This file
├── LICENSE                    # MIT License
└── CHANGELOG.md              # Version history
```

## 🎯 Use Cases

- **Policy Research**: Model the impact of different tax and spending policies
- **Education**: Teaching tool for economics and public finance courses
- **Journalism**: Create custom budget scenarios for news reporting
- **Public Engagement**: Help citizens understand government finances
- **Academic Research**: Explore fiscal policy trade-offs

## 📊 Default Budget Breakdown

### Revenue Sources (£bn)
- Income Tax: £330.7
- VAT: £180.7
- National Insurance: £205.2
- Corporation Tax: £104.0
- Council Tax: £48.0
- Business Rates: £29.0
- Fuel Duties: £24.0
- Other Revenue: £402.0

### Spending Priorities (£bn)
- Welfare & Pensions: £334.0
- Health (NHS): £250.0
- Education: £122.0
- Debt Interest: £115.0
- Defence: £65.0
- Transport: £42.0
- Public Order: £46.0
- Housing & Environment: £36.0
- Other Spending: £258.0

## 🔒 Privacy & Data

- **No tracking**: This application does not collect any user data
- **Local storage only**: All modifications stay in your browser
- **No server communication**: Runs 100% offline once loaded
- **No cookies**: localStorage only, no tracking cookies

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

### Suggesting Improvements
- Open an issue describing your suggestion
- Include use cases and benefits
- Reference official data sources if proposing data updates

### Updating Budget Data
When new OBR forecasts are published:
1. Update the data arrays in the JavaScript section
2. Update the `<p class="subtitle">` with the new OBR report date
3. Update the footer timestamp
4. Update this README with new figures
5. Add entry to CHANGELOG.md

## 📝 License

MIT License - see [LICENSE](LICENSE) file for details.

## 📚 Additional Resources

- [Office for Budget Responsibility](https://obr.uk/)
- [HM Treasury](https://www.gov.uk/government/organisations/hm-treasury)
- [UK Parliament Budget Analysis](https://www.parliament.uk/business/publications/research/budget-2025/)
- [Institute for Fiscal Studies](https://ifs.org.uk/)

## 🙏 Acknowledgments

- Data sourced from the Office for Budget Responsibility
- Visualization powered by [Plotly.js](https://plotly.com/javascript/)
- Inspired by the need for accessible budget transparency

## 📧 Contact

For questions, feedback, or collaboration opportunities, please open an issue in this repository.

---

**Last Updated**: 6 January 2026  
**Data Version**: OBR November 2025 Economic and Fiscal Outlook  
**Application Version**: 1.0.0
