# TrendBite Services SMM Panel (Vercel)

This repository contains the code for the **TrendBite Services** SMM panel.  
The site provides a simple catalog of social media marketing services, a search bar and category chips, an order form with quantity guard rails, and a WhatsApp checkout flow.  
It is designed to run entirely on the Vercel free tier with no back‑end; all you need is to host these static files.

## Live Site

When deployed to Vercel, your live site URL will look like this:

```
https://your-project-name.vercel.app
```

Replace `your-project-name` with the actual deployment name provided by Vercel. The deployment is created automatically when you import this repository into Vercel and select the **Static** project type.

## Repository Structure

```
trendbite-smm-vercel/
├── index.html   # Main page containing the catalog, order form and WhatsApp logic
└── README.md    # Handoff and customization instructions
```

All styles and scripts are kept inline in `index.html` for simplicity.  
If you prefer a modular structure (e.g. `styles.css` and `app.js`), you can extract the `<style>` and `<script>` blocks into their own files and update the HTML accordingly.

## Features

* **Catalog** – Displays a list of sample services with category chips. Users can search and filter by category.  
* **Order form** – Select a service, enter quantity, link/username and optional notes. The form clamps the quantity to the service’s min/max values and calculates price and ETA.  
* **WhatsApp Checkout** – On submit, the page constructs a message including service name, quantity, link, price, ETA and the current page URL, and opens WhatsApp chat (web/mobile) to number `+923193840214` via a prefilled URL.
* **FAQs** – Expandable `<details>` elements answer common questions.

## Customization

There are a few constants you might wish to change:

1. **WhatsApp number** – Edit the `phone` variable near the bottom of `index.html` (inside the form submission handler). Remove the leading `+` from your phone number.  
   Example: `const phone = '923XXXXXXXXX';`.
2. **Service list** – The `SERVICES` array in `index.html` is currently filled with sample data. Replace or extend this array with your actual services. Each object should include: `id`, `service` (name), `category`, `price`, `min`, `max`, and `avg` (average completion time).
3. **Styling & colours** – Tailwind CSS is loaded via CDN. You can modify classes in the markup or add CSS rules in the `<style>` block to change colours, fonts, spacing, etc.
4. **Analytics & chat** – To add Cloudflare Web Analytics or a Tawk.to chat widget, include their script snippets in `<head>` or before `</body>`. Document their IDs in this README so they’re easy to swap.

## Deployment on Vercel

1. **Create a GitHub repository** – Push this code to a new public repository in your GitHub account.  
2. **Import into Vercel** – Log in to [Vercel](https://vercel.com/), click **Add New … → Project**, and select your GitHub repo.  
3. **Configure build** – Vercel will detect that this is a static project. Leave the default build settings (Framework preset: **Other**) and click **Deploy**.  
4. **Access your site** – Once deployed, Vercel will provide a unique `*.vercel.app` URL. You can customize the project name to influence this URL.  
5. **Optional: Custom domain** – On the free tier you can also assign a custom domain through Vercel’s dashboard.

## Changing Ownership

After deployment, you can transfer ownership of both the GitHub repository and the Vercel project to another account:

1. **GitHub** – Go to the repository’s **Settings → General → Transfer**, enter the new owner’s username and confirm.  
2. **Vercel** – In the Vercel dashboard, open your project, go to **Settings → General**, and use the **Transfer Ownership** section.  

That’s it! Your SMM panel should now be live and ready to accept orders via WhatsApp.
