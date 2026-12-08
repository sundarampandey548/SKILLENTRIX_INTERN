# Titan Revenue Projection

A revenue projection for Titan, covering FY22 to FY30 and split into five business segments. All figures are in ₹ crore.

## What's in this folder

- `OVERVIEW.pdf`: a one-page summary of the projection and the reasoning behind it.
- `Titan_revenue_Projection.xlsx`: the model.

## How the model works

I worked on each segment separately: jewellery, watches and wearables, eyecare, others, and corporate (unallocated).

- FY22 to FY26 are actuals, typed in directly.
- For each segment, I calculated the growth from one year to the next for FY23 to FY26 and averaged the four numbers. Those averages are in column G.
- For the forecast, each segment grows every year at a rate I picked. Those rates are in column I (I15 to I19).
- Total revenue is the sum of the five segments, so changing one rate moves the total too.
- B24 is the projected CAGR from FY26 to FY30. B27 is the historical CAGR.

## Why the rates are below the averages

The averages show how each segment has grown. They don't show how it will grow. Nobody knows what the market or the company will do over the next four years, so I set every rate a bit below its historical average. I'd rather present a number that gets beaten than one that gets missed.

Jewellery is the main example. It averaged 33.4% over FY23 to FY26, and I used 28%. The other segments follow the same approach:

| Segment | Average, FY23 to FY26 | Growth used |
|---|---|---|
| Jewellery | 33.4% | 28% |
| Watches and wearables | 23.3% | 19% |
| Eyecare | 15.8% | 12% |
| Others | 39.6% | 32% |
| Corporate (unallocated) | 25.8% | 20% |

## Inputs and formulas

The only typed-in numbers are the historical figures and the five growth rates in column I. Everything else is a formula. To test a different scenario, change a rate and the forecast and CAGR update on their own.

## Limits

The model covers revenue only. There are no margins, costs or profit. Each segment also grows at one steady rate for all four years, so it won't show a weak year or a sudden jump.
