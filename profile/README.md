<p align="center">
  <img src="../assets/splitline-social-preview.png" alt="Splitline — Own your training and health data" width="100%" />
</p>

## Repositories

### [Splitline (`splitline-php/splitline`)](https://github.com/splitline-php/splitline)
Self-hosted analytics for running, cycling, and daily health. Brings together your workouts, 3D terrain maps, route weather, recovery metrics, and personal records in one private app.

### [Splitline Ingest (`splitline-php/ingest`)](https://github.com/splitline-php/ingest)
Standalone libraries for `.fit` file parsing, route weather & wind enrichment, best efforts, and wearable sync:

| Package | Packagist | Purpose |
| :--- | :--- | :--- |
| [`splitline/core`](https://github.com/splitline-php/core) | [![Packagist Version](https://img.shields.io/packagist/v/splitline/core)](https://packagist.org/packages/splitline/core) | Shared types, provider contracts, activity classification, and best-effort calculations |
| [`splitline/parsers`](https://github.com/splitline-php/parsers) | [![Packagist Version](https://img.shields.io/packagist/v/splitline/parsers)](https://packagist.org/packages/splitline/parsers) | Binary `.fit` file and `.zip` archive parser |
| [`splitline/weather`](https://github.com/splitline-php/weather) | [![Packagist Version](https://img.shields.io/packagist/v/splitline/weather)](https://packagist.org/packages/splitline/weather) | Historical route weather sampling via Open-Meteo and headwind/crosswind/tailwind math |
| [`splitline/laravel`](https://github.com/splitline-php/laravel) | [![Packagist Version](https://img.shields.io/packagist/v/splitline/laravel)](https://packagist.org/packages/splitline/laravel) | Laravel HTTP, cache, and service provider integration |
| [`splitline/provider-garmin-personal`](https://github.com/splitline-php/provider-garmin-personal) | [![Packagist Version](https://img.shields.io/packagist/v/splitline/provider-garmin-personal)](https://packagist.org/packages/splitline/provider-garmin-personal) | Garmin Connect sync for personal self-hosted use |
| [`splitline/provider-file-import`](https://github.com/splitline-php/provider-file-import) | [![Packagist Version](https://img.shields.io/packagist/v/splitline/provider-file-import)](https://packagist.org/packages/splitline/provider-file-import) | Local `.fit` and `.zip` file importer with SHA-256 deduplication |

> **Want to add a wearable provider (Oura, Polar, Suunto, Wahoo, Coros, Whoop)?** See [`ADDING_A_PROVIDER.md`](https://github.com/splitline-php/ingest/blob/main/ADDING_A_PROVIDER.md) and open a pull request on [`splitline-php/ingest`](https://github.com/splitline-php/ingest).
