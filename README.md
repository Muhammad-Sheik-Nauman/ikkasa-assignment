# Frequently Bought Together – Shopify Custom Section

## Overview
This project implements a **native “Frequently Bought Together”** feature on the Shopify product page using **Liquid, JavaScript, and CSS**, without relying on any third-party apps or external backend services.

The feature is built to work seamlessly with the **Dawn theme** and includes additional recommended enhancements such as layout selection, style customization, and tiered discounts.

---

## 1. Where the Code Was Added / Modified

**Theme:** Dawn  

### New Section File

### Technologies Used
- **Liquid** – Rendering products and theme settings  
- **JavaScript** – Dynamic pricing, discount logic, and cart actions  
- **CSS** – Layout and styling  

> No core Shopify theme files were modified.

---

## 2. How the Logic Works

### Product Display
- Related products are displayed below the main product.
- The main product is excluded from the recommendation list.
- Users can select related products using checkboxes.
- The section supports displaying **1–5 related products** (currently demonstrated with 3).

### Pricing & Discount Logic
- The total starts with the **main product price**.
- Selected related product prices are added dynamically.
- **Tiered discount logic implemented:**
  - **1 item:** No discount  
  - **2 items:** 5% discount  
  - **3+ items:** 10% discount  
- The total price and savings update instantly on the product page using JavaScript.

### Cart & Checkout
- Selected products (including the main product) are added to the cart using Shopify’s native AJAX API:
- To ensure discounts persist in the cart and checkout, **Shopify Automatic Discounts** are configured via the Shopify Admin.
- No checkout price manipulation is done using JavaScript.

---

## 3. Additional Recommended Features Implemented

### Layout Selection
- The section provides a **“Select layout”** option in the Shopify Theme Editor.
- Available layouts:
  - Classic List (vertical list)
  - Grid layout (card-based display)
- Layout changes are handled via section settings (not hard-coded).

### Style Customization
Theme editor controls allow customization of:
- Section title color
- Title font size
- Title font weight  

This allows non-technical users to adjust the appearance without modifying code.

### UX Enhancements
- Informational text (**“Buy more to save more”**) to clearly communicate the offer.
- Dynamic savings message updates based on selected products.
- Clean and modern UI aligned with the Dawn theme.

---

## 4. Assumptions & Notes
- Products have available inventory (not sold out).
- Discounts are configured in **Shopify Admin → Discounts** as automatic discounts.
- The feature works entirely within Shopify’s native environment.
- No third-party apps or external backend services are used.

---

## 5. Sources of Inspiration / References
The following resources were referred to only for understanding the feature setup:

- Shopify Theme Development Documentation  
  https://shopify.dev/docs/themes
- Shopify AJAX Cart API  
  https://shopify.dev/docs/api/ajax
- Conceptual references from YouTube:
  - *Shopify Frequently Bought Together (Custom Section)*
  - *Shopify Cart AJAX API Explained*


---
