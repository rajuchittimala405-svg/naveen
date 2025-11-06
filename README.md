# FEDF-PS14 — Placement Interaction System (Demo)

A React + Vite application for managing placement interactions between students, employers, placement officers, and administrators.

## Features

- **Student View**: Browse jobs, apply to positions, and track application status
- **Employer View**: Post job listings, review applications, and manage job postings
- **Placement Officer View**: Monitor all applications and generate reports
- **Admin View**: Manage users and system data

## Tech Stack

- React 18
- Vite
- localStorage for data persistence (demo purposes)

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
rajuuu/
├── src/
│   ├── components/
│   │   ├── AdminView.jsx
│   │   ├── EmployerView.jsx
│   │   ├── OfficerView.jsx
│   │   ├── Sidebar.jsx
│   │   └── StudentView.jsx
│   ├── utils/
│   │   └── state.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Usage

1. Switch between different roles using the navigation buttons
2. Each role has specific capabilities:
   - **Student**: Apply to jobs and track applications
   - **Employer**: Post jobs and review applications
   - **Placement Officer**: View all applications and generate reports
   - **Admin**: Manage users and system data

## Data Persistence

The application uses `localStorage` to persist data. To reset the demo:
- Click the "Reset Demo" button in the navigation bar
- Or use the "Clear All Data" button in the Admin view

## Export/Import

- Export data as JSON using the "Export JSON" button in the sidebar
- Import previously exported data using the "Import JSON" button

## Notes

This is a frontend-only demo. For production use, you would need to:
- Replace localStorage with a backend API (REST/GraphQL)
- Implement proper authentication and authorization
- Add database persistence
- Implement proper error handling and validation

