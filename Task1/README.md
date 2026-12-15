# TASK 1 - Weather Application

## Overview of the complete task

Build a Weather Application using only HTML, CSS and JavaScript.

A weather application provides real-time information about weather conditions in different locations. It helps users understand current temperature, humidity, wind speed and other weather-related information.

Your task is to build a weather application that fetches real-time weather data using a Weather API and displays it in a clean, user-friendly interface.

The purpose of this project is to strengthen your understanding of JavaScript, DOM manipulation, API integration, asynchronous programming and responsive web design through a real-world frontend application.

---

## Features

### Level 1 - Core Weather Application

#### Search Weather by City

Users should be able to:

- Enter a city name in a search bar.
- Search for weather information of any valid city.
- View the weather details of the searched location.
- Search for multiple cities without refreshing the page.

Example:

```text
Search: Patna

Location: Patna, India
Temperature: 28°C
Condition: Clear Sky
```

---

#### Display Weather Information

Display the following weather details:

- City Name and Country
- Current Temperature
- Weather Conditions (Sunny, Cloudy, Rainy, etc.)
- Humidity
- Wind Speed

You can also display weather icons according to the current weather conditions.

---

#### Weather API Integration

Fetch real-time weather data using a Weather API.

You can use any of the following APIs:

- [OpenWeatherMap API](https://openweathermap.org/api)
- [WeatherAPI](https://www.weatherapi.com/)
- [Open-Meteo API](https://open-meteo.com/)

Your application should:

- Send API requests using JavaScript.
- Process the API response.
- Extract the required weather information.
- Dynamically update the UI with the fetched data.

---

#### Error Handling

Handle different situations gracefully:

- Invalid city names.
- Empty search input.
- Network or internet connection errors.
- API request failures.
- API errors or unavailable weather data.

Display appropriate error messages instead of leaving the application blank.

Example:

```text
Search: InvalidCity123

Output: City not found. Please try again.
```

---

### Level 2 - Advanced Features

#### Responsive User Interface

Create a clean and attractive interface that works smoothly across different screen sizes.

Your application should:

- Work on desktop, tablet and mobile devices.
- Have an intuitive search interface.
- Display weather information in an organized layout.
- Use appropriate colors, icons and typography.
- Provide loading indicators while fetching weather data.

---

#### Additional Features

- Display weather details for the user's current location using the Geolocation API.
- Show weather information for multiple cities.
- Display minimum and maximum temperatures.
- Show sunrise and sunset timings.
- Add a Celsius/Fahrenheit temperature toggle.
- Display the date and time of the weather information.

---

### Level 3 - Optional (For Practice & Exploration)

Implement any of the following:

- 5-Day Weather Forecast
- Hourly Weather Forecast
- Dynamic Backgrounds Based on Weather Conditions
- Recent Search History
- Favorite Cities
- Weather Alerts (if supported by the API)
- Dark Mode
- Animated Weather Icons
- Air Quality Index (AQI)
- Unit Conversion (km/h, mph, etc.)

---

## Sample Layout

Your application can include:

- An application heading.
- A search bar with a search button.
- A weather information card.
- Temperature and weather condition.
- Humidity and wind speed.
- Additional weather details.

You can explore weather applications like Google Weather or AccuWeather for design inspiration.

The layout and design are completely up to you.

## Feel free to enhance the design, features, usability and overall user experience.

---

## Tech Stack

### Allowed

- HTML
- CSS
- JavaScript
- Weather API (any one of your choice)

### Not Allowed

- React
- Vue
- Angular
- jQuery
- Bootstrap
- Tailwind CSS
- Any External JavaScript Library

---

## What You Will Learn

By building this project, you will get hands-on experience with:

- HTML Structure and Semantic Elements
- CSS Styling and Responsive Design
- DOM Manipulation
- Event Handling
- JavaScript Fetch API
- Asynchronous JavaScript (Promises and Async/Await)
- Working with REST APIs
- JSON Data Handling
- Error Handling
- Browser Geolocation API
- Dynamic UI Updates

## A Note on AI Usage

For this task, we strongly encourage you not to use AI tools for generating code. Spend time understanding the problem, reading documentation, experimenting with different approaches and debugging issues on your own.

Getting stuck, making mistakes and fixing bugs is an essential part of learning. The goal is not just to complete the project, but to understand how frontend applications interact with external APIs and display dynamic data.

Focus on building a reliable, responsive and maintainable application rather than simply adding features.

**Think. Experiment. Debug. Learn.**