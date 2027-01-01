# Node Farm

A small Node.js HTTP server that renders a product overview and product detail pages from JSON data and HTML templates.

## Requirements

- Node.js 18 or later
- npm

## Getting started

Clone the repository and install the project metadata:

```bash
git clone https://github.com/SardorbekCoder07/nodeJS_First_Project.git
cd nodeJS_First_Project
npm install
npm start
```

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

## Routes

- `/` or `/overview` — displays all products.
- `/product?id=0` — displays the product with the matching numeric ID.
- `/api` — returns the product data as JSON.

Unknown routes and product IDs return a `404` response.

## Project structure

- `index.js` — built-in Node.js HTTP server.
- `dev-data/data.json` — sample product data.
- `templates/` — HTML templates used to render the pages.
- `txt/` — text files used in the file-system learning examples.

The project uses Node.js built-in modules only; no third-party runtime dependencies are required.
