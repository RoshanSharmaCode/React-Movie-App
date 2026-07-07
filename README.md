# 🎬 React Movie App

A modern movie search application built with React and powered by The Movie Database (TMDB) API. Users can search for movies, browse results, and save their favorite movies for quick access.

## 🚀 Features

- Search movies using TMDB API
- Display movie posters, titles, and release years
- Add movies to Favorites
- Remove movies from Favorites
- Favorites saved using Local Storage
- Responsive and clean UI
- Fast performance with Vite

## 🛠️ Built With

- React.js
- Vite
- JavaScript
- CSS
- React Context API
- TMDB API
 
## 📂 Project Structure

```
src/
├── components/
│   └── MovieCard.jsx
├── pages/
│   ├── Home.jsx
│   └── Favorites.jsx
├── context/
│   └── MovieContext.jsx
├── services/
│   └── api.js
├── css/
└── App.jsx
```

## ⚙️ Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/react-movie-app.git
```

2. Navigate to the project folder

```bash
cd react-movie-app
```

3. Install dependencies

```bash
npm install
```

4. Start the development server

```bash
npm run dev
```

## 🔑 API Setup

This project uses The Movie Database (TMDB) API.

1. Create an account on TMDB.
2. Generate an API Key.
3. Add your API key to the API configuration file.

Example:

```javascript
const API_KEY = "YOUR_API_KEY";
```

## 🙏 Acknowledgements

Movie data provided by The Movie Database (TMDB).
