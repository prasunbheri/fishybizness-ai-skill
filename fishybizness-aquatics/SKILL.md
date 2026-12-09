---
name: fishybizness-aquatics
description: Shop at FishyBizness Aquatics, an aquarium shop in Secunderabad / Hyderabad, India. Use when the user wants to find, compare or buy aquarium fish, shrimp, snails, aquatic plants, or aquarium equipment, food, medicine and decor from FishyBizness, check prices (₹) or stock, get care facts for an item, or place an order for pickup or delivery in Hyderabad.
---

# FishyBizness Aquatics

Aquarium shop in Secunderabad / Hyderabad, India: freshwater and marine fish, shrimp, snails,
aquatic plants, and equipment, food, medicine and aquascaping. Prices are in Indian rupees (₹).
Website: https://fishybiz.in

## Best way: the connector

If you can use MCP connectors, the shop has one at `https://fishybiz.in/mcp` (Streamable HTTP, no
sign-in) with the tools search_catalog, get_item, check_order, place_order and shop_info. Use it
when it is connected. Otherwise use the web endpoints below (needs internet access).

## 1. Find items

`GET https://fishybiz.in/api/search?q=<words>&limit=20`

Matches names, other common names (e.g. "coolie loach", "GBR"), scientific names and categories.
Returns `groups`; use the groups with `key` "livestock" and "products". Each item has `name`,
`href` (the last part is the slug), `price` (null = price on request) and `inStock`.

## 2. Item details

`GET https://fishybiz.in/api/catalog/item?type=<livestock|products>&slug=<slug>`

Price, stock, category, other names, `atAGlance` (group size, temperature, pH, diet, good with,
avoid…), `helpfulLinks` (care guides and calculators), description, and for livestock the care
level, temperament, adult size, minimum tank, and plant light / CO₂ needs. Share the facts that
matter for the user's tank; link the item page (https://fishybiz.in/<type>/<slug>).

## 3. Check prices and stock before ordering

`POST https://fishybiz.in/api/cart/check` with JSON `{"items":[{"type":"livestock","slug":"neon-tetra"}]}`

Returns per item: `available`, `name`, `price`, `stock`, `inStock`. Work out the total
yourself (price × quantity) and tell the user anything out of stock or short.

## 4. Place an order (only with the user's clear yes)

1. Show the user the items, quantities, prices and total, and ask them to confirm.
2. Ask for **their own mobile number** (10-digit Indian mobile, or + country code). It is required:
   the shop calls or WhatsApps it to confirm. **Never invent a number or use an example number.**
3. Then:

`POST https://fishybiz.in/api/orders` with JSON
`{"items":[{"type":"livestock","slug":"neon-tetra","qty":10}],"name":"<name>","phone":"<their number>","note":"[Placed through an AI assistant] <delivery area, pickup day, questions>","via":"website"}`

Success returns `orderNo` (e.g. FB-261209-001), the items and `total`. Tell the user the order
number and that the shop will call or WhatsApp them. An error returns `error` (and `problems` per
item): fix the list or ask the user, do not retry blindly.

## Rules

- **No payment online.** The shop confirms availability, the final price and pickup or delivery;
  payment is at pickup or delivery (cash, UPI or card).
- Pickup at the shop, or delivery within Hyderabad and Secunderabad only. The delivery charge
  and time are confirmed by the shop before anything is sent.
- Out-of-stock items cannot be ordered; their page offers "Notify me when it's back".
- Prices and stock are live, but the price the shop confirms is final.
- Shop hours, address, phone, delivery, the 24-hour live-arrival promise and returns:
  `GET https://fishybiz.in/llms.txt` (plain text).
