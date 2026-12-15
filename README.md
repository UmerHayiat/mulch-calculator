# Mulch Calculator

Free tool: [The Yield Grid](https://theyieldgrid.com/mulch-calculator/)

Work out mulch volume in cubic feet and cubic yards, retail bag counts, hauling weight and bulk-versus-bagged cost — with ANSI A300 depth limits and a settling buffer built in.

## How the calculation works

Base volume is `area x depth in inches / 12` (cubic feet). Total volume adds the settling buffer: `total = base x (1 + settling / 100)`. Bulk volume is `total cubic feet / 27` cubic yards, and bags needed is the ceiling of `total cubic feet / bag size in cubic feet` — bags always round up, never down.

Metric inputs normalize first: 3.280839895 converts metres to feet, 0.3937007874 converts centimetres to inches, 10.7639104167 converts square metres to square feet, and 0.764554857984 converts cubic yards to cubic metres.

## Worked examples

**200 sq ft bed at 3 inches.** Base volume is 200 x 3 / 12 = **50.0 cubic feet**. With the default 10% settling buffer that is **55.0 cubic feet**, or 55 / 27 = **2.04 cubic yards** bulk. In 2-cubic-foot retail bags: ceil(55 / 2) = **28 bags**.

**100 sq ft at 2 inches.** Base is 100 x 2 / 12 = 16.67 cubic feet; with 10% settling, **18.33 cubic feet** = **0.68 cubic yards** — a bagged job, not a bulk delivery.

## Depth and hauling thresholds

- Under 2 inches: caution — insufficient for weed suppression.
- 2 to 3 inches: optimal band.
- Over 4 inches: arborist danger warning — root suffocation risk (ANSI A300).
- Loads over 1,800 pounds or 2.0 cubic yards trigger the half-ton hauling payload alert.
- Settling buffer options: 0, 5, 10 (default), 15 and 20 percent. Weed barrier fabric adds 10 percent seam overlap (area x 1.10). Wet mulch can weigh 30 to 50 percent more than nominal density — plan the truck bed accordingly.
