# Changelog

All notable changes to the UK Budget Visualiser will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-01-06

### Added
- Initial release of UK Budget Visualiser
- Interactive Sankey diagram visualization using Plotly.js
- Real-time budget modeling with editable income and spending items
- LocalStorage persistence for user modifications
- Input validation (prevents negative values, caps at 9,999bn)
- Professional number formatting with commas and decimals
- "Reset to OBR Defaults" button to restore official figures
- Comprehensive accessibility features:
  - ARIA labels for all interactive elements
  - Keyboard navigation support
  - Screen reader compatibility
- SEO optimization with meta tags and Open Graph support
- Responsive mobile-first design
- Footer with data source attribution and timestamps
- Support for adding/removing custom budget items

### Data
- Updated to OBR November 2025 Economic and Fiscal Outlook
- FY 2025-26 revenue: £1,324bn
- FY 2025-26 spending: £1,268bn
- 8 income categories + 9 spending categories
- All figures sourced from official OBR forecasts (26 Nov 2025)

### Technical
- Single-file HTML application (no build process required)
- 100% client-side (no server dependencies)
- Plotly.js v2.27.0 for visualizations
- Vanilla JavaScript (ES6+)
- CSS Grid and Flexbox layouts
- No tracking or external data collection

---

## Future Enhancements (Planned)

### [1.1.0] - TBD
- Export custom scenarios to PDF/PNG
- Share scenarios via URL parameters
- Print-friendly stylesheet

### [1.2.0] - TBD
- Historical comparison mode (view past budgets)
- Multi-year forecast view
- Comparison with other countries' budgets

### [1.3.0] - TBD
- Dark mode support
- Customizable color schemes
- Additional chart types (pie, bar, treemap)

---

## Maintenance Notes

### Data Update Schedule
- Budget data should be updated when OBR publishes new forecasts (typically March and November)
- Monitor [OBR Publications](https://obr.uk/download/publications/) for new releases
- Update process takes approximately 30 minutes

### Browser Compatibility
- Tested on Chrome 120+, Firefox 120+, Safari 17+
- Mobile tested on iOS 17+ and Android 13+

---

[1.0.0]: https://github.com/yourusername/uk-budget-visualiser/releases/tag/v1.0.0
