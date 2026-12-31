# Waste Collection Tracker

An interactive web application that helps people in Bengaluru locate waste collection centres, explore the types of waste they accept, and check their operating status.

Developed as an Environmental Studies (EVS) project using HTML, CSS, and JavaScript, with **Leaflet.js** and **OpenStreetMap** for interactive mapping.

**Live Demo:** [Waste Collection Tracker](https://annemveeradeekshithreddy.github.io/waste-collection-system/)
## Screenshots

### Full Application View
![Waste Collection Tracker](screenshots/full-map.png)

### Search and Filter Functionality
![Search and Filters](screenshots/search-filter.png)

### Collection Centre Details
![Location Details](screenshots/location-details.png)

**GitHub Repository:** [View Source Code](https://github.com/AnnemVeeraDeekshithReddy/waste-collection-system)

## Features

- **Interactive Map:** Displays waste collection locations across Bengaluru with individual markers.
- **Search Functionality:** Find collection centres by name or area.
- **Waste Category Filters:** Filter centres by E-Waste, Plastic, Paper, Glass, Metal, Organic, Garden Waste, Textile, Batteries, Medical and Construction waste.
- **Open Now Filter:** Displays centres currently operating based on their stored schedules and local time.
- **Operating Status:** Calculates and displays open/closed status for each collection centre.
- **Automatic Status Refresh:** Updates displayed operating status every minute.
- **Operating Hours:** Displays opening and closing times and available operating days.
- **Interactive Location Cards:** Select a collection centre to zoom into its location on the map.
- **Google Maps Integration:** Provides links to Google Maps for directions.
- **Responsive Design:** Supports desktop and mobile screens.
- **Dynamic Map View:** Automatically adjusts the map to display filtered collection points.

## Project Structure

```text
waste-collection-system/
├── index.html   # Application structure
├── style.css    # Styling and responsive layout
├── script.js    # Map functionality and application logic
├── data.js      # Collection centre data
└── README.md    # Project documentation
```

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application functionality |
| Leaflet.js 1.9.4 | Interactive maps |
| OpenStreetMap | Map tiles and geographic data |
| Git & GitHub | Version control and source code hosting |
| GitHub Pages | Website deployment |

## Getting Started

No installation or build process is required.

1. Clone the repository:

```bash
git clone https://github.com/AnnemVeeraDeekshithReddy/waste-collection-system.git
```

2. Navigate to the project directory:

```bash
cd waste-collection-system
```

3. Open `index.html` in any modern web browser.

**Note:** An active internet connection is required to load the Leaflet library and OpenStreetMap tiles.

## Managing Collection Centre Data

All collection centre information is maintained in `data.js`.

Each collection point follows a structure similar to this:

```javascript
{
    id: 21,
    name: "Example Collection Centre",
    address: "Area, Bengaluru",
    lat: 12.9000,
    lng: 77.5800,
    types: ["Plastic", "Paper"],
    open: "09:00",
    close: "17:00",
    days: MON_SAT
}
```

**Additional Notes:**

- Opening and closing times use the 24-hour format.
- Days use `0 = Sunday` through `6 = Saturday`.
- Supported schedules include `ALL_DAYS`, `WEEKDAYS`, `MON_SAT`, or custom day lists.
- Coordinates can be obtained using Google Maps.
- An optional `mapsLink` field can be added for a custom directions URL.
- New waste categories can be added to the collection point data.

## Data Disclaimer

The collection centre coordinates and operating schedules included in this project are approximate sample data intended for demonstration purposes. They should not be treated as verified official information. Users should independently verify a centre's location and operating hours before visiting.

## Environmental Purpose

Proper waste segregation and disposal help reduce landfill waste, prevent environmental pollution, and promote recycling and composting.

This project aims to make responsible waste disposal more accessible by helping users identify suitable waste collection points based on their waste categories and operating schedules.

## Future Improvements

- Integration of verified waste collection centre data.
- User location detection to identify nearby collection centres.
- Route planning and distance calculation.
- Backend integration for managing collection centre information.
- User contributions and reporting of incorrect centre information.

## Author

**Annem Veera Deekshith Reddy**

Information Science and Engineering Student

[GitHub](https://github.com/AnnemVeeraDeekshithReddy) | [LinkedIn](https://www.linkedin.com/in/annem-veera-deekshith-reddy-9130b039a/)
