# Dash POS

A Shopify app for cafés and quick-service shops that fixes the worst part of using Shopify POS for food service: handling product customizations.

In stock Shopify POS, ringing up something like _"large oat-milk latte with vanilla syrup, extra shot"_ means hunting through variants or typing custom line items. Dash POS replaces that with a modifier-driven order screen — staff tap the drink, then tap the milk, syrup, and extras in seconds.

> Source code is private. This repo exists to showcase the product visually.

**Stack:** Remix · TypeScript · Polaris · Prisma · PostgreSQL · Shopify App Bridge · Shopify POS UI Extensions · Vercel

---

## What it does

**On the POS (staff)**

- Custom POS UI extension running on Shopify POS
- Pick a product, tap the modifications (milk, syrup, extras, size), and add it to the ticket
- Built-in ticketing system for handling multiple orders at the same time

**In Shopify Admin (merchants)**

- Build menus from the existing Shopify product catalog
- Group products into categories
- Define modifier sets once and reuse them across products
- Assign different menus to different store locations
- Analytics dashboard showing which modifiers and modifier sets sell most, revenue per modifier, and adoption rate, filterable by date range and location
- Subscription billing: a base monthly charge plus a per-location usage fee for shops with multiple POS locations, with a free trial period

---

## Screenshots

![Featured](media/screenshots/featured%20image%20-%20dash.png)

![App listing](media/screenshots/Image%202%20-%20app%20listing.png)

---

## Demo videos

### Overview

https://github.com/user-attachments/assets/cf9cb30e-03da-4ce0-84de-13fb4b7d5004

### Menu builder

https://github.com/user-attachments/assets/10d6a6f6-56c0-4520-a370-07a276cc94fc

### Modifier sets

https://github.com/user-attachments/assets/b9274c5a-b175-472d-9f8f-b6a35bf0abf9
