# Master OS Integration Flow

This document maps how the surfaces connect to the financial engine.

## 1. The Entrance (Wix + Shopify)
- **Wix:** Acts as the Lead Gen and Educational surface.
- **Shopify:** Handles the "Merch to Earn" and digital goods commerce.
- **Connection:** Webhooks from Shopify/Wix ping the 'wealthbridge-core-api' to update youth balances.

## 2. The Experience (Unity + Roblox)
- **Unity:** High-fidelity sovereign world for youth training.
- **Roblox:** Low-barrier social world for community building.
- **Connection:** Both games call the 'wealthbridge-core-api' via HTTPS to verify wallet balance and authorize in-game payouts.

## 3. The Payout (Circle + Stripe + M-Pesa)
- All earnings from the games or commerce flow through the **Settlement Paths** defined in the playbooks.
