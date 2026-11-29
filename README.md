# Ember & Oak: the class demo theme

The theme built live in class during the Shopify module, for **Ember & Oak**, a made-up shop that sells handmade candles. Your own work is **Trailhead Gear**, in your own repo: use this one to review what was built in class, not to copy from.

It starts from Shopify's [Skeleton theme](https://github.com/Shopify/skeleton-theme), release v1.0.0, as `shopify theme init` clones it. Skeleton is MIT-licensed (see `LICENSE.md`).

## One tag per session

Each session ends with a tag. To see the theme exactly as it was at the end of a session:

```bash
git fetch --tags
git switch --detach demo/w13d1
```

| Tag | Session | What it adds |
| --- | --- | --- |
| `demo/w13d1` | Week 13 Day 1: Setup and Liquid | A documented product-card snippet (`snippets/product-card.liquid`) with a Sale badge, and a collection grid of 12 a page (`sections/collection.liquid`) |

Go back to the latest with `git switch main`.

## Run it against your own store

You need Node.js 22.12 or newer, Shopify CLI 5.0.1 and a dev store of your own.

```bash
npm install -g @shopify/cli@5.0.1
shopify config autoupgrade off
shopify theme dev --store <your-store> --store-password "<your storefront password>"
```

Open http://127.0.0.1:9292/collections/all. The theme works with any products. To see the same candles as in class, import `ember-oak-products.csv` from your instructor in your store's admin (Products, Import).

Check your changes with `shopify theme check`. It should report no offenses.

## What's where

| Folder | What it holds |
| --- | --- |
| `layout/` | `theme.liquid`, the shell around every page |
| `templates/` | One JSON template per page type |
| `sections/` | Page parts a merchant can arrange in the editor; `collection.liquid` is the grid |
| `blocks/` | Theme blocks (`group`, `text`) |
| `snippets/` | Liquid rendered from elsewhere; `product-card.liquid` is the card |
| `config/` | Theme settings and their saved values |
| `locales/` | Every word a shopper reads, by language |
| `assets/` | CSS, JavaScript and images |
