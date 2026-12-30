# PostPilot WP

PostPilot WP is an AI WordPress automation app for Windows. It is an Electron desktop application with a PHP server backend: the desktop app connects to your WordPress sites through the WordPress REST API using Application Passwords, and helps you plan, draft, publish, and analyze posts with AI assistance.

Current version: 1.0.2

## Features

- AI title ideas and human-style post drafting
- Auto Post and bulk post creation
- Image handling, including media upload, alt text, and featured images
- SEO analysis for your posts
- Google Analytics reporting
- Workflows for repeatable publishing tasks
- WordPress site management through the REST API (posts, categories, and plugins), including basic security checks
- Activity log
- Encrypted local storage of your site logins
- One-click updates for the Windows app
- Light theme

## How it works

The project has two parts:

- **Desktop app (`app/`)** — an Electron application for Windows. It talks to WordPress sites via the `wp-json` REST API using Application Passwords, so no WordPress plugin is required.
- **Server (`server/`)** — a PHP backend that handles user accounts, subscription plans, AI requests, and payments. Server configuration and API keys stay on the server; only `server/config.sample.php` is included as a template.

## Installation

### Windows app (from source)

The source code is distributed in this repository as `source.zip`, which contains the `app/` and `server/` folders.

1. Download and unzip `source.zip`.
2. Install Node.js 20 or later.
3. In the `app/` folder, run `npm install`, then `npm start` to launch the app.
4. To build the Windows installer (NSIS, x64), run `npm run dist`. The installer is created in the `dist/` folder.

### Automated build

Pushing to the `main` branch (or running the workflow manually) triggers the GitHub Actions workflow in `.github/workflows/build.yml`, which unzips `source.zip`, installs dependencies with Node.js 20, builds the Windows installer with electron-builder, and publishes it for one-click updates.

### Server

The `server/` folder is a PHP application intended to run on a PHP web host. Copy `server/config.sample.php` to your server configuration file and fill in your own settings on the server — never commit real credentials or API keys to this repository.

## Requirements

- Windows (for the desktop app)
- Node.js 20 or later (only to build/run from source)
- A WordPress site with the REST API available and an Application Password for your user
- A PHP web host (only if you run your own server backend)

## Usage

1. Launch PostPilot WP and sign in with your account.
2. Add a WordPress site using its URL and an Application Password.
3. Generate title ideas, draft posts with AI, add images, run the SEO analysis, and publish — individually, in bulk, or with Auto Post and workflows.
4. Check the activity log and Google Analytics reports to see how your content is performing.

## Contributing

Issues and pull requests are welcome. Please do not include real credentials, API keys, or site passwords in issues, commits, or pull requests.

## License

All rights reserved for now. A license for this project is being confirmed; until a LICENSE file is added to this repository, no permission is granted to use, copy, modify, or distribute this software.
