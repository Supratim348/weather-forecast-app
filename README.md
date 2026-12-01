# Weather Forecast App

Search any city and instantly see its current temperature, humidity and wind speed, with an icon that matches the conditions. Built with vanilla HTML, CSS and JavaScript on the OpenWeatherMap API.

<!-- ![Weather App Screenshot](assets/screenshot.png) -->

<!-- **[Live Demo](<add-your-link-here>)** -->

## Features
- Weather lookup for any city worldwide
- Temperature (°C), humidity and wind speed
- Icon changes with conditions: Clear, Clouds, Rain, Drizzle, Mist, Snow
- Friendly error message for invalid cities
- Responsive card layout for desktop and mobile

## Tech Stack
HTML5 | CSS3 | JavaScript (async/await, Fetch API) | [OpenWeatherMap API](https://openweathermap.org/api)

## Quick Start
```bash
git clone https://github.com/Supratim348/weather-forecast-app.git
cd weather-forecast-app
```
1. Get a free API key from [OpenWeatherMap](https://home.openweathermap.org/api_keys).
2. In `script.js`, set `const apiKey = "YOUR_API_KEY";`
3. Open `index.html` in a browser (or use VS Code Live Server).

## How It Works
Clicking search calls `checkWeather()`, which requests the OpenWeatherMap current weather endpoint (`units=metric`). A 404 shows an error message; otherwise the page updates the city, temperature, humidity and wind speed, and picks the icon from `weather[0].main`.

## Project Structure
```
|-- index.html   # layout
|-- style.css    # styling
|-- script.js    # API call and UI logic
`-- assets/      # icons
```

## Roadmap
- [ ] Search with the Enter key
- [ ] 5-day forecast
- [ ] Geolocation-based default city
- [ ] Icons for more conditions (Thunderstorm, Haze, Fog)
- [ ] Hide the API key behind a backend

## Credits
Weather data by [OpenWeatherMap](https://openweathermap.org/).
