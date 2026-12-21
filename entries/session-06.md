# Session 06: Save the Noms

**Dates:** 2026-12-18 to 2026-12-20

## What I built

- [Save the Noms](https://save-the-noms.vercel.app), a food rescue coordination demo with screens for donors, dispatchers, drivers and food providers. [Code](https://github.com/Taresa/save-the-noms).
- Three AI features, each with a person in charge: reading donation messages, suggesting destinations and drafting messages.
- Eval sets for all three.

## What changed from the plan

The Food Rescue Pickup Planner and Dispatch Agent I had planned are replaced on my site by this one app.

## What I learned

- Check the direction of an error, not only the accuracy. In donation intake, no run labeled food as less cold or less perishable than it was.
- A prompt fix can overcorrect. Stopping Haiku from double-counting combined counts made it undercount some loads.
- A test set I write myself probably misses the mistakes I don't think of.

## What I'd do differently

- Have the model return quantity and weight per unit, and do the arithmetic in code.
- Get someone else to label the eval answers.
