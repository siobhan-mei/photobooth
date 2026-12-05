# Photobooth

A free-to-use web photobooth that turns your camera snaps or uploaded photos into retro polaroid strips.

> **Development Status:** This project is still under development. Features and functionality may change as development progresses.

## Features

- **Pick a template:** single, double or triple polaroid layouts
- **Snap or upload:** take photos with your webcam (with a 3-second countdown) or upload photos
- **Decorate:** customize your polaroids

## Getting Started

### Prerequisites

Make sure these are installed:
- PHP (^8.2)
- Composer
- Node.js (v20+) and npm
- Git

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/siobhan-mei/photobooth.git
cd photobooth
composer install
npm install
cp .env.example .env
php artisan key:generate
```

## Usage

Run these in two separate terminals:

```bash
# Terminal 1: Vite dev server (Vue + hot reload)
npm run dev

# Terminal 2: Laravel app
php artisan serve
```

Then open http://localhost:8000 in your browser.

> Camera features need a browser with webcam access. Allow camera permission when asked.

## Configuration

The database is not set up yet.

## Contributing

Contributions are welcome. Open an issue to discuss major changes, or submit a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for the branch naming, workflow and review rules.

## License

Distributed under the MIT License. See `LICENSE` for more information.