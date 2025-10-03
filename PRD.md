# Exercise 3: Weather Dashboard

## Overview
Build a weather dashboard that fetches data from a free weather API and displays it in an attractive, interactive interface. This exercise focuses on API integration, data visualization, and error handling.

## Learning Objectives
- Practice API integration and HTTP requests
- Handle asynchronous JavaScript (Promises/async-await)
- Implement error handling and loading states
- Create data visualization components
- Work with JSON data manipulation

## Requirements

### Core Features
1. **Current Weather Display**
   - Location search functionality
   - Current temperature, humidity, wind speed
   - Weather condition with icon
   - "Feels like" temperature

2. **Forecast Section**
   - 5-day weather forecast
   - Daily high/low temperatures
   - Weather conditions for each day
   - Hourly forecast for today (bonus)

3. **Interactive Elements**
   - Location search with autocomplete
   - Temperature unit toggle (Celsius/Fahrenheit)
   - Refresh button for current data
   - Save favorite locations

4. **Visual Design**
   - Weather-appropriate color schemes
   - Animated weather icons
   - Responsive grid layout
   - Loading animations

### Technical Requirements
- Use OpenWeatherMap API (free tier)
- Implement proper error handling
- Show loading states during API calls
- Cache API responses (localStorage)
- Handle network failures gracefully
- No external UI frameworks

## Setup Instructions
```bash
mkdir weather-dashboard
cd weather-dashboard
touch index.html style.css script.js
```

## API Setup
1. Sign up for free API key at openweathermap.org
2. Use these endpoints:
   - Current weather: `https://api.openweathermap.org/data/2.5/weather`
   - 5-day forecast: `https://api.openweathermap.org/data/2.5/forecast`

## Starter Files Structure
```
weather-dashboard/
├── index.html
├── style.css
├── script.js
├── assets/
│   └── icons/
└── README.md
```

## Implementation Tips
1. Create a WeatherAPI class to handle all API calls
2. Implement debouncing for search input
3. Use CSS custom properties for theming
4. Add skeleton loading states
5. Implement offline detection
6. Cache frequently accessed data

## Sample API Response Handling
```javascript
async function fetchWeatherData(city) {
  try {
    const response = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}&units=metric`
    );
    if (!response.ok) throw new Error('City not found');
    return await response.json();
  } catch (error) {
    throw new Error('Failed to fetch weather data');
  }
}
```

## Success Criteria
- [ ] Weather data displays correctly
- [ ] Search functionality works
- [ ] Error handling is implemented
- [ ] Loading states are shown
- [ ] Responsive design works
- [ ] API key is properly secured

## Estimated Time
3-4 hours

## Difficulty Level
Intermediate to Advanced

## Cursor Features to Practice
- API integration assistance
- Error handling suggestions
- Async/await code generation
- Data manipulation help
- Debugging network requests