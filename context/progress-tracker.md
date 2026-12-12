# Progress tracker

## 2026-12-13

- Updated the GitHub About description, eight topics, and Netlify link. Reworked the README and captured successful and unsuccessful lookups from the local app with a synthetic certificate record.
- The current checkout requests `/users.csv` but tracks `public/user.csv`. The published Netlify site returned HTTP 200 with a CSV response at the plural path. Used a temporary sample file for local verification.
- Clean install with `npm ci` failed on the React lockfile mismatch. The production build passed after `npm install` and a local `web-vitals@2.1.4` install. Browser checks passed for a case-insensitive match, an unknown certificate number, and clearing the form.
- This documentation commit skips Netlify deploys so it does not replace the working dataset path on the live site. A future app deployment should verify the dependency manifest and the intended CSV filename.
