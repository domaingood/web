# AgileTech - IT Solutions & Technology Template

A modern, responsive IT solutions and technology template built with Tailwind CSS and Webpack.

## Features

- 🎨 Built with Tailwind CSS
- ⚡ Webpack 5 build system
- 📱 Fully responsive design
- 🖼️ Image optimization
- 🎭 Multiple page layouts
- ♿ Improved accessibility
- 🔒 Security best practices
- ⌨️ Keyboard navigation support

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn

## Installation

1. Install dependencies:
```bash
npm install
```

## Development

Start the development server:
```bash
npm start
```

The site will be available at `http://localhost:9001`

## Production Build

Create an optimized production build:
```bash
npm run build
```

The built files will be in the `dist/` directory.

## Project Structure

```
ltr/
├── src/
│   ├── images/          # Image assets
│   ├── js/              # JavaScript files
│   ├── styles/          # SCSS/CSS files
│   ├── vendor/          # Third-party libraries
│   └── *.html           # HTML pages
├── dist/                # Production build output
├── package.json         # Project dependencies
├── webpack.config.js    # Webpack configuration
└── tailwind.config.js   # Tailwind CSS configuration
```

## Features & Improvements

### Recent Updates

- ✅ Removed circular dependencies
- ✅ Added jQuery safety checks
- ✅ Fixed hardcoded video URLs
- ✅ Implemented debounced scroll handlers
- ✅ Refactored carousel code for better maintainability
- ✅ Added keyboard navigation (Escape key closes popups)
- ✅ Added security attributes to external links
- ✅ Improved error handling for plugins

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

ISC
