<h1 align="center">Certificate Validator</h1>

<h3 align="center">Look up training certificates by number</h3>

<p align="center">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-149ECA?style=flat-square&amp;logo=react&amp;logoColor=white">
  <img alt="Papa Parse" src="https://img.shields.io/badge/Papa%20Parse-CSV-16A085?style=flat-square">
  <img alt="Netlify" src="https://img.shields.io/badge/Netlify-00AD9F?style=flat-square&amp;logo=netlify&amp;logoColor=white">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://svninfraandsolarservices.netlify.app/">Live demo</a> ·
  <a href="#app-preview">App preview</a> ·
  <a href="#csv-format">CSV format</a> ·
  <a href="#run-locally">Quick start</a>
</p>

The app loads a CSV in the browser and looks up a training certificate by its certificate number. A match displays the training, student, roll number, duration, and college from the corresponding row.

## App preview

[![Certificate Validator showing a successful lookup and all six fields from a synthetic certificate](docs/showcase/certificate-match.webp)](docs/showcase/certificate-match.webp)

*Local app running with a synthetic certificate. The student and institution shown are sample data.*

[See the no-match screen](docs/showcase/certificate-no-match.webp)

## How it works

| Step | Behavior |
| --- | --- |
| **Load** | Papa Parse downloads the headerless CSV when the page opens. The input becomes available after the file loads. |
| **Find** | React trims the input and compares certificate numbers without regard to case. |
| **Show** | A match displays the stored details and local validation time. An unknown number returns a no-match message. |

## CSV format

The request path is `/users.csv`. For a local build, create `public/users.csv` with six fields per row in this order.

| Certificate number | Training | Student | Board roll number | Training period | College |
| --- | --- | --- | --- | --- | --- |
| DEMO-2026-001 | Web Development Fundamentals | Avery Demo | DEMO-ROLL-01 | 6 weeks | Example Technical College |

Use UTF-8, keep certificate numbers unique, and quote any field containing a comma. The browser downloads the CSV as a static file, so use synthetic data for demos. [Lookup and field mapping](src/App.js)

## Run locally

```sh
git clone https://github.com/Sushantku1099/certificate-validator.git
cd certificate-validator
npm install
npm install --no-save web-vitals@2.1.4
printf '%s' 'DEMO-2026-001,Web Development Fundamentals,Avery Demo,DEMO-ROLL-01,6 weeks,Example Technical College' > public/users.csv
npm start
```

Open [localhost:3000](http://localhost:3000/) and enter `DEMO-2026-001`. Use `DEMO-404` to see the no-match message.

The checkout contains `public/user.csv` (singular), while the app requests `/users.csv` (plural). The sample file supplies the local request path. The manifest and lockfile disagree on React versions, so this quick start uses `npm install`. The local `web-vitals` install supplies the dependency imported by the CRA scaffold. [Dependency manifest](package.json) · [Metrics module](src/reportWebVitals.js)

## Build and verification

```sh
npm run build
```

The production build goes to `build/`. For Netlify, publish that folder and make sure it contains the intended `users.csv`. Keep the app at the domain root because the CSV URL is root-relative.

The local production build passed after the setup above. Browser checks covered a case-insensitive match with surrounding whitespace, an unknown number, and clearing the form.

## License

[MIT](LICENSE)
