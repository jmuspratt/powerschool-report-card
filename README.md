# Vue.js Boilerplate

A simple Vue.js 3 application boilerplate built with Vite.

## Features

- Vue 3 with Composition API support
- Vite for fast development and building
- Simple component structure
- Basic styling included

## Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

### Development

Run the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Building

Build for production:
```bash
npm run build
```

### Preview

Preview the production build:
```bash
npm run preview
```

## Project Structure

```
.
├── index.html          # Entry HTML file
├── package.json        # Dependencies and scripts
├── vite.config.js      # Vite configuration
└── src/
    ├── main.js         # Application entry point
    ├── App.vue         # Main application component
    └── style.css       # Global styles
```

## Customization

- Modify `src/App.vue` to change the main component
- Add new components in the `src/` directory
- Update `src/style.css` for global styles
- Configure Vite settings in `vite.config.js`