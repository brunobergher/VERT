# Technology Stack

This document provides a comprehensive overview of the technology stack used in VERT, a privacy-focused file conversion utility that runs entirely in your browser using WebAssembly.

## Core Technologies

### Frontend Framework

- **[SvelteKit](https://kit.svelte.dev/)** (v2.49.0) - Full-stack framework for building web applications
  - Using **[Svelte 5](https://svelte.dev/)** (v5.43.14) with the latest reactive paradigms
  - **[@sveltejs/adapter-static](https://kit.svelte.dev/docs/adapter-static)** (v3.0.10) - Static site generation for deployment
  - **[@sveltejs/vite-plugin-svelte](https://github.com/sveltejs/vite-plugin-svelte)** (v4.0.4) - Vite integration

### Language & Type Safety

- **[TypeScript](https://www.typescriptlang.org/)** (v5.9.3) - Static type checking with strict mode enabled
  - `moduleResolution: "bundler"` for modern module resolution
  - Full type safety across the codebase
- **[svelte-check](https://github.com/sveltejs/language-tools)** (v4.3.4) - Type checking for Svelte components

### Build Tool

- **[Vite](https://vitejs.dev/)** (v5.4.21) - Next-generation frontend build tool
  - Fast development server with HMR (Hot Module Replacement)
  - Optimized production builds with code splitting
  - ES module-based architecture with `target: "esnext"`
- **[vite-plugin-wasm](https://github.com/Menci/vite-plugin-wasm)** (v3.5.0) - WebAssembly support
- **[vite-plugin-top-level-await](https://github.com/Menci/vite-plugin-top-level-await)** (v1.6.0) - Top-level await support

## Styling & Design

### CSS Framework & Preprocessor

- **[TailwindCSS](https://tailwindcss.com/)** (v3.4.18) - Utility-first CSS framework
  - Custom color system with CSS variables for theming
  - Custom dark mode variant (`dynadark`) for dynamic theme switching
  - Extended design tokens for panels, buttons, and UI elements
- **[Sass](https://sass-lang.com/)** (v1.94.2) - CSS preprocessor using modern API
  - Global styles in [`src/lib/css/app.scss`](../src/lib/css/app.scss)
- **[PostCSS](https://postcss.org/)** with **[Autoprefixer](https://github.com/postcss/autoprefixer)** (v10.4.22)
- **[prettier-plugin-tailwindcss](https://github.com/tailwindlabs/prettier-plugin-tailwindcss)** (v0.6.14) - Automatic class sorting

### Typography

- **[@fontsource/azeret-mono](https://fontsource.org/)** (v5.2.11) - Monospace font
- **[@fontsource/lexend](https://fontsource.org/)** (v5.2.11) - Sans-serif font
- **[@fontsource/radio-canada-big](https://fontsource.org/)** (v5.2.7) - Display font
- **Host Grotesk** (custom fonts in [`src/lib/assets/font/`](../src/lib/assets/font/)) - Primary typeface

## WebAssembly & File Conversion

### Core Conversion Engines

- **[@ffmpeg/ffmpeg](https://github.com/ffmpegwasm/ffmpeg.wasm)** (v0.12.15) - Video and audio conversion
  - **[@ffmpeg/util](https://github.com/ffmpegwasm/ffmpeg.wasm)** (v0.12.2) - Utility functions
  - Multi-threaded support for better performance
  - Handles video transcoding in-browser
- **[@imagemagick/magick-wasm](https://github.com/dlemstra/magick-wasm)** (v0.0.37) - Image processing and conversion
  - Supports 250+ image formats
  - Advanced image manipulation capabilities
- **pandoc.wasm** - Document conversion (Markdown, HTML, PDF, etc.)
  - Custom worker implementation in [`src/lib/workers/pandoc.ts`](../src/lib/workers/pandoc.ts)
- **[vert-wasm](https://github.com/VERT-sh/vert-wasm)** (v0.0.2) - Custom WebAssembly conversion utilities

### WASM Runtime

- **[@bjorn3/browser_wasi_shim](https://github.com/bjorn3/browser_wasi_shim)** (v0.4.2) - WASI implementation for browsers
  - Enables running WASM binaries compiled for WASI in the browser

## UI Components & Libraries

### Icon System

- **[lucide-svelte](https://lucide.dev/)** (v0.554.0) - Beautiful, consistent icon set
  - Modern SVG icon library optimized for Svelte

### UI Enhancements

- **[overlayscrollbars](https://kingsora.github.io/OverlayScrollbars/)** (v2.12.0) - Custom scrollbars
  - **[overlayscrollbars-svelte](https://github.com/KingSora/OverlayScrollbars)** (v0.5.5) - Svelte wrapper
- **[@poppanator/sveltekit-svg](https://github.com/poppa/sveltekit-svg)** (v5.0.1) - SVG component generation
  - SVGO optimization for inline SVGs

### Utility Libraries

- **[clsx](https://github.com/lukeed/clsx)** (v2.1.1) - Conditional className construction
- **[sanitize-html](https://github.com/apostrophecms/sanitize-html)** (v2.17.0) - HTML sanitization for security

## File Handling & Processing

### Compression & Archiving

- **[client-zip](https://github.com/Touffy/client-zip)** (v2.5.0) - Create ZIP files in the browser
  - Streaming ZIP generation for large files
- **[fflate](https://github.com/101arrowz/fflate)** (v0.8.2) - Fast compression/decompression

### Metadata & Parsing

- **[music-metadata](https://github.com/Borewit/music-metadata-browser)** (v11.10.3) - Audio file metadata extraction
  - ID3, Vorbis, MP4, and other tag formats
- **[byte-data](https://github.com/rochars/byte-data)** (v19.0.1) - Binary data manipulation
- **[riff-file](https://github.com/rochars/riff-file)** (v1.0.3) - RIFF file format parsing

### Custom File Format Parsers

- **ANI Parser** - Windows animated cursor format ([`src/lib/util/parse/ani.ts`](../src/lib/util/parse/ani.ts))
- **ICNS Parser** - macOS icon format ([`src/lib/util/parse/icns/`](../src/lib/util/parse/icns/))

## Queue & Async Management

- **[p-queue](https://github.com/sindresorhus/p-queue)** (v9.0.1) - Promise queue with concurrency control
  - Manages conversion job queuing and execution

## Internationalization (i18n)

- **[@inlang/paraglide-js](https://inlang.com/m/gerre34r/library-inlang-paraglideJs)** (v2.5.0) - Type-safe i18n
  - Compile-time translations with zero runtime overhead
  - Multi-strategy language detection: localStorage → browser preference → base locale
  - Message files in [`messages/`](../messages/) directory
  - Supported languages: English, Spanish, French, German, Italian, Portuguese (BR), Japanese, Korean, Chinese (Simplified & Traditional), Indonesian, Turkish, Greek, Croatian, Bosnian

## Payment Integration

- **[@stripe/stripe-js](https://github.com/stripe/stripe-js)** (v8.5.2) - Stripe JavaScript SDK
- **[svelte-stripe](https://github.com/joshnuss/svelte-stripe)** (v1.4.0) - Svelte wrapper for Stripe Elements

## Code Quality & Development Tools

### Linting & Formatting

- **[ESLint](https://eslint.org/)** (v9.39.1) - JavaScript/TypeScript linting
  - **[eslint-plugin-svelte](https://github.com/sveltejs/eslint-plugin-svelte)** (v2.46.1) - Svelte-specific rules
  - **[typescript-eslint](https://typescript-eslint.io/)** (v8.47.0) - TypeScript linting
  - **[eslint-config-prettier](https://github.com/prettier/eslint-config-prettier)** (v10.1.8) - Disable conflicting rules
  - **[globals](https://github.com/sindresorhus/globals)** (v15.15.0) - Global variable definitions
- **[Prettier](https://prettier.io/)** (v3.6.2) - Code formatting
  - **[prettier-plugin-svelte](https://github.com/sveltejs/prettier-plugin-svelte)** (v3.4.0) - Svelte formatting
  - Consistent code style across the project

## Runtime & Package Management

- **[Bun](https://bun.sh/)** - Fast all-in-one JavaScript runtime and toolkit
  - Used for package management (`bun install`)
  - Development and production builds (`bun run`)
  - Significantly faster than npm/yarn/pnpm

## Deployment & Infrastructure

### Containerization

- **[Docker](https://www.docker.com/)** - Multi-stage build process
  - **Stage 1**: Build with `oven/bun` image
    - Installs dependencies
    - Compiles translations
    - Builds static assets
  - **Stage 2**: Serve with `nginx:stable-alpine`
    - Lightweight production image
    - Static file serving with optimized caching
- **[Docker Compose](https://docs.docker.com/compose/)** - Container orchestration
  - Configuration in [`docker-compose.yml`](../docker-compose.yml)

### Web Server

- **[Nginx](https://nginx.org/)** - High-performance web server
  - Custom configuration in [`nginx/default.conf`](../nginx/default.conf)
  - SSL configuration in [`nginx/default-ssl.conf`](../nginx/default-ssl.conf)
  - Static asset serving with proper caching headers
  - SPA routing support

### Environment Configuration

Environment variables with custom prefixes:
- `PUB_*` - Public variables (exposed to client)
- `PRI_*` - Private variables (server-only)

Key environment variables:
- `PUB_ENV` - Environment name (production/development)
- `PUB_HOSTNAME` - Application hostname
- `PUB_VERTD_URL` - Video conversion daemon URL
- `PUB_PLAUSIBLE_URL` - Analytics endpoint
- `PUB_STRIPE_KEY` - Stripe publishable key
- `PUB_DONATION_URL` - Donation link
- `PUB_DISABLE_ALL_EXTERNAL_REQUESTS` - Privacy mode flag
- `PUB_DISABLE_FAILURE_BLOCKS` - Error handling configuration

## Development Workflow

### Package Scripts

- `bun run dev` - Start development server with HMR
- `bun run build` - Compile translations and build for production
- `bun run preview` - Preview production build locally
- `bun run check` - Run type checking
- `bun run check:watch` - Type checking in watch mode
- `bun run format` - Format code with Prettier
- `bun run lint` - Lint and format check

### Version Control

- **Git** - Source control with commit hash injection
  - Build-time commit hash in [`vite.config.ts`](../vite.config.ts)
  - Supports both local Git and CI/CD environments (SOURCE_COMMIT)

## Architecture Patterns

### Client-Side Processing

- **Web Workers** - Offload heavy conversion tasks
  - ImageMagick worker: [`src/lib/workers/magick.ts`](../src/lib/workers/magick.ts)
  - Pandoc worker: [`src/lib/workers/pandoc.ts`](../src/lib/workers/pandoc.ts)
  - Prevents UI blocking during conversions

### State Management

- **Svelte 5 Runes** - Modern reactive state with `$state`, `$derived`, `$effect`
  - Store implementations in [`src/lib/store/`](../src/lib/store/)
  - Dialog provider: [`src/lib/store/DialogProvider.ts`](../src/lib/store/DialogProvider.ts)
  - Global state: [`src/lib/store/index.svelte.ts`](../src/lib/store/index.svelte.ts)

### Converter Architecture

Modular converter system in [`src/lib/converters/`](../src/lib/converters/):
- Base converter interface: [`converter.svelte.ts`](../src/lib/converters/converter.svelte.ts)
- FFmpeg converter: [`ffmpeg.svelte.ts`](../src/lib/converters/ffmpeg.svelte.ts)
- ImageMagick converters: [`magick.svelte.ts`](../src/lib/converters/magick.svelte.ts), [`magick-automated.ts`](../src/lib/converters/magick-automated.ts)
- Pandoc converter: [`pandoc.svelte.ts`](../src/lib/converters/pandoc.svelte.ts)
- Vertd converter: [`vertd.svelte.ts`](../src/lib/converters/vertd.svelte.ts)

### Routing

SvelteKit file-based routing:
- `/` - Home page with file upload ([`src/routes/+page.svelte`](../src/routes/+page.svelte))
- `/convert` - Conversion interface ([`src/routes/convert/+page.svelte`](../src/routes/convert/+page.svelte))
- `/about` - About page ([`src/routes/about/+page.svelte`](../src/routes/about/+page.svelte))
- `/settings` - Settings page ([`src/routes/settings/+page.svelte`](../src/routes/settings/+page.svelte))
- `/privacy` - Privacy policy ([`src/routes/privacy/+page.svelte`](../src/routes/privacy/+page.svelte))

## Progressive Web App (PWA)

- **Service Worker** - Offline support and caching
  - Implementation: [`static/sw.js`](../static/sw.js)
  - SW utilities: [`src/lib/util/sw.ts`](../src/lib/util/sw.ts)
- **Web App Manifest** - [`static/manifest.json`](../static/manifest.json)
  - Installable as desktop/mobile app

## Browser APIs

- **Web Workers API** - Background processing
- **WebAssembly** - Native-speed conversions
- **File System Access API** - File upload/download
- **Local Storage** - Settings and preferences
- **Drag and Drop API** - File upload UX

## Notable Features

- **Privacy-First**: All conversions happen client-side
- **No File Limits**: Process files of any size (browser memory permitting)
- **250+ Formats**: Extensive format support via FFmpeg, ImageMagick, and Pandoc
- **Dark Mode**: Dynamic theme switching with CSS variables
- **Responsive Design**: Mobile-first approach with TailwindCSS
- **Type-Safe**: Full TypeScript coverage with strict mode
- **Modern Standards**: ES modules, top-level await, and latest web APIs
- **Optimized Builds**: Code splitting, tree shaking, and minification
- **SEO Ready**: Static site generation with proper meta tags

## Performance Optimizations

- **Code Splitting** - Lazy-load converters on demand
- **WebAssembly** - Near-native performance for conversions
- **Multi-threading** - Web Workers for parallel processing
- **Streaming** - Process large files without loading entirely into memory
- **Optimized Dependencies** - Exclude FFmpeg from Vite's optimization
- **Lightweight Runtime** - Bun for faster builds and smaller bundles

## Security

- **AGPL-3.0 License** - Open source with copyleft requirements
- **HTML Sanitization** - Prevent XSS attacks
- **No Server Processing** - Files never leave the user's device
- **Trusted Dependencies** - Only `@parcel/watcher` and `@swc/core` marked as trusted
- **Content Security Policy** - Configured in Nginx

---

**Last Updated**: 2026-01-14  
**Project**: VERT - Privacy-focused file conversion utility  
**Repository**: [brunobergher/VERT](https://github.com/brunobergher/VERT)  
**Live Instance**: [vert.sh](https://vert.sh)
