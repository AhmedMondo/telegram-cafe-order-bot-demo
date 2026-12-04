# Cafe Order Bot (Telegram) - Demo

An Arabic-first Telegram bot that lets a small cafe take pickup orders in chat. Built for the Egyptian market: prices in EGP, Arabic menus, order alerts sent straight to the owner's Telegram.

## What the customer sees
- Welcome message with opening hours and address
- Menu by category (hot drinks, cold drinks, desserts)
- Cart with quantities and a live total
- Checkout: name, pickup time (15/30/45/60 min), order summary, confirm, order number
- /contact and /hours

## What the owner gets
- Every confirmed order lands in their Telegram chat: customer name, pickup time, items, total
- An /admin panel inside the bot to edit categories, items, prices, opening hours, phone, address and shop name. No developer needed for menu changes.
- Several people can be admins (a private chat or a group both work)

## By design
- No online payments. The shop confirms every order before it counts.
- No stock tracking. Nothing is promised that the shop hasn't confirmed.

## Tech
Node.js 18+, grammY, file-based storage, with tests (node --test).

## Want this for your shop?
The source code is not public. It is available under a commercial license, and I can rebrand it for your business (name, menu, language, hours).
Contact: Ahmed Khaled, https://mondo.my.id
