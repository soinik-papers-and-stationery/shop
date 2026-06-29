# Shoinik Paper & Stationeries - Static Website

Complete stationery shop website built with HTML5, CSS3, Bootstrap 5, and JavaScript. No backend required.

## How to Edit Products
1. Open `data/products.json`.
2. Each product object contains `id`, `name`, `category`, `price`, `stock`, `image`, `description`. Add/remove objects.
3. Save the file. The website will automatically display the updated products.

## How to Change Logo
- Replace `assets/images/logo.svg` with your own logo (keep the filename).
- Update `assets/images/favicon.svg` for browser tab icon.

## How to Change Owner Info
- Phone & WhatsApp numbers are in `index.html` and `contact.html`. Update the links and texts.
- Map iframe is in `index.html` and `contact.html`. Replace with your own embed code.
- Business name can be edited in the `<title>` and headings.

## Deploy to GitHub Pages
1. Push the entire project folder to a GitHub repository.
2. Go to repository Settings > Pages.
3. Select branch `main` (or `master`), folder `/ (root)`. Save.
4. Your site will be live at `https://yourusername.github.io/repository-name`.

## Deploy to Netlify
1. Sign up at Netlify, click "New site from Git".
2. Connect your GitHub repo.
3. Build command: leave empty, Publish directory: `.` (root). Deploy.

## Deploy to Vercel
1. Import project from GitHub on Vercel.
2. Framework preset: Other. No build command. Deploy.