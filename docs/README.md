# GitHub Innovation Graph - Interactive Visualizations

This directory contains interactive web-based visualizations for exploring the GitHub Innovation Graph data.

## Visualizations

### 1. Country Interactions Explorer
**File:** `country-interactions.html`

An interactive chord diagram that visualizes collaboration patterns between countries on GitHub.

**Features:**
- Interactive chord diagram showing cross-border collaboration flows
- Time period selector (Q1 2020 - Q2 2025)
- Adjustable filters for top N countries
- Minimum interaction threshold slider
- Real-time statistics dashboard
- Hover tooltips with detailed information

**Use Cases:**
- Understand which countries collaborate most frequently
- Track how collaboration patterns change over time
- Identify emerging or declining collaboration relationships
- Analyze geographic distribution of open source contributions

### 2. Languages by Country Explorer
**File:** `country-languages.html`

An interactive dashboard showing programming language usage patterns across countries and time periods.

**Features:**
- Top languages bar chart for selected country/period
- Language trends timeline showing evolution over time
- Multi-country comparison mode
- Language type filtering (programming, markup, data, prose)
- Growth statistics vs. previous quarter
- Interactive tooltips and legends

**Use Cases:**
- Track programming language adoption in different countries
- Compare language preferences across regions
- Identify language trends over time
- Analyze the rise and fall of specific technologies

### 3. Index Page
**File:** `index.html`

A landing page providing access to both visualizations with overview information and usage instructions.

## How to Use

### Local Viewing

1. **Simple HTTP Server (Recommended)**
   ```bash
   # From the repository root
   cd innovationgraph
   python3 -m http.server 8000

   # Open in browser:
   # http://localhost:8000/docs/
   ```

2. **Using Node.js http-server**
   ```bash
   npx http-server innovationgraph -p 8000

   # Open in browser:
   # http://localhost:8000/docs/
   ```

3. **Direct File Opening**
   - Some browsers may restrict file:// access to CSV data due to CORS policies
   - Using a local HTTP server is recommended for best results

### GitHub Pages Deployment

To deploy these visualizations on GitHub Pages:

1. Enable GitHub Pages in repository settings
2. Set source to the `docs` folder
3. Access at: `https://[username].github.io/innovationgraph/`

## Data Sources

The visualizations load data from the following CSV files in the `../data/` directory:

- **economy_collaborators.csv** - Country-to-country collaboration data
  - Fields: weight, source, destination, year, quarter
  - 70,000+ records of cross-border collaborations

- **languages.csv** - Programming language usage by country
  - Fields: num_pushers, language, language_type, iso2_code, year, quarter
  - 150,000+ records of language usage statistics

## Technology Stack

- **D3.js v7** - Data visualization library
- **Vanilla JavaScript** - No framework dependencies
- **HTML5 & CSS3** - Modern web standards
- **Responsive Design** - Optimized for desktop viewing

## Browser Compatibility

Recommended browsers:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Performance Notes

- Large datasets may take a few seconds to load
- Filtering and interactions are optimized for real-time updates
- Chord diagrams are limited to top 30 countries for performance
- Timeline charts show up to 5 languages simultaneously

## Customization

### Modifying Visualizations

To customize the visualizations, edit the corresponding HTML files:

1. **Color Schemes**: Modify D3 color scales (e.g., `d3.schemeSet3`, `d3.schemeCategory10`)
2. **Chart Dimensions**: Adjust width/height variables in the JavaScript
3. **Default Filters**: Change default values in control initialization
4. **Data Thresholds**: Modify filtering logic in update functions

### Example: Change Color Scheme

```javascript
// In country-interactions.html, find:
const color = d3.scaleOrdinal()
    .domain(countries)
    .range(d3.schemeSet3);

// Replace with:
const color = d3.scaleOrdinal()
    .domain(countries)
    .range(d3.schemeTableau10);
```

## Troubleshooting

### Data Not Loading

**Problem**: Charts show "loading" but never display data

**Solutions**:
1. Ensure you're using an HTTP server (not file://)
2. Check browser console for CORS errors
3. Verify CSV files exist in `../data/` relative to HTML files
4. Check file paths in the JavaScript code

### Slow Performance

**Problem**: Visualizations are slow or unresponsive

**Solutions**:
1. Reduce the number of countries/languages displayed
2. Increase minimum interaction threshold
3. Filter to specific time periods
4. Close other browser tabs to free memory

### Charts Not Displaying Correctly

**Problem**: Charts appear broken or incorrectly rendered

**Solutions**:
1. Ensure JavaScript is enabled in browser
2. Clear browser cache and reload
3. Check browser console for errors
4. Verify D3.js CDN is accessible

## Data Privacy & Methodology

- Developer locations determined by IP address geolocation
- Only public repository activity included
- Minimum threshold of 100 unique developers per metric/quarter
- Bot and spam accounts filtered out
- VPN usage may affect geographic attribution

For detailed methodology, see the main [datasheet.md](datasheet.md).

## Future Enhancements

Potential features for future versions:
- [ ] Export visualizations as PNG/SVG
- [ ] Downloadable filtered datasets
- [ ] Time-series animation/playback
- [ ] Network graph view for collaborations
- [ ] Mobile-responsive layouts
- [ ] Bookmark/share specific views
- [ ] Dark mode support
- [ ] Accessibility improvements (ARIA labels, keyboard navigation)

## Contributing

To contribute improvements to these visualizations:

1. Test changes locally using an HTTP server
2. Ensure visualizations work with latest data
3. Verify browser compatibility
4. Update this README with any new features
5. Submit a pull request with clear description

## License

These visualizations are part of the GitHub Innovation Graph project.
See [../LICENSE.md](../LICENSE.md) for license information.

## Support

For issues or questions:
- Open an issue in the GitHub repository
- Check the main [README.md](../README.md) for project information
- Review the [datasheet.md](datasheet.md) for data methodology

---

**Last Updated:** January 2026
**Data Version:** Q2 2025
