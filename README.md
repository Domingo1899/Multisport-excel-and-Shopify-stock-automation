# Multisport-excel-and-Shopify-stock-automation

Automatically syncs inventory from a OneDrive spreadsheet to a Shopify store, daily via GitHub Actions.

## How it works

Once a day (20:00, Uruguay time) a GitHub Actions job runs and:

1. **Pulls new online orders** from Shopify since the last run.
2. **Writes them to the spreadsheet**: appends them to a `VENTAS WEB` sheet and subtracts the sold units from the `STOCK` sheet.
3. **Pushes stock to Shopify**: reads `SKU` + `CANTIDAD` from the `STOCK` sheet and updates every Shopify variant whose quantity differs.

The spreadsheet is the source of truth. Steps run in that order so an online sale is never overwritten by an older spreadsheet value.

Products are linked by **SKU**: brand abbreviation + number, one per variant (e.g. `SAF-0001`, `SHI-0042`). The same SKU lives in the spreadsheet and in the Shopify variant.

## What is NOT in this repository

This repo contains **only the sync code**. The following are intentionally left out and never committed:

- **Credentials**: Microsoft Graph and Shopify Admin API keys are stored as encrypted [GitHub Actions secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions).
- **The stock spreadsheet** and any export of it: it lives in OneDrive.
- **Store and customer data**: orders, customers, prices and costs are never written to the repo or printed in the public Actions logs. Logs only show counts (e.g. "12 orders processed, 8 variants updated").
- **Sync state** (last processed order) is kept in a hidden sheet inside the spreadsheet, not here.

## Stack

- Python 3
- Microsoft Graph API (OneDrive / Excel)
- Shopify Admin GraphQL API
- GitHub Actions (scheduled workflow)

## Configuration

Required secrets (Settings → Secrets and variables → Actions):

| Secret | Description |
|---|---|
| `MS_CLIENT_ID` | Azure app registration client ID |
| `MS_REFRESH_TOKEN` | Microsoft Graph refresh token (delegated, offline access) |
| `ONEDRIVE_FILE_ID` | ID of the stock spreadsheet in OneDrive |
| `SHOPIFY_STORE` | Store admin domain (`*.myshopify.com`) |
| `SHOPIFY_CLIENT_ID` / `SHOPIFY_CLIENT_SECRET` | Shopify app credentials |

See `.env.example` for running it locally.
