# Modernize Angular Admin Panel

A modern Angular admin dashboard template built with Angular 21, Angular Material, Tailwind CSS, and ngx-translate.

## Overview

This project is a responsive admin panel template featuring:

- Reusable components and dashboard widgets
- Full and blank layout shells
- Authentication and extra pages
- UI components demo pages
- Internationalization support with `@ngx-translate`
- Tailwind CSS and SCSS styling
- Multiple language support

## Prerequisites

- Node.js 20+
- npm 10+
- Angular CLI installed globally for development commands (optional but recommended)

## Installation

Install dependencies from the project root:

```bash
npm install
```

> If you prefer Yarn, run `yarn install` instead.

## Development

Start the local development server:

```bash
npm start
```

Or with Angular CLI directly:

```bash
ng serve -o
```

Then open the app at `http://localhost:4200/`.

## Build

Build the application for production:

```bash
npm run build
```

The built files will be generated in the `dist/` folder.

## Project Structure

```text
📦 modernize-angular-admin-panel
├── angular.json
├── package.json
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.spec.json
├── README.md
└── src
    ├── index.html
    ├── main.ts
    ├── styles.scss
    ├── globals.css
    ├── app
    │   ├── app.component.html
    │   ├── app.component.ts
    │   ├── app.config.ts
    │   ├── app.routes.ts
    │   ├── config.ts
    │   ├── material.module.ts
    │   ├── components
    │   │   ├── blog-card
    │   │   ├── monthly-earnings
    │   │   ├── recent-transactions
    │   │   ├── revenue-updates
    │   │   ├── top-projects
    │   │   └── yearly-breakup
    │   ├── layouts
    │   │   ├── blank
    │   │   │   ├── blank.component.html
    │   │   │   └── blank.component.ts
    │   │   └── full
    │   │       ├── full.component.html
    │   │       ├── full.component.ts
    │   │       ├── header
    │   │       └── sidebar
    │   ├── pages
    │   │   ├── pages.routes.ts
    │   │   ├── authentication
    │   │   │   ├── authentication.routes.ts
    │   │   │   ├── side-login
    │   │   │   └── side-register
    │   │   ├── extra
    │   │   │   ├── extra.routes.ts
    │   │   │   ├── icons
    │   │   │   └── sample-page
    │   │   ├── starter
    │   │   │   ├── starter.component.html
    │   │   │   └── starter.component.ts
    │   │   └── ui-components
    │   │       ├── ui-components.routes.ts
    │   │       ├── badge
    │   │       ├── chips
    │   │       ├── forms
    │   │       ├── lists
    │   │       ├── menu
    │   │       ├── tables
    │   │       └── tooltips
    │   ├── pipe
    │   │   └── filter.pipe.ts
    │   └── services
    │       ├── core.service.ts
    │       └── nav.service.ts
    └── assets
        ├── i18n
        │   ├── de.json
        │   ├── en.json
        │   ├── es.json
        │   └── fr.json
        ├── images
        │   ├── backgrounds
        │   ├── breadcrumb
        │   ├── flag
        │   ├── logos
        │   ├── products
        │   ├── profile
        │   └── svgs
        └── scss
            ├── _container.scss
            ├── _variables.scss
            ├── style.scss
            ├── layouts
            │   ├── _header.scss
            │   ├── _layouts.scss
            │   ├── _sidebar.scss
            │   └── _transitions.scss
            ├── override-component
            │   ├── _autocomplete.scss
            │   ├── _badge.scss
            │   ├── _button-toggle.scss
            │   ├── _button.scss
            │   ├── _card.scss
            │   ├── _checkbox.scss
            │   ├── _chip.scss
            │   ├── _datepicker.scss
            │   ├── _dialog.scss
            │   ├── _drawer.scss
            │   ├── _expansion.scss
            │   ├── _fab.scss
            │   └── ...
            ├── pages
            ├── theme-variables
            └── themecolors
```

- `src/app/` — main application code
  - `components/` — reusable UI components
  - `layouts/` — blank and full application layouts
  - `pages/` — app page modules and routing
  - `pipe/` — custom pipes
  - `services/` — core services and navigation logic
  - `app.component.*` — root component files
  - `app.routes.ts` — global route configuration
  - `material.module.ts` — Angular Material imports
- `src/assets/` — static assets, images, translations, and styles
- `angular.json` — Angular workspace configuration
- `package.json` — dependencies and npm scripts

## Notes

- The project uses Angular Material for UI building blocks.
- Tailwind CSS is configured alongside custom SCSS styles.
- Translation files are stored under `src/assets/i18n/`.

## Commands

- `npm install` — install dependencies
- `npm start` — run the app locally
- `npm run build` — build the app
- `npm test` — run unit tests

## License

This project does not specify a license in the repository.
