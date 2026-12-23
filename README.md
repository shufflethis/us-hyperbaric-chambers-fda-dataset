# US Home & Clinical Hyperbaric Chambers: FDA 510(k), Pressure ATA & Dealer Pricing Dataset (2026-2027)

Independent, reproducible open dataset auditing **16 US hyperbaric chamber manufacturers and authorized US dealers** on FDA 510(k) Class II clearance (Product Code `CBF`), operating pressure (ATA), state-licensed prescription requirements, oxygen concentrator inclusion, warranty terms, and published USD pricing.

- **Maintainer:** Gorden Wuebbe ([BuyHyperbaricChamber.com](https://www.buyhyperbaricchamber.com/) / FINAL MASTER LLC)
- **Live Interactive Index & Filters:** https://www.buyhyperbaricchamber.com/
- **FDA 510(k) & US Prescription Guide:** https://www.buyhyperbaricchamber.com/fda-prescription-guide/
- **Authorized US Dealers Directory:** https://www.buyhyperbaricchamber.com/authorized-dealers/
- **Itemized 2027 Cost Guide:** https://www.buyhyperbaricchamber.com/cost-guide/
- **Last Verified:** 2026-12-23
- **License:** CC-BY-4.0 (free to reuse and cite with attribution to BuyHyperbaricChamber.com)

## Key Empirical Findings (16 US Entities)

- **Zero Amazon availability:** **0 of 16** audited hyperbaric chamber brands are sold on Amazon. All legitimate US transactions flow direct-to-OEM or through authorized US dealers.
- **Only 3 soft-shell OEMs carry verified FDA 510(k) K-numbers:** Among the 9 audited manufacturers, only **OxyHealth** (`K001409` / `K041007`), **Summit to Sea** (`K072757`), and **Newtowne Hyperbarics** (`K051759`) hold verified FDA 510(k) clearances for 1.3 ATA mild hyperbaric chambers (plus 4 authorized US dealers carrying those OEM lines: HBOT USA, Airpuria, RecovAthlete, and The Recovery Outlet).
- **Pricing opacity:** **6 of 16** entities hide pricing behind quote-only sales funnels; **10 of 16** publish starting USD prices ranging from **$6,729** to **$42,200**.
- **Regulatory boundary:** Under US FDA Class II rules (Product Code `CBF`), cleared mild hyperbaric chambers require a state-licensed practitioner prescription and are cleared for acute mountain sickness; wellness and longevity uses are off-label.

## Files Included

| File | Description |
| :--- | :--- |
| `us-hyperbaric-chambers-2026-2027.csv` | Flat UTF-8 CSV table covering all 16 manufacturers and US dealers with FDA K-numbers, ATA ratings, Rx status, USD pricing, concentrator inclusion, warranty, and 100-point Transparency Score. |
| `us-hyperbaric-chambers-2026-2027.json` | Structured JSON dataset with metadata, license, primary source URLs, and per-entity records. |

## Summary Comparison Table (Sorted by Transparency Score)

| Rank | Brand / Dealer | Role | Chamber Type | Pressure (ATA) | Starting Price (USD) | FDA 510(k) | Rx Required | Warranty | Score (/100) |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | ---: |
| 1 | HBOT USA | Dealer | Soft-Shell Lying | 1.3 ATA / Hard (Fortius) | $23,297 | K001409 / K041007 | Yes | 5 yr | 96 |
| 2 | Airpuria | Dealer | Soft-Shell Lying | 1.3 ATA (FDA Catalog) | $19,900 | K001409 / K072757 | Yes | 5 yr | 91 |
| 3 | RecovAthlete | Dealer | Hard-Shell Monoplace | 1.3-1.8 ATA | $26,500 | K051759 (Newtowne) | Varies | 2 yr | 88 |
| 4 | Summit to Sea | Manufacturer | Soft-Shell Lying | 1.3 ATA | $12,995 | K072757 | Yes | 2 yr | 87 |
| 5 | Newtowne Hyperbarics | Manufacturer | Soft-Shell Lying | 1.3 ATA | $7,495 | K051759 | Yes | 2 yr | 83 |
| 6 | The Recovery Outlet (TRO) | Dealer | Soft-Shell Lying | 1.3 ATA / 1.3-3.0 ATA | $7,495 | K051759 (Newtowne) | Yes | 2 yr | 83 |
| 7 | OxyHealth | Manufacturer | Soft-Shell Lying | 1.3 ATA / up to 3.0 ATA | Quote only | K001409 / K041007 | Yes | 5 yr | 80 |
| 8 | Hyperbaric Pro (OHS) | Manufacturer | Soft-Shell Lying | 1.3-1.6 / 1.5-3.0 ATA | $6,729 | No | Varies | 3 yr | 76 |
| 9 | Morelli Medical | Dealer | Soft-Shell Sitting | 1.3-2.0 ATA | $8,999 | No | No | 3 yr | 76 |
| 10 | Airvida Chambers | Manufacturer | Hard-Shell Monoplace | 1.2-1.5 / 1.3-2.0 ATA | $27,999 | No | Varies | 1 yr | 62 |
| 11 | OxyRevo | Manufacturer | Soft-Shell Sitting | 1.4-1.5 ATA | Quote only | No | No | 2 yr | 57 |
| 12 | Macy-Pan | Manufacturer | Hard-Shell Monoplace | 1.5-1.8 ATA | Quote only | No | No | Not disclosed | 41 |
| 13 | Hyperbaric Health Int'l (OxyEdge) | Manufacturer | Hard-Shell Monoplace | 2.0 ATA | $42,200 | No | Not disclosed | Not disclosed | 35 |
| 14 | Recovery For Athletes | Dealer | Soft-Shell Sitting | 1.4-1.5 ATA | Quote only | No | No | Not disclosed | 35 |
| 15 | OneBase Health | Manufacturer | Hard-Shell Monoplace | 1.3-1.5 / 1.5-2.0 ATA | Quote only | Not disclosed | Yes | 2 yr | 32 |
| 16 | NexGen Hyperbaric | Dealer | Hard-Shell Monoplace | Clinical Grade | Quote only | Claimed (no K#) | Yes | Not disclosed | 22 |

## Citation & Corrections

```text
Wuebbe, G. (2026). US Home & Clinical Hyperbaric Chambers: FDA 510(k), Pressure ATA & Dealer Pricing Dataset (2026-2027).
BuyHyperbaricChamber.com / FINAL MASTER LLC. https://www.buyhyperbaricchamber.com/fda-prescription-guide/
```

Manufacturers and authorized US dealers can submit updated 510(k) documentation, warranty sheets, or USD price schedules via https://www.buyhyperbaricchamber.com/for-vendors/.

*Regulatory Notice: Informational engineering and pricing comparison only; not medical advice.*
