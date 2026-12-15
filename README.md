# ShopZone – Amazon-inspired Clone

A responsive academic e-commerce frontend built with React + Vite.

## Features
- Registration and login demo
- Login required before adding a product to cart
- The product clicked before login is automatically added after successful login
- Cart quantity increase/decrease and remove
- Delivery address checkout
- Cash-on-delivery demo checkout (no real payment)
- Generated order ID and order history
- Responsive layout
- Local browser storage for demo data

## Run in VS Code
1. Install Node.js LTS from https://nodejs.org/ and restart VS Code.
2. Extract this ZIP.
3. Open the extracted `amazon-clone-project` folder in VS Code.
4. Open Terminal → New Terminal.
5. Run `npm install`.
6. Run `npm run dev`.
7. Open the Local URL shown in terminal (usually http://localhost:5173).

To test: create an account, sign in, add products, update quantities, checkout and place an order.

## Build check
Run `npm run build`. Vite creates the production site in `dist/`.

## Deploy to Vercel without GitHub
1. Create/sign in to a Vercel account at https://vercel.com/.
2. Install Node.js first.
3. In VS Code terminal, from this project folder run:
   `npm install`
   `npm run build`
   `npx vercel`
4. Follow the prompts. Choose the default project settings; when asked to deploy, confirm.
5. For a public production URL run:
   `npx vercel --prod`
6. Copy the URL printed by Vercel and open it on your phone to test.

If asked for framework, choose Vite or Other; build command `npm run build`; output directory `dist`.

## Demo login
Register your own demo account in the app. There is no pre-created password.

## Important academic note
This is a frontend demonstration, not a production store. Passwords and order data are stored in browser localStorage and are not secure. Do not enter real passwords or sensitive personal information. No real payment is processed. The design is inspired by common e-commerce layouts and is not affiliated with Amazon.
