# My Health Snapshot

**A patient-facing SMART on FHIR app for preparing for a medical appointment.**

My Health Snapshot brings a patient's key health information onto a single page: allergies, current medications, health conditions, immunizations, the latest lab results, and charts showing how vital signs have changed over time. It is designed to be calm and easy to read, and it is explicit about what the record does *not* contain, so that missing or outdated information is never mistaken for a complete picture.

| | |
|---|---|
| **Live app** | https://adriennatan.github.io/my-health-snapshot/launch.html |
| **Source code** | https://github.com/AdriennaTan/my-health-snapshot |
| **Data** | Synthetic patients from the SMART Health IT R4 sandbox |
| **Technology** | HTML, CSS and JavaScript (no build step), [fhirclient.js 3.0.1](https://docs.smarthealthit.org/client-js/), hosted on GitHub Pages |

---

## Launch instructions

No accounts, keys or settings are required. Everything the app needs is already configured in `launch.html`.

- **Start here:** https://adriennatan.github.io/my-health-snapshot/launch.html
- **Sandbox:** SMART Health IT R4 sandbox (`launch.smarthealthit.org`), opened automatically by the app
- **Launch mode:** patient standalone launch

**Steps**

1. Open the link above. A short "Starting patient sign-in…" message appears, followed by the sandbox's **Patient Login** page.
2. Choose a patient from the drop-down list. **Mrs. Addie Tremblay** is recommended because her record includes blood pressure history, an active medication and lab results. The password field is pre-filled by the sandbox; any value is accepted.
3. Select **Login**.
4. On the **Authorize App Launch** page, review the list of requested permissions and select **Approve**.
5. The browser returns to the app.

**What a successful launch looks like:** a lavender header reading **My Health Snapshot**, the patient's name and date of birth, and six cards: Allergies, Medications, Vital sign trends, Health conditions, Immunizations and Latest available lab results.

**Something to try:** in **Vital sign trends**, switch between **Blood pressure**, **Weight** and **BMI**, and hover over a point on the chart to see its exact value and date.

**Signing out:** **Sign out** (top right) ends the session and returns to the start page. Opening the site's home address without signing in also redirects to the start page. If an error appears at any point, close the tab and begin again from step 1.

---

## Requirement 1: Working app and clear purpose

### The problem

At a new appointment, patients are routinely asked to list their medications, allergies and medical history from memory. Details are easily forgotten or confused, and the information already exists electronically. Trends are also hard to judge from individual readings; a blood pressure value means more when it can be seen alongside the previous five years.

### Intended users

Patients, and caregivers who help manage a family member's care, who want a quick, accurate overview of their health record before a visit.

### What the user can do

- Review allergies, including reactions, criticality and a **High risk** flag where recorded.
- See which medications are currently active, with past and stopped medications available in an expandable list.
- See active health conditions, with resolved conditions available in an expandable list.
- Review immunizations grouped by vaccine, with the date of the most recent dose and the number of doses on record.
- View **interactive trend charts** for blood pressure (systolic and diastolic), weight, BMI, heart rate and height.
- Review the latest available result for each lab test, with its normal range and its age.

### Changes from the starter app

This repository is a fork of the [course starter app](https://github.com/samoanGuy7/Smart-App). The starter began (Week 8) as a sign-in page showing the patient's name, gender, birth date and age. By Week 10 it listed the patient's problems, allergies, medications, immunizations and up to 20 observations as plain lists, and could share an International Patient Summary through a SMART Health Link and QR code.

My Health Snapshot keeps the starter's sign-in approach (`FHIR.oauth2.authorize()` in `launch.html`, `FHIR.oauth2.ready()` in `index.html`) and rebuilds the record page:

1. **Honest handling of missing data.** In the starter, an empty search and a failed request both display "None recorded". This app distinguishes "no records were returned" from "this section could not be loaded", and never presents an empty result as the patient having none (see Requirement 4).
2. **Current versus past.** The starter lists every medication and condition regardless of status. This app separates active items, marked with green status tags, from stopped or resolved ones.
3. **Vital sign trend charts** (new). Interactive charts of blood pressure (systolic and diastolic), weight, BMI, heart rate and height over time.
4. **A lab results table.** The latest result for each test, with its normal range, date and age, and an amber **Older result** flag for anything more than a year old. The starter lists up to 20 observations in server order with unrounded values.
5. **More complete records.** The app follows each Bundle's `next` link to retrieve additional pages, where the starter reads only the first 20 records of each type.
6. **Readability.** Values rounded to a sensible precision, allergy reactions and criticality shown, repeated prescriptions combined, and vaccine doses grouped.
7. **A redesigned interface** with a calm lavender palette and traffic-light status colours.

The starter's health link and QR code feature is not included in this version (see Requirement 6).

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox, `https://launch.smarthealthit.org/v/r4/sim/{launch settings}/fhir` (FHIR R4, synthetic data).

### Resources requested

All requests are read-only `GET` searches limited to the signed-in patient (`{id}`).

| Card | FHIR request | How the app uses the response |
|---|---|---|
| Patient header | `Patient/{id}` | Name, date of birth, calculated age, sex and city |
| Allergies | `AllergyIntolerance?patient={id}` | Substance, reactions, criticality and clinical status. Records marked `entered-in-error` or `refuted` are excluded. |
| Medications | `MedicationRequest?patient={id}&_count=100` | Separated into active and past orders; repeated past prescriptions are combined by name |
| Health conditions | `Condition?patient={id}&_count=100` | Separated into active and resolved/inactive conditions, with start and end dates |
| Immunizations | `Immunization?patient={id}&_count=100` | Grouped by vaccine to show the most recent dose and total doses |
| Vital sign trends | `Observation?patient={id}&category=vital-signs&_sort=-date&_count=200` | Plotted by LOINC code: blood pressure from its systolic (8480-6) and diastolic (8462-4) components, weight (29463-7), BMI (39156-5), heart rate (8867-4) and height (8302-2) |
| Lab results | `Observation?patient={id}&category=laboratory&_sort=-date&_count=60` | The latest result for each test, with its value, normal range, date and age |

### How the resources connect

The patient's ID is supplied by the SMART launch (see Requirement 3) and is available in the code as `client.patient.id`. Every clinical resource stores a reference back to its patient, such as `"subject": {"reference": "Patient/abc123"}`, so adding `patient={id}` to each search returns only that patient's records. The app never searches across patients.

The sandbox stores blood pressure under two different panel codes (the current `85354-9` and the older `55284-4`). To handle both, the app identifies blood pressure readings by their systolic and diastolic components rather than by the panel code.

### Where this happens in the code

All data handling is in `index.html`:

- `loadEverything()` sends all of the requests in parallel, so a failure in one card does not affect the others.
- `search()` wraps `client.request()` and follows each Bundle's `next` link to retrieve additional pages.
- `renderPatient()`, `renderAllergies()`, `renderMedications()`, `renderConditions()`, `renderImmunizations()`, `renderVitals()` and `renderLabs()` turn each response into its card.
- `buildSeries()` and `lineChart()` convert vital-sign Observations into the trend charts.

---

## Requirement 3: SMART workflow and settings

The app uses the **fhirclient.js** library (version 3.0.1). The library carries out the individual protocol steps; the sequence below describes what happens at each stage.

### Authorization walkthrough

1. **The user opens `launch.html`.** This is a *standalone* launch: the app is started directly by the user rather than from inside an electronic health record.
2. **`FHIR.oauth2.authorize()` is called** with the client ID, scopes, redirect URI and FHIR server address (`iss`).
3. **Discovery.** The library reads `{iss}/.well-known/smart-configuration` to find the sandbox's authorization and token endpoints.
4. **Preparation and redirect.** The library generates a PKCE `code_verifier` and its hashed `code_challenge`, plus a random `state` value, stores them in the tab's `sessionStorage`, and redirects the browser to the authorization endpoint.
5. **Sign-in, patient selection and approval** take place on the sandbox's own pages.
6. **The sandbox redirects back** to the registered redirect URI, `index.html?code=…&state=…`. The `code` is a short-lived, single-use authorization code.
7. **`FHIR.oauth2.ready()`** runs in `index.html`. It confirms that `state` matches, then sends the authorization code and the original `code_verifier` to the token endpoint. The sandbox returns an **access token** together with the selected patient's ID.
8. **Authorized requests.** `ready()` returns a `client` object. Every `client.request()` call includes the header `Authorization: Bearer {access token}`, which the FHIR server checks before returning data.

### Configuration

**Launch type: patient standalone.** The SMART Health IT sandbox reads its launch settings from an encoded list in `launch.html` (`launchOptions`), where the value `3` selects a patient standalone launch and PKCE is enabled. The server information comes from the `iss` value set in `launch.html`. The launch context (which patient was selected) is returned by the sandbox with the access token.

**FHIR server base URL (`iss`):** `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`, defined as `sandboxIss` in `launch.html`. The app discovers the server's SMART authorization configuration from `{iss}/.well-known/smart-configuration`.

**Client ID:** `my_health_snapshot`. The client ID is the app's public name, which tells the authorization server which application is asking for access. It is not secret and appears in the browser's address bar during sign-in. A **client secret** would be a private password for the app itself; this app does not use one, because code running in a browser cannot keep a secret. PKCE protects the code exchange instead. An **access token** is different again: a temporary credential issued only after the user signs in and approves access, and used to authorize each data request.

**Scopes:**

| Scope | Meaning | Why the app needs it |
|---|---|---|
| `openid`, `fhirUser` | Identify the person who signed in | Standard identity scopes for a SMART sign-in |
| `launch/patient` | Ask the sandbox to select a patient and return their ID | Every request is limited to one patient |
| `patient/Patient.read` | Read the selected patient's demographic record | Patient header |
| `patient/AllergyIntolerance.read` | Read that patient's allergies | Allergies card |
| `patient/MedicationRequest.read` | Read that patient's medication orders | Medications card |
| `patient/Condition.read` | Read that patient's conditions | Health conditions card |
| `patient/Observation.read` | Read that patient's observations | Vital sign charts and lab results |
| `patient/Immunization.read` | Read that patient's immunizations | Immunizations card |

All scopes are read-only and limited to the selected patient. The server may grant fewer scopes than requested. If a scope is not granted, the related request fails with a 401 or 403 response; that card explains that permission was not granted, and the rest of the page continues to work.

**Redirect URI:** `index.html`, which fhirclient.js expands to `https://adriennatan.github.io/my-health-snapshot/index.html`. After approval, the authorization server sends the browser to this address with the authorization code. The address must match the app's registered configuration, so that an authorization code can only be delivered to the genuine app and not to another site. The SMART Health IT sandbox is a testing environment and accepts any client ID and redirect URI without prior registration; a production authorization server would reject a redirect URI that does not match the app's registration.

**Starting authorization:** `FHIR.oauth2.authorize()` in `launch.html` (steps 2–4 above).

**Completing authorization:** `FHIR.oauth2.ready()` in `index.html` (steps 7–8 above).

---

## Requirement 4: Accurate and understandable information

The app's main principle is to report only what the server returned, and to say clearly when information is missing, unavailable or old.

| Situation | What the user sees |
|---|---|
| A detail is missing from a record | **Not recorded**, for example an allergy with no reaction listed |
| A search returns no records | An amber note: "No allergy records were returned for this patient. This does not mean there are none: the record may be incomplete." An empty allergy list is never shown as "no known allergies". |
| The record explicitly states "no known allergies" | Shown as a recorded statement, with its date. Only a record coded this way (SNOMED CT 716186003 or 409137002) is described like this. |
| No medications are marked active | A note that no *active* orders were returned, advising the user to confirm with their care team rather than assume no medications are taken |
| A request fails | A red message explaining whether permission was not granted (401/403) or the server could not be reached, and that the section is unavailable. Other cards still load. |
| Results are more than a year old | Each lab result and vital-sign summary shows its date and age (for example "6 years ago"). Results older than a year receive an amber **Older result** tag, and the card notes that they may not reflect current health. |
| Records marked `entered-in-error` or `refuted` | Not displayed |

**Colour meanings.** Status colours follow a traffic-light pattern so that meaning is clear at a glance: **green** marks active items, **amber** marks missing, incomplete or outdated information, and **red** is reserved for high-risk allergies and errors. The rest of the interface uses a soft lavender palette so that these colours stand out.

**Limitations of what is displayed**

- The lab card shows the latest result for each test (up to 15 tests) drawn from the 60 most recent lab records.
- Charts use up to 600 vital-sign records and cover five measurement types only.
- Values are shown in the units recorded by the server; units are not converted.
- Displayed numbers are rounded (vital signs to one decimal place, lab values to two).
- A footer on every page explains that the information may be incomplete and is not medical advice.

---

## Requirement 5: Responsible development

**Synthetic data.** The app connects only to the SMART Health IT sandbox, which contains synthetic patients generated by the Synthea tool. No real patient information appears in the app, the repository, the README or the demonstration recording. The header displays a "Synthetic test data" label at all times.

**Secret protection.**

- The repository contains no passwords, access tokens or client secrets. The client ID, scopes and sandbox address in the code are public configuration values.
- The access token is created only at sign-in and is held by fhirclient.js in the browser tab's `sessionStorage`. It is never written to the code, saved to a file or displayed on the page. **Sign out** clears it, and it is discarded when the tab is closed.
- The demonstration recording does not show token values or browser storage.
- Text from FHIR records is escaped before it is displayed, so record content cannot run as code on the page.

**Access.** Only read scopes are requested. The app cannot create, change or delete any record.

**Limitations**

- The app has been tested only with the SMART Health IT sandbox using a patient standalone launch. EHR launch and other FHIR servers have not been tested.
- It shows only what the connected server holds; records from other providers will not appear.
- It does not interpret results, check for drug interactions or give medical advice.
- Access tokens expire. After expiry, the user must sign in again.
- Search results are limited to a set number of pages per card, as described under Requirement 4.

---

## Requirement 6: Not applicable

Requirement 6: Not applicable. The app is patient-facing but does not include a "Kill the Clipboard" component. The starter's IPS summary, SMART Health Link and QR code feature was not carried into this version.

---

## Project files

| File | Purpose |
|---|---|
| `launch.html` | Start page. Holds the SMART configuration and calls `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and main app. Calls `FHIR.oauth2.ready()`, requests the FHIR data and displays it. |
| `README.md` | This document |
| `health.html` | Hosting check from the course starter. It confirms the site is being served. |
| `.nojekyll` | From the course starter. Tells GitHub Pages to serve the files exactly as they are. |
| `prompts/` | The course's Week 9 exercise prompt, included with the starter |

This repository is a fork of the [course starter app](https://github.com/samoanGuy7/Smart-App). Its commit history begins with the starter's commits, followed by the changes for My Health Snapshot.

## References

- SMART App Launch: https://hl7.org/fhir/smart-app-launch/
- FHIR R4 specification: https://hl7.org/fhir/R4/
- fhirclient.js documentation: https://docs.smarthealthit.org/client-js/
- SMART Health IT sandbox: https://launch.smarthealthit.org/
