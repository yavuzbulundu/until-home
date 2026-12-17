# Until Home

Guess how long a shelter pet waits. Then feed the ones who wait longest, one bowl a day, until they are adopted.

A demo for the [PetFinder.my AI Fur Good](https://www.kaggle.com/competitions/petfinder-ai-fur-good) hackathon.

**Live demo:** https://yavuzbulundu.github.io/until-home/

## What is in it

- **Play.** A daily round of ten pets. Guess on a timeline when each was adopted, then see the real outcome and the model's odds.
- **Pledge a bowl.** Pick a long-waiting pet, a daily amount and a cap. The model shows the likely total before you commit. Pledges, checkout and the sponsor are simulated.
- **Check a listing.** A rescuer fills in a profile and gets adoption odds from a 139 KB model that runs in the browser.

## How it runs

Everything is static: `index.html`, `pets.json` (48 sample listings with out-of-fold odds), `model.json` (the exported LightGBM trees) and the photos in `img/`. There is no server, database or API call.

## Model

LightGBM on 22 profile fields, validated with rescuer-grouped folds on 14,993 listings.

| Model input | Right class | QWK |
| --- | --- | --- |
| Profile only (runs in the browser) | 40.3% | 0.34 |
| Profile + first photo | 41.9% | 0.39 |
| Profile + description | 40.1% | 0.34 |
| Profile + photo + description | 41.7% | 0.39 |

## Data and licence

Pets and photos come from the PetFinder.my adoption dataset provided for the hackathon and are shown here for judging only. They are not live listings. Code is under the Apache License 2.0.
