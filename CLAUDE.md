# NGX Focus Point

## Project Overview
Angular library for handling focus points in images and videos. This library allows users to set and manage focus points on media elements.

## Project Structure
- **projects/ngx-focus-point/** - The main library source code
  - `src/lib/` - Library components and services
  - `src/public-api.ts` - Public API exports
- **src/** - Demo/development application
  - `app/ngx-focus-point/` - Demo implementation of the library
  - `stories/` - Storybook stories

## Key Components
- **NgxFocusPointComponent** - Main component for displaying media with focus point
- **NgxFocusPointSelectComponent** - Component for selecting/setting focus points
- **OnResizeService** - Service for handling resize events
- **PlatformService** - Service for platform detection

## Development Commands
```bash
# Start development server
npm start

# Build library
npm run build:ngx-focus-point:library

# Run tests
npm run test:ngx-focus-point:library

# Run Storybook
npm run story

# Lint library
npm run lint:ngx-focus-point:library

# Publish library (after building)
npm run publish:ngx-focus-point:library
```

## Technology Stack
- Angular 15
- TypeScript 4.8
- RxJS 7.5
- Storybook 7
- Jasmine/Karma for testing

## Important Notes
- The library is published under @believablecreations/ngx-focus-point
- Currently on version 15.0.1
- Uses Angular Package Format for library distribution