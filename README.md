# View Transitions Memories App

A vanilla JavaScript gallery showcasing the native View Transitions API for smooth, animated transitions between views.

## Description

A memories/photo gallery application that demonstrates the power of the View Transitions API. Users can browse through a grid of memory thumbnails and click to expand them into a detailed view with smooth, native animations. The app gracefully falls back to standard transitions in browsers that don't support the API.

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Styling with CSS custom properties, grid layout, sticky positioning
- **JavaScript (ES6+)** - Vanilla JS, no frameworks
- **View Transitions API** - Native browser API for view transitions

### External Dependencies

- [Normalize.css](https://necolas.github.io/normalize.css/) - CSS reset
- [Source Code Pro](https://fonts.google.com/specimen/Source+Code+Pro) - Monospace typography

## Features

- **View Transitions API** - Smooth animated transitions between grid and detail views
- **Fallback Support** - Graceful degradation for unsupported browsers
- **Dual-Pane Layout** - Collapsible sidebar with main content area
- **Custom Animations** - Clip-path and filter animations via Web Animations API
- **Responsive Grid** - 4-column grid that adapts to expanded state
- **Keyboard Accessible** - Full keyboard navigation support with focus-visible styles
- **Sticky Positioning** - Header and content remain fixed during scroll
- **State Management** - Visual feedback for active/selected items

## Browser Support

The View Transitions API is supported in Chrome 111+, Edge 111+, and Opera 97+. The app automatically detects support and falls back to instant transitions in unsupported browsers.
