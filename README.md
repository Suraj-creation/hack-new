<p align="center">
  <img src="docs/readme/project-art.webp" alt="Village employment helpdesk with two linked voice tokens" width="220">
</p>

<h1 align="center">SAHAYOG Village Sathi Prototype</h1>

<p align="center"><strong>Explore how rural workers can navigate employment programs through a bilingual voice interface.</strong></p>

This SAHAYOG iteration pairs a React prototype with requirements for MGNREGA work allocation, attendance, and worker support. It documents how SAATHI extracts conversation context and passes it to decision-support modules, with a separate design for location-based attendance checks.

## Inspect the integration

The [SAATHI integration guide](SAATHI_ML_INTEGRATION_GUIDE.md) explains conversation processing, work-allocation explanations, and risk signals. The [integration service](Sahyog/services/saathiMLIntegration.ts) and [ML engine](Sahyog/services/mlEngine.ts) show how those calls are structured. The [attendance design](AUTOMATED_ATTENDANCE_SYSTEM.md) describes its geographic check-in and verification flow.

## Run the browser prototype

```sh
cd Sahyog
npm ci
npm run dev
```

Open the URL printed by Vite. For optional providers and integrations, see the [setup guide](SETUP_GUIDE.md). The materials describe a prototype for discussion and testing.

## Author

**Repository maintainer** [Suraj Kumar](https://github.com/Suraj-creation).
