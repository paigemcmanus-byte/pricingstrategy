# SealSkin Pricing & Cost Laboratory

A browser-only interactive pricing and cost model for the proposed SealSkin portable brush-on liquid bandage. All student inputs persist in local storage. The Mission 1 competitor snapshot and published benchmark references are bundled locally; no API, server, database, API key, or login is required.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

## GitHub Pages

The included workflow builds and deploys the Vite `dist` folder on pushes to `main`. In the target repository, enable **Settings → Pages → Build and deployment → GitHub Actions**. The workflow automatically uses the repository name as the Vite base path.

The Mission 3 repository is https://github.com/paigemcmanus-byte/pricingstrategy.git, supplied by the student after Mission 2’s setup was checked. The original venture repository was identified from the local Git remote as https://github.com/AcademicCat16/complex-website.git. The original live website URL was not verified and remains blank. The Business Overview screen includes editable fields for these links; values are saved with the local working model and included in the confirmed report. No venture website is modified by this project.

## Model notes

- Competitor observations are a static, partially verified snapshot researched 2026-12-01. Headline statistics use three 0.3 fl oz offers; a 1 fl oz Walgreens offer is shown separately. Prices are not normalized per ounce.
- Formula/manufacturing, insurance, logistics, testing, labor, storage, administration, launch inventory and creative amounts are explicitly illustrative planning inputs, not quotes or industry averages.
- Startup cash remains separate from recurring monthly operating break-even.
- Sales volume is an assumption, not a forecast. Price sensitivity holds volume constant.
- Financial evaluation labels describe modeled conditions, not the probability of business failure.
- Browser storage can be erased or unavailable on another device. Export the working configuration for backup.

## Deployment status

Repository destination: https://github.com/paigemcmanus-byte/pricingstrategy.git. GitHub Pages is configured in workflow mode. The first workflow run began before Pages was enabled and failed at its configuration step; this follow-up push triggers a fresh deployment. Verify the live site and both student downloads after the workflow succeeds.
