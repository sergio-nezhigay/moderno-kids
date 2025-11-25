# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Shopify theme called "Prestige" (v10.7.0 by Maestrooo) for the Moderno Kids store. It's a modern, modular Shopify 2.0 theme built with Liquid templating, vanilla JavaScript using Web Components, and CSS with custom properties.

## Development Commands

### Theme Development
- **Start development server**: `npm run dev`
  - Connects to store: moderno-kids.myshopify.com
  - Theme ID: 126671618128
- **Push theme to Shopify**: `npm run push`
- **Pull theme from Shopify**: `npm run pull`

### Shopify CLI
This project uses Shopify CLI (v3.86.1+). All theme commands use the `shopify` CLI tool.

## Architecture & Structure

### Liquid File Organization

**Layouts** (`layout/`)
- `theme.liquid` - Main theme layout with importmap for modular JS
- `password.liquid` - Password-protected store layout

**Sections** (`sections/`)
Modular, reusable sections that can be added via the theme editor:
- **Main templates**: `main-product.liquid`, `main-collection.liquid`, `main-cart.liquid`, etc.
- **Reusable content**: `slideshow.liquid`, `featured-product.liquid`, `testimonials.liquid`, etc.
- **Customer account**: `main-customers-*.liquid` sections

**Snippets** (`snippets/`)
Reusable Liquid partials:
- **Product components**: `product-card.liquid`, `product-info.liquid`, `variant-picker.liquid`, `buy-buttons.liquid`
- **UI components**: `button.liquid`, `accordion.liquid`, `icon.liquid`, `input.liquid`
- **System snippets**: `css-variables.liquid`, `js-variables.liquid`, `microdata-schema.liquid`

**Templates** (`templates/`)
Page templates (JSON format) that define section arrangements

**Config**
- `settings_schema.json` - Theme settings structure
- `settings_data.json` - Current theme configuration values

**Locales** (`locales/`)
Multi-language support (30+ languages)

### JavaScript Architecture

**Modern ES Modules with Import Maps**
- Uses browser-native import maps (defined in `layout/theme.liquid:51-60`)
- Main modules: `vendor`, `theme`, `photoswipe`
- Safari 16.3 polyfill included for importmap support

**Web Components Pattern**
The theme extensively uses custom elements:
- All interactive components are defined as Web Components
- Examples: `variant-picker`, `confirm-button`, `copy-button`, `share-button`, `marquee-text`
- Private methods use WeakMap/WeakSet patterns
- Components are self-contained with their own state management

**Key JS Files**
- `assets/theme.js` - Main theme JavaScript (compiled/bundled)
- `assets/vendor.min.js` - Third-party dependencies (includes Motion One animation library)
- `assets/photoswipe.min.js` - Lightbox gallery functionality

### CSS Architecture

**CSS Custom Properties (Variables)**
- All CSS variables defined in `snippets/css-variables.liquid`
- Theme uses CSS custom properties extensively for theming
- Responsive spacing, colors, typography all controlled via CSS variables

**Main Stylesheets**
- `assets/theme.css` - Main theme styles with mobile-first approach
- `assets/custom_vrt_selector.css` - Custom variant selector styles

**Key CSS Patterns**
- Mobile-first responsive design (always prioritize mobile styles first)
- Feature classes: `.features--button-transition`, `.features--zoom-image`
- Color scheme system: `.color-scheme--{id}`
- Catalog mode: `.catalog-mode` class hides cart/purchase features

### Product Architecture

**Variant Handling**
- `snippets/variant-picker.liquid` - Main variant selection UI
- Supports multiple selector styles (dropdown, swatch, buttons, variant images)
- Color/size labels automatically detected via translations
- Optional hiding of sold-out variants
- URL updates on variant change for main product

**Product Display**
- `snippets/product-info.liquid` - Renders all product blocks
- Block-based architecture (blocks can be reordered in theme editor)
- Context-aware: `main_product`, `featured_product`, or `quick_buy`
- Supports block groups for organizing related information

**Product Cards**
- `snippets/product-card.liquid` - Standard vertical card
- `snippets/product-card-horizontal.liquid` - Horizontal variant
- Supports badges, quick buy, hover effects

### Important Liquid Filters

**CRITICAL: Image Filters**
- Always use `image_url` filter (NOT the deprecated `img_url`)
- Example: `{{ settings.favicon | image_url: width: 96 }}`

### Catalog Mode

Special mode that removes all cart/purchase functionality:
- Enabled via `settings.catalog_mode` in theme settings
- Hides: cart, buy buttons, prices (optionally), quantity selectors
- Body gets `.catalog-mode` class when enabled
- Optional price hiding with `.hide-prices` class

## Key Development Patterns

### Snippets with Documentation
Most snippets include a header comment block documenting:
- Purpose of the snippet
- Supported variables (required and optional)
- Usage examples

Always read snippet headers before modifying.

### Section Schema
Sections use JSON schema at the bottom to define:
- Settings (configurable options in theme editor)
- Blocks (repeatable content elements)
- Presets (default configurations)

### Color & Size Detection
The theme auto-detects color and size options using translation keys:
- `general.label.color` - comma-separated color synonyms
- `general.label.size` - comma-separated size synonyms

## Important Coding Standards

### TypeScript
- After making changes to TS/TSX files, always check for TypeScript errors
- Run type checking to validate changes

### Logging
- Use `console.log()` for debugging (NOT logger utilities)

### CSS Approach
- Always prefer mobile-first CSS
- Use CSS custom properties for themeable values
- Responsive breakpoint: 1000px (`@media screen and (min-width: 1000px)`)

### Liquid Best Practices
- Use `{%- liquid -%}` syntax for multi-line logic blocks
- Minimize whitespace with `-` in tag delimiters
- Use `assign` for variable creation
- Comment complex logic with `{%- comment -%}` blocks

## External Dependencies

### CDN Resources
- Font Awesome 6.4.0 (icons)
- Google Fonts: Open Sans (weights 400, 600, 700)

### Performance Optimizations
- Preconnect to fonts.shopifycdn.com
- Preload custom fonts (heading and text fonts)
- Loading bar component for visual feedback
- Intersection Observer for lazy loading (via `inView` from vendor)

## MCP Server Integration

This project can use Shopify Dev MCP server for enhanced development:
```
claude mcp add shopify-dev -- npx -y @shopify/dev-mcp@latest
```

Access theme at: `layout/theme.liquid` (main theme file)

## Store Configuration

- **Store URL**: moderno-kids.myshopify.com
- **Theme ID**: 126671618128

## Support

- Theme documentation: https://support.maestrooo.com/
- Theme support: https://support.maestrooo.com/article/203-contact-us
