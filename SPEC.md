# SPEC — Quoting Module v1

## Scope (Phase 1 only)
Deliver the quoting module with:
- Pure pricing engine: `priceQuote(input, config) -> QuoteResult` (no DB/UI/side effects)
- Quote persistence + immutable versioning (every save = new QuoteVersion; never overwrite)
- Minimal UI to enter inputs, compute preview, save new version, list versions, export PDF
- Deterministic tests

## Non‑negotiable requirements
- Target net margin default: **45%** (0.45), configurable
- No minimum sell price rules
- Must include finishing flag: `finishing.offlineFinishingInvolved` (boolean)
- Must include outside buyouts inputs for quantity tiers 4 and 5
- PDF export: html2pdf.js CDN is acceptable
- Press speed defaults to **85% of max**, but must be adjustable
- Must support increasing/decreasing speed assumptions for estimating

## Press defaults (configurable)
Konica Minolta C 3070 L:
- Max speed 8.5x11: 70 sheets/min
- Max speed 11x17 up to 13x19: 35 sheets/min
- Default operating speed factor: 0.85

## Data contracts

### QuoteInput (TypeScript interface)
```ts
export type SheetSize = "8.5x11" | "11x17";

export interface QuoteInput {
  jobName: string;
  sheetSize: SheetSize;

  // Up to 5 quantity tiers (1..5). Use 0 for unused tiers.
  quantities: [number, number, number, number, number];

  // Estimated press sheets to run for each quantity tier
  runSheetsByQty: [number, number, number, number, number];

  // Optional direct materials cost per tier (paper, plates, etc.)
  materialsCostByQty?: [number, number, number, number, number];

  // Outside buyouts specifically for qty tiers 4 and 5 (if used)
  outsideBuyouts?: { qty4?: number; qty5?: number };

  finishing: { offlineFinishingInvolved: boolean };

  // Overrides (optional)
  targetNetMargin?: number;   // default 0.45
  speedFactor?: number;       // default from config (0.85)
}
```

### QuoteResult (TypeScript interface)
```ts
export interface CostBreakdown {
  materials: number;
  press: number;
  finishing: number;
  outsideBuyouts: number;
  totalCost: number;
}

export interface TierResult {
  qtyTier: 1 | 2 | 3 | 4 | 5;
  quantity: number;
  runSheets: number;
  timeMinutes: number;
  cost: CostBreakdown;
  sellPrice: number;
  netMargin: number; // (sell - cost) / sell
}

export interface QuoteResult {
  assumptions: {
    sheetSize: "8.5x11" | "11x17";
    maxSheetsPerMinute: number;
    speedFactorUsed: number;
    targetNetMarginUsed: number;
  };
  tiers: TierResult[];
}
```

## Pricing rules (v1)
- Time estimate per tier:
  - `effectiveSheetsPerMinute = maxSheetsPerMinute * speedFactorUsed`
  - `timeMinutes = runSheets / effectiveSheetsPerMinute`
- Press cost per tier:
  - `press = (timeMinutes / 60) * pressRatePerHour`
- Finishing cost per tier:
  - If `offlineFinishingInvolved` is true, add `offlineFinishingBaseCost + offlineFinishingRatePerHour * (timeMinutes/60)`
  - Otherwise, 0
- Outside buyouts per tier:
  - Tier 4 uses `outsideBuyouts.qty4` if provided
  - Tier 5 uses `outsideBuyouts.qty5` if provided
- Sell price from target net margin:
  - `sell = totalCost / (1 - targetNetMarginUsed)`
- Rounding:
  - Costs rounded to 2 decimals; sell price rounded to 2 decimals
  - Net margin computed from rounded sell + rounded total cost

## Quote versioning rules
- `Quotes` is the parent record
- `QuoteVersions` stores immutable snapshots:
  - `inputJson` = the exact QuoteInput used
  - `resultJson` = the exact QuoteResult returned

## Out of scope (Phase 1)
- Full CRM (beyond optional customerId field)
- Job ticketing / production scheduling
- Advanced permissions / audit logs beyond basic createdAt fields
