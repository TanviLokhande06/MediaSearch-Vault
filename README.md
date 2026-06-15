# MediaSearch Vault

MediaSearch Vault is a React + Vite application for discovering and saving media content from multiple API sources. Users can search for photos, videos, and GIFs, browse results in a responsive grid, and build a personal collection that persists in local storage.

## Features

- Search media by keyword across photos, videos, and GIFs
- Seamless tabbed browsing for `photos`, `videos`, and `gif`
- Save items to a personal collection
- Remove individual items or clear the entire collection
- Collection state persisted in local storage
- Toast notifications for save/remove actions

## Tech Stack

- React 18
- Vite
- Redux Toolkit
- React Router DOM
- Axios
- Tailwind CSS
- React Toastify

## Project Structure

- `src/App.jsx` - main app layout and routing
- `src/pages/HomePage.jsx` - search interface and result display
- `src/pages/CollectionPage.jsx` - saved collection view
- `src/components/SearchBar.jsx` - search input form
- `src/components/Tabs.jsx` - media category tabs
- `src/components/ResultGrid.jsx` - media fetch and result rendering
- `src/components/ResultCard.jsx` - individual media card with save action
- `src/components/CollectionCard.jsx` - saved media card with remove action
- `src/redux/store.js` - Redux store setup
- `src/redux/features/searchSlice.js` - search state management
- `src/redux/features/collectionSlice.js` - collection state management
- `src/api/mediaApi.js` - external media API requests

## Setup

1. Clone the repository
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root with your API keys:

```env
VITE_UNSPLASH_KEY=your_unsplash_api_key
VITE_PEXELS_KEY=your_pexels_api_key
VITE_TENOR_KEY=your_tenor_api_key
```

4. Start the development server:

```bash
npm run dev
```

5. Open the local URL shown in your terminal.

## Usage

- Enter a search term in the input field and click `Search`
- Switch between `photos`, `videos`, and `gif` tabs
- Click `Save` on any result to add it to your collection
- Visit the `Collection` page to review, remove, or clear saved items

## Notes

- The collection uses browser local storage so saved items remain after refresh
- API quotas, keys, and rate limits are managed by the external services
- Ensure valid API keys are set before using the app

## License

This project is available under the MIT License.
