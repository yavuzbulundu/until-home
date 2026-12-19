# Until Home

A daily guessing game about how long shelter pets wait. Every verified round sends a sponsored bowl to a pet the model expects to wait longest.

A demo for the [PetFinder.my AI Fur Good](https://www.kaggle.com/competitions/petfinder-ai-fur-good) hackathon.

**Live demo:** https://yavuzbulundu.github.io/until-home/

## What is in it

- **Daily round.** Ten pets a day, the same ten for everyone. Guess on a timeline when each was adopted, then see the real outcome and the model's odds. A verified round releases one sponsor-paid bowl.
- **Spot the long wait.** Three pets, one of them was still waiting after 100 days. Pick which, then compare with the model's pick.
- **Pledge a bowl.** Pick one of the pets the model expects to wait longest, a daily amount and a cap. The model shows the likely total before you commit. Pledges, checkout and the sponsor are simulated.
- **Check a listing.** A rescuer fills in a profile and gets adoption odds from a 152 KB model that runs in the browser.

## How it runs

Everything is static: `index.html`, `pets.json` (48 sample listings with out-of-fold odds), `model.json` (the exported LightGBM trees) and the photos in `img/`. There is no server, database or API call.

## Model and evidence

LightGBM on 21 profile fields, validated with rescuer-grouped folds on 14,993 listings.

| Model input | Right class | QWK |
| --- | --- | --- |
| Profile only (runs in the browser) | 39.1% | 0.33 |
| Profile + first photo (used for listed pets) | 40.4% | 0.38 |
| Profile + description | 39.0% | 0.32 |
| Profile + photo + description | 40.6% | 0.37 |
| Profile + rescuer's listing count (left out) | 40.4% | 0.35 |

The rescuer's listing count is left out because it counts future listings and would be self-reported in the app.

Checks on rescuers the model never saw:

- **Allocation.** Of the pets in the model's top 5%, 73% really were still waiting after 100 days (top 10%: 67%, top 20%: 60%). Picked at random: 28%.
- **Pledge pricing.** A pledge of RM2 a day capped at 60 days was priced at RM71.60 on average and would really have cost RM71.60. By decile, the price shown was off by RM1.30 on average.
- **Round checks.** Four rules decide whether a daily round earns a bowl. On simulated sessions they count 99.9% of person-like rounds and none from four simple scripts. A script that copies the model 8 times in 10 with person-like pauses gets through, so the money rules do not rely on bot detection. Person-like timings in this test are assumptions.

## Data and licence

Pets and photos come from the PetFinder.my adoption dataset provided for the hackathon and are shown here for judging only. They are not live listings. Code is under the Apache License 2.0.
