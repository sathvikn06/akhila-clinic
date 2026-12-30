# Akhila Poly Clinic | Informational website

A lightweight, single-page website presenting a clinic's general information. This repository contains the original static website, rather than an appointment-management system.

## Features

- Clinic welcome section, timings, services and doctor information.
- A simple open/closed indicator calculated from the visitor's device clock.
- Contact section with an embedded map.
- Responsive layout using HTML, CSS and JavaScript.

## Run locally

No dependency installation or build system is required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Optionally serve it locally with Python:

```sh
git clone https://github.com/sathvikn06/akhila-clinic.git
cd akhila-clinic
python -m http.server 8000
```

Open `http://localhost:8000`. Python is optional; opening the file directly is enough for basic inspection. External fonts and the embedded map may require internet access.

## Architecture and maintenance

All page content, styling and the clock-based status script are located in `index.html`. The displayed status is calculated from the visitor's local time, not a live clinic availability service. The existing script evaluates the status on page load. It does not account for every schedule exception, closure or holiday.

## Deployment

A static host can serve the repository's `index.html` directly. Configure the chosen host to serve the root folder; no backend is needed for this informational page. The clinic should review public-facing information and approve any imagery before publishing.

## Acceptance checklist

- Check layout on a phone and desktop.
- Confirm the timings and public-facing clinic information with authorized staff.
- Review the status indicator at opening/closing boundaries and compare it to actual confirmed hours.
- Verify contact links and map behavior, including when an external service is unavailable.

This is a documentation review; the checks above have not been executed.

## Privacy, support and reuse

This website is informational and is not medical advice or a live booking confirmation system. Do not commit patient records, prescriptions, private contact lists, or other personal information. Report website defects through the repository's issue tracker if enabled, without including sensitive data.

No separate LICENSE file was found at the repository root during this review. Confirm permissions before redistributing the code or clinic assets.
