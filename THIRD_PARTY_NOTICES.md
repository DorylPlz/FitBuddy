# Third-party notices

## Yuhonas Free Exercise DB

- **Source:** [yuhonas/free-exercise-db](https://github.com/yuhonas/free-exercise-db)
- **License:** [The Unlicense](https://github.com/yuhonas/free-exercise-db/blob/main/LICENSE.md); the repository describes the dataset as public domain.
- **Planned use:** Bundle selected exercise records and their JPG pose images inside FitBuddy for offline use.
- **Attribution:** The Unlicense does not require attribution. Keep this source and license record for provenance; optional in-app credit is welcome.

The upstream dataset contains 800+ exercises and still JPG images, commonly two poses per exercise. It does not provide animated GIFs: the upstream web gallery cycles between available stills after user input. FitBuddy must present these as reference poses, not as continuous-motion video or GIF.

Before importing assets, pin the upstream commit and retain the license/provenance with the asset inventory. Localize exercise names and instructions for FitBuddy's English, Spanish, and Portuguese interface; do not fetch exercise content at runtime.

