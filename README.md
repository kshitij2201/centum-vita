# Centum Vita Shopify Theme

Custom Shopify Online Store 2.0 theme for **Centum Vita**, based on Shopify's Atelier theme (version 4.1.1). It combines standard storefront features with custom sections for VitaRed, VitaFocus, VitaHair, and Centum Vita brand content.

## Contents

- [Features](#features)
- [Custom sections](#custom-sections)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Development and deployment](#development-and-deployment)
- [Customization](#customization)

## Features

- Responsive storefront templates for the homepage, products, collections, cart, search, blogs, articles, and pages.
- Custom product, ingredient, science, wellness, brand-story, and editorial sections.
- Product variants, quantity controls, media galleries, recommendations, and quick add.
- Collection filters, sorting, grid controls, predictive search, and cart drawer.
- Shopify theme editor settings, reusable theme blocks, and multiple storefront locales.
- JavaScript components for interactive storefront behavior and section updates.

## Custom sections

The following brand-specific sections are present in [`sections/`](sections/). They are grouped here by purpose to make the custom storefront functionality easy to find.

### Brand and storytelling

| Section | Purpose |
| --- | --- |
| [`luxury-hero.liquid`](sections/luxury-hero.liquid) | Full-screen brand hero with desktop and mobile imagery. |
| [`vitared-organic-hero.liquid`](sections/vitared-organic-hero.liquid) | Brand hero with editable copy, imagery, and call to action. |
| [`vitared-science-hero.liquid`](sections/vitared-science-hero.liquid) | Introductory hero for science and research content. |
| [`vitared.liquid`](sections/vitared.liquid) | Responsive image hero with separate desktop and mobile images. |
| [`vitared-story.liquid`](sections/vitared-story.liquid) | VitaRed brand-story content. |
| [`vitared-story-sections.liquid`](sections/vitared-story-sections.liquid) | “Why VitaRed” storytelling content. |
| [`vitared-mission-vision.liquid`](sections/vitared-mission-vision.liquid) | Mission and vision content. |
| [`why-vitared.liquid`](sections/why-vitared.liquid) | Brand introduction and reasons to choose VitaRed. |
| [`how-it-fits-into-your-day.liquid`](sections/how-it-fits-into-your-day.liquid) | Daily-routine content and product context. |
| [`section-7-our-promise.liquid`](sections/section-7-our-promise.liquid) | Brand promise content. |
| [`vitared-image.liquid`](sections/vitared-image.liquid) | Image-led content section. |
| [`vitared-info-banner.liquid`](sections/vitared-info-banner.liquid) | Informational image and copy banner. |
| [`recognition-media.liquid`](sections/recognition-media.liquid) | Media and recognition content. |

### Products, ingredients, and wellness

| Section | Purpose |
| --- | --- |
| [`vitared-product-information.liquid`](sections/vitared-product-information.liquid) | Custom product information presentation. |
| [`vitared-featured-product-1.liquid`](sections/vitared-featured-product-1.liquid) | Featured product and purchase links. |
| [`vitared-featured-products.liquid`](sections/vitared-featured-products.liquid) | Featured product collection presentation. |
| [`vitared-ingredients-bento.liquid`](sections/vitared-ingredients-bento.liquid) | Ingredient and product information in a card layout. |
| [`vitared-glass-features.liquid`](sections/vitared-glass-features.liquid) | Feature-card presentation. |
| [`vitared-health-benefits.liquid`](sections/vitared-health-benefits.liquid) | Wellness and health-benefit content. |
| [`vitared-phyto-anatomy.liquid`](sections/vitared-phyto-anatomy.liquid) | Ingredient-focused content with configurable ingredient entries. |
| [`vitared-bioavailability.liquid`](sections/vitared-bioavailability.liquid) | Bioavailability information and supporting content. |

### Customer information and engagement

| Section | Purpose |
| --- | --- |
| [`vitared-faq.liquid`](sections/vitared-faq.liquid) | Expandable FAQ items. |
| [`vitared-customer-reviews.liquid`](sections/vitared-customer-reviews.liquid) | Customer review cards. |
| [`vitared-contact.liquid`](sections/vitared-contact.liquid) | Contact details and contact form. |
| [`vitared-cta.liquid`](sections/vitared-cta.liquid) | Call-to-action content. |
| [`vitared-recent-blogs.liquid`](sections/vitared-recent-blogs.liquid) | Featured or recent blog posts. |
| [`vitared-disclaimer-popup.liquid`](sections/vitared-disclaimer-popup.liquid) | Configurable disclaimer popup. |

**Change note:** These files are the custom sections currently present in the repository, not a list of files newly added in this update. Git reported no modified or untracked files under `sections/` when this README was reviewed; the README was the only change.

## Project structure

| Directory | Contents |
| --- | --- |
| [`layout/`](layout/) | Storefront document layouts. |
| [`templates/`](templates/) | JSON and Liquid page templates. |
| [`sections/`](sections/) | Page sections, including the custom sections listed above. |
| [`blocks/`](blocks/) | Reusable and nestable theme blocks. |
| [`snippets/`](snippets/) | Shared Liquid fragments. |
| [`assets/`](assets/) | CSS, JavaScript modules, SVG icons, and other theme assets. |
| [`config/`](config/) | Theme settings schema and saved settings. |
| [`locales/`](locales/) | Storefront and theme-editor translations. |

## Getting started

### Requirements

- A Shopify store and Shopify CLI
- Node.js and npm to install the CLI

Install the CLI and authenticate:

```powershell
npm install -g @shopify/cli @shopify/theme
shopify auth login
```

### Run a development preview

From the theme repository root, run:

```powershell
shopify theme dev --store YOUR-STORE.myshopify.com
```

The Shopify CLI will provide a preview URL and sync supported theme changes to the development theme.

## Development and deployment

Check the theme from the repository root:

```powershell
shopify theme check
```

Push to a store:

```powershell
shopify theme push --store YOUR-STORE.myshopify.com
```

Pull a theme from a store:

```powershell
shopify theme pull --store YOUR-STORE.myshopify.com
```

Test on a development or unpublished theme before deploying to a live storefront. Shopify may rewrite saved settings and template configuration during theme-editor updates.

## Customization

- Global theme settings: [`config/settings_schema.json`](config/settings_schema.json)
- Saved merchant settings: [`config/settings_data.json`](config/settings_data.json)
- Homepage composition: [`templates/index.json`](templates/index.json)
- Product and collection templates: [`templates/product.json`](templates/product.json) and [`templates/collection.json`](templates/collection.json)
- Storefront translations: [`locales/en.default.json`](locales/en.default.json)
- Theme-editor translations: [`locales/en.default.schema.json`](locales/en.default.schema.json)
- Shared scripts and module imports: [`snippets/scripts.liquid`](snippets/scripts.liquid)
- Global styles: [`assets/base.css`](assets/base.css), stylesheet snippets, and section-scoped styles

Preserve existing section, block, and setting IDs when editing templates or settings so saved theme-editor configuration remains compatible.

## Before publishing

- Preview the homepage and the product, collection, cart, search, blog, and page templates.
- Check desktop and mobile layouts, including the header and navigation.
- Test variants, quantity controls, add-to-cart, quick add, cart drawer, filters, sorting, and predictive search.
- Test FAQ and other interactive sections with keyboard and pointer input.
- Check the theme editor after adding, removing, or reordering sections.
- Verify empty states, missing images, visible focus, and long content.

## License

This repository does not currently include a license file. Confirm usage and redistribution rights with the repository owner before distributing the theme.
