# React Movie Search App

A modern React movie search application built with Vite, featuring real-time movie search, trending movies display, and search analytics powered by Appwrite.

## Features

- **Movie Search**: Search for movies using The Movie Database (TMDB) API with debounced input
- **Trending Movies**: Display top 5 trending movies based on search count
- **Search Analytics**: Track and store search counts using Appwrite database
- **Responsive Design**: Modern UI built with Tailwind CSS
- **Real-time Results**: Instant movie search with loading states

## Tech Stack

- **React 18.3.1** - UI library
- **Vite 6.0.5** - Build tool and dev server
- **Tailwind CSS 4.0.0** - Utility-first CSS framework
- **Appwrite 18.1.1** - Backend service for search analytics
- **react-use 17.6.0** - React hooks library (for debounce)
- **TMDB API** - Movie database API

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn package manager
- TMDB API key ([Get one here](https://www.themoviedb.org/settings/api))
- Appwrite account ([Sign up here](https://cloud.appwrite.io/))

### Installation

1. Clone the repository:
```bash
git clone https://github.com/synX13/react-movie.git
cd react-movie
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file in the root directory and add your environment variables:
```env
VITE_TMDB_API_KEY=your_tmdb_api_key
VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
VITE_APPWRITE_DATABASE_ID=your_appwrite_database_id
VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id
```

4. Start the development server:
```bash
npm run dev
```

5. Open your browser and navigate to `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint

## Project Structure

```
src/
├── components/
│   ├── MovieCard.jsx    # Movie display component
│   ├── Search.jsx       # Search input component
│   └── Spinner.jsx      # Loading spinner component
├── appwrite.js          # Appwrite database integration
├── App.jsx              # Main application component
├── App.css              # Application styles
├── index.css            # Global styles
└── main.jsx             # Application entry point
```

## How It Works

1. **Movie Search**: Users can search for movies using the search bar. The search term is debounced to prevent excessive API calls.

2. **Trending Movies**: The app fetches the top 5 most searched movies from the Appwrite database and displays them in a trending section.

3. **Search Analytics**: Each search query is tracked in Appwrite, incrementing the search count. This data is used to determine trending movies.

4. **API Integration**: The app uses TMDB API to fetch movie data including posters, titles, and other metadata.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `VITE_TMDB_API_KEY` | Your TMDB API key for accessing movie data |
| `VITE_APPWRITE_PROJECT_ID` | Your Appwrite project ID |
| `VITE_APPWRITE_DATABASE_ID` | Your Appwrite database ID |
| `VITE_APPWRITE_COLLECTION_ID` | Your Appwrite collection ID for storing search data |

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.