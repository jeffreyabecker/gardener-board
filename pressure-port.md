# The pressure port

The fittings that carry chamber pressure through the box wall to U4's barb: a bulkhead, a change
from the 5 mm ID hose to the board's 2.5 mm ID, and the tube. Prices are Amazon's, November 2026.

## Shopping list

| Part | Listing | Qty | Price |
| --- | --- | --- | --- |
| Bulkhead | PATIKIL 3/16" hose ID barb thru-bulk, M8 thread, with nuts and silicone washers — [B0DKCP8RQW](https://www.amazon.com/dp/B0DKCP8RQW) | 10 | $9.99 |
| Reducer | HEROFFIX 3/32" to 3/16" hose ID reducing coupler, plastic — [B0DDSW3BHB](https://www.amazon.com/dp/B0DDSW3BHB) | 5 | $6.49 |
| Tube | DMiotech silicone, 2.5 mm ID x 4 mm OD, 6 ft — [B0DMP15ZWS](https://www.amazon.com/dp/B0DMP15ZWS) | 1 | $5.79 |

**$22.27**, and the ten bulkheads match the enclosure's ten boxes. The bulkhead's 3/16" barbs take
the 5 mm ID hose, the reducer's 3/32" end takes the 2.5 mm tube, and both sit on the inside, so no
5 mm tube is needed. For a 1/4" ID hose instead: bulkhead
[B08SC4ZXJ2](https://www.amazon.com/dp/B08SC4ZXJ2) $13.99 and reducer
[B0DDSXSPJT](https://www.amazon.com/dp/B0DDSXSPJT) $6.99.

## Hookup

```
 the chamber's 5 mm ID hose                                  outside
        │
        ╞  push-fits the bulkhead's 3/16" outer barb
        │
────────┼─────────────────────────────────────────────────────  end panel, 8 mm hole
        │                                                     inside
    ╔═══╧═══╗  bulkhead, M8 thru-bulk, nut and silicone washer each side
    ║ 3/16" ║  a 3/16" barb on each face
    ╚═══╤═══╝
        │
    ╔═══╧═══╗  reducer, plastic
    ║ 3/16" ║  the 3/16" end takes the bulkhead's inner barb
    ║ 3/32" ║  the 3/32" end takes the tube
    ╚═══╤═══╝
        │
        ╞  2.5 mm ID x 4 mm OD silicone tube, kept short
        │
    ╔═══╧═══╗  U4, WF100E
    ║ barb  ║  its reference hole stays open
    ╚═══════╝
```

The wall crossing is the only joint that leaves the box, and the reducer and the tube both sit on the
inside of it, so no 5 mm tube is needed. The 1/4" hose variant swaps the top two blocks — the 1/4"
bulkhead and a 1/4" to 3/32" reducer — and leaves the rest of the chain as drawn.

## Gotchas

- **The end panel is held by the lid alone**, so a tug on the hose can pop it. Strain-relieve the
  hose, or put the port in a fixed side wall.
- **8 mm hole** for the M8 thread, and check the panel's thickness against it before drilling.
- **Vacuum seals itself**: clamps are for pull-off, not for sealing.
- **Keep the 2.5 mm run short**, because thin-wall silicone collapses at depth.
- **The WF100E's reference hole stays open** — it is a gauge part.
- **Port at the sensor's end**, away from the antenna.
- **Barbs are bought by hose ID, push-fits by tube OD**, and mixing the two is the usual wrong
  order.
- **Opaque tube is unconfirmed** for the WF100E. If its datasheet carries the light warning the POC
  sensor had, black PU 4 x 2.5 mm is [B07RKX9RHW](https://www.amazon.com/dp/B07RKX9RHW).
