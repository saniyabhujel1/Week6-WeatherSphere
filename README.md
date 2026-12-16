# WeatherSphere – React Weather Application

WeatherSphere is a multi-page weather application developed using React. It allows users to check current weather information for different cities around the world using the OpenWeatherMap API. The application provides a simple interface, city selection, and additional pages for information and contact.

## Features

- **Current Weather:** Displays weather information using the OpenWeatherMap API.
- **City Dropdown:** Allows users to select different cities, including Kathmandu, Dhangadhi, Biratnagar, Sydney, Beijing, and Seoul.
- **Weather Details:** Displays temperature, humidity, and weather conditions.
- **Multiple Pages:** Includes Home, About, and Contact pages.
- **React Router:** Provides navigation between application pages.
- **Light and Dark Mode:** Allows users to switch between light and dark themes.
- **Local Storage:** Saves the selected theme preference in the browser.
- **Responsive Design:** Provides a user-friendly interface across different screen sizes.

## Technologies Used

- React.js
- JavaScript
- HTML5
- CSS3
- React Router DOM
- OpenWeatherMap API
- Firebase Hosting
- Local Storage
- Vite

## Project Structure

```text
WeatherSphere/
│
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
│
├── .env
├── .gitignore
├── index.html
├── package.json
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/saniyabhujel1/Week6-WeatherSphere.git
```

### 2. Navigate to the Project Folder

```bash
cd WeatherSphere
```

### 3. Install Dependencies

```bash
npm install
```
### 4. Configure the API Key

Create a `.env` file in the root directory and add your OpenWeatherMap API key:

```env
VITE_OPENWEATHER_API_KEY=your_api_key_here

### 5. Run the Application

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## API Integration

WeatherSphere uses the OpenWeatherMap API to retrieve current weather information. When a user selects a city, the application requests weather data from the API and displays the returned information.

## Deployment

The application is deployed using Firebase Hosting.

## Conclusion

WeatherSphere demonstrates the development of a multi-page React application with API integration, reusable components, navigation, and user preference management. It provides an easy way to explore weather information for different cities through a simple and responsive interface.