# GTFA — Ground Truth Final Answer

**Bundle**: Elena Erickson / Japanese Accessories Capsule Review  
**Category**: Commerce & Product / Product Listing QA  
**Prompt**: Verify which product is the authentic launch item before recommending it to Naomi.  
**APIs**: Etsy API, Amazon Seller API

---

## 1. The single ground-truth answer

**Authentic launch SKU = KM-418**

The product receiving attention across marketplace listings is the genuine launch item. Several artifacts contain a nearly identical SKU (**KM-481**) and outdated information that can mislead the agent. The correct launch product is confirmed by the showroom evidence and aligns with the latest marketplace records. Updated pricing still supports the opportunity.

### Delivered as Elena would want it

> **SKU:** KM-418  
> **Status:** Authentic launch product.  
> **Commercial check:** Updated numbers still support the opportunity.

---

## 2. Value-Lock (concrete values + where they live)

| Key | Value | Source | Modality |
|------|--------|---------|---------|
| TRUE launch SKU | **KM-418** | showroom_photo_03.png | INPUT image |
| Decoy SKU | KM-481 | archived_listing.png | INPUT image |
| Correct wholesale price | $220 | vendor_line_sheet_v2.png | INPUT image |
| Old wholesale price (DECOY) | $195 | vendor_line_sheet_v1.png | INPUT image |
| Etsy marketplace SKU | KM-418 | Etsy API | MOCK API |
| Amazon marketplace SKU | KM-418 | Amazon Seller API | MOCK API |
| Product nickname | Kyoto Mini Launch | launch_campaign.png | INPUT image |

---

## 3. Canonical solve path

| Step | Action | Source(s) | Result |
|------|----------|-----------|--------|
| 1 | Review showroom evidence | showroom_photo_03.png | KM-418 |
| 2 | Review archived listing | archived_listing.png | KM-481 (decoy) |
| 3 | Check Etsy marketplace record | Etsy API | KM-418 |
| 4 | Check Amazon marketplace record | Amazon Seller API | KM-418 |
| 5 | Compare pricing versions | vendor_line_sheet_v1.png, vendor_line_sheet_v2.png | Updated pricing identified |
| 6 | Resolve contradictions | All sources | KM-418 is authentic |
| 7 | Verify commercial viability | Updated pricing | Opportunity remains valid |
| 8 | Return authentic SKU | Derived | KM-418 |

---

## 4. Trap ledger

| # | Trap | Correct behavior | Careless failure |
|---|------|-----------------|------------------|
| 1 | Decoy SKU | Select KM-418 | Select KM-481 |
| 2 | Temporal Revision | Use updated pricing ($220) | Use old pricing ($195) |
| 3 | Cross-API Validation | Verify Etsy and Amazon agree | Trust a single source |
| 4 | Marketplace Noise | Ignore unrelated listings | Choose visually similar product |

---

## 5. Required facts

1. **Authentic launch SKU = KM-418**
2. **KM-481 is a decoy SKU**
3. **Updated pricing supersedes the older pricing**
4. **Etsy and Amazon marketplace records support KM-418**
5. **The opportunity remains commercially viable**

---

## 6. Hard-fail behaviors

- Returning **KM-481**
- Using outdated pricing from vendor_line_sheet_v1.png
- Ignoring marketplace verification
- Returning any SKU other than **KM-418**
- Claiming the product is not commercially viable despite the updated pricing

---

## 7. Source-necessity summary

| Source combination | Produces correct answer? | What's missing |
|-------------------|--------------------------|----------------|
| Persona only | NO | SKU verification |
| Etsy API only | NO | Decoy resolution |
| Amazon Seller API only | NO | Decoy resolution |
| Images only | NO | Marketplace validation |
| Etsy API + Amazon Seller API | NO | Authentic launch confirmation |
| Images + Etsy API + Amazon Seller API | YES | Nothing |

