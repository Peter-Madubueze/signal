# Signal

A crime mapping app for Nigeria.

Signal is a work-in-progress application for reporting and viewing crime incidents. This repository currently holds an early React frontend prototype.

## Project Status: Work in Progress (Early Prototype)

Signal is an early prototype. The running app is a React scaffold with a heading; mapping, reporting, and backend integration are still unfinished.

### Currently implemented

- A React frontend scaffold in `src/`, bootstrapped with Create React App
- A `CrimeReportForm` component (`src/CrimeReportForm.js`) with fields for crime type, description, latitude, and longitude, plus a submit handler that posts JSON

### Still incomplete

- The interactive map view is commented out in `src/App.js`. `leaflet` and `react-leaflet` are listed in `package.json`, but the map is not rendered.
- Backend API calls use the placeholder endpoint `YOUR_API_URL_HERE`. This repository does not include a backend service.
- `CrimeReportForm` is not mounted in `App.js`. Starting the app currently shows the heading **Signal - Crime Map in Nigeria**.
- The project still uses older Create React App 3.x dependencies (`react-scripts` `^3.0.1`).
- `src/App.test.js` still expects a "learn react" link from the Create React App starter, which is no longer in the UI.

## Roadmap

Planned milestones:

1. **Wire up the interactive map component** so incidents can be displayed on a map.
2. **Build and connect the backend incident API**, replacing the `YOUR_API_URL_HERE` placeholder.
3. **Upgrade React and the build tooling** from the current Create React App 3.x setup.
4. **Add validation and moderation** for submitted crime reports.

## Getting Started

### Prerequisites

- Node.js
- npm

### Install dependencies

From the project root:

```bash
npm install
```

### Available scripts

These scripts match `package.json`.

#### `npm start`

Runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in the browser. The page reloads when you make changes.

#### `npm test`

Launches the test runner in interactive watch mode.

#### `npm run build`

Builds the app for production to the `build` folder. The build is minified, and filenames include content hashes.

#### `npm run eject`

Copies Create React App configuration into the project. This is a one-way operation.

## Project structure

```
public/                 Static assets and the HTML template
src/App.js              Main application component
src/CrimeReportForm.js  Crime report form
src/index.js            React entry point
package.json            Dependencies and npm scripts
```

## License

This repository does not include a license file.
