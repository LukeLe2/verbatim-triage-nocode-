## Expected Output (Google Sheets Ready)

Copy-paste the table below directly into your connected Google Sheet:

| verbatim_id | brand | product | exact_price | currency | actionability | sentiment | summary | source_quote |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| V-001 | Acme Home | Ceramic Kettle 1.7L | 39.99 | USD | Price Check / Promo | Negative | Competitor lists the exact 1.7L model at $39.99; caused cart abandonment. | "Saw the exact Acme Home Ceramic Kettle 1.7L for $39.99 elsewhere, didn't buy." |
| V-002 | NorthPeak | Trail Socks 3-Pack | 18.00 | USD | Assortment / Restock | Positive | Repeat buyer validates the $18.00 price point and requests size L restock. | "Love the NorthPeak Trail Socks 3-Pack at $18.00, please restock size L!" |
| V-003 | Solis Care | Vitamin C Serum 30ml | 24.50 | EUR | Listing / Price Audit | Negative | Customer flags price increase to €24.50 vs. previous €21.00 promo tag. | "Solis Care Vitamin C Serum 30ml is now €24.50 instead of the €21.00 tag." |
| V-004 | Harbor Goods | Insulated Tumbler 20oz | 22.00 | USD | Assortment Mapping | Neutral | User confirms $22.00 is fair and asks for missing color variants in catalog. | "Harbor Goods Insulated Tumbler 20oz is great for $22.00, add more colors." |
| V-005 | Vela Audio | Studio Buds Pro | 79.95 | USD | Promo / Price Match | Negative | Shopper noted a competing bundle at $79.95 with free shipping included. | "Vela Audio Studio Buds Pro are $79.95 with free shipping on another site." |

### Excluded Rows (Filtered Out by Prompt Rules)
* *"Great delivery speed, will order again!"* → Excluded (no brand, no product, no exact price).
* *"Your headphones are way too expensive compared to competitors."* → Excluded (no brand, no specific product, no exact price).
* *"Bought the NorthPeak jacket around $60 last week."* → Excluded (approximate price `"around $60"` instead of an exact price).
