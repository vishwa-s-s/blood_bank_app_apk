# BloodConnect V8

A responsive Thoothukudi district blood-centre directory and educational web application prototype. This is the complete browser source, written in HTML, CSS and vanilla JavaScript, not a native Android APK.

## Run locally

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8080
```

Then visit http://localhost:8080.

## Demo features

- Standalone role selector with User, Donor, Staff and Hospital demo sign-in.
- Role-specific dashboard and logout.
- 66 blood type and subgroup choices.
- Town and blood-type filtering of fictional opted-in donors.
- Fictional donor registration and appointment, sample stock and sample request workflows.
- Responsive mobile/laptop layout, accessible labels and reduced-motion support.

## Important safety and privacy limitations

This is a student demonstration only. Never use it for emergency medical care, live blood availability, donor contact or transfusion decisions. Directory entries are dated public reference records, not proof of current licensing. All donor identities, requests, stock counts and registration details are simulated. Browser localStorage and sessionStorage are used; role gating is not secure authentication. Real deployment requires secure backend authentication, authorization, verified donors/centres, consent and clinical validation. No real patient data should be entered.

## Files

- `index.html`: application shell
- `app-v8.js`: user interface and local demo logic
- `style-v8.css`: responsive styling and animations
- `data.js`: public directory snapshot for Thoothukudi district

Directory references: [e-RaktKosh](https://eraktkosh.mohfw.gov.in/), [CMCHIS](https://cmchistn.com/). Blood group nomenclature reference: [ISBT](https://blooddatabase.isbtweb.org/database).
