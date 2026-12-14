# ArogyaSathi

### Precision Healthcare with AI Health Assessment and Emergency Care

**Track:** HealthTech · **Stage:** Round 1 idea

![ArogyaSathi overview](assets/project-overview.svg)

> **One app to understand health reports, reach a doctor, control record sharing, and find emergency care.**

## The problem

Medical records are scattered across hospitals. When someone falls ill away from home, the treating doctor may lack their history. Families struggle to find a nearby hospital with an available bed, while rural patients face language and travel barriers.

## Our idea

**ArogyaSathi** is a proposed mobile app connecting patients, doctors and participating hospitals. The patient can photograph a report or describe symptoms. AI gives a plain-language explanation and suggests when to seek care; an authorized doctor reviews cases that need clinical judgment. Patients control access to their records. In an emergency, the app helps find a suitable hospital and contact family.

![Illustrative patient, doctor and emergency screens](assets/app-screens.svg)

### Main features

| Feature | What it does |
| --- | --- |
| **AI health assistant** | Explains reports and symptoms in simple language; flags uncertain or concerning cases for a doctor. |
| **Doctor review** | Lets an authorized doctor examine the original information and send a verified reply. |
| **Patient-controlled records** | Requests specific, time-limited access and shows an access history. |
| **Emergency help** | Finds nearby participating hospitals, shows their last reported bed status, and shares approved details and location. |
| **Hospital dashboard** | Helps staff update beds, manage pending doctor reviews and record attendance. |
| **Local-language support** | Offers Telugu, Hindi and English text and voice. |

### What the phone does

**Camera** captures reports and relevant images. **Voice** lets patients speak and hear information in their language. **GPS** finds nearby care and shares an approved emergency location. **Notifications** deliver doctor replies and alerts. A protected **offline emergency summary** could remain accessible on a weak network; lightweight on-device OCR is a later technical goal.

## Five roles

| Role | Main use |
| --- | --- |
| Patient | Assessment, records, consent and emergency help |
| Doctor | Review assigned cases and reply |
| Hospital in-charge | Manage beds, cases and staff attendance |
| Citizen | Find public hospital information and request help |
| Super admin | Onboard hospitals, manage permissions and inspect audit logs |

**Public users cannot browse patient cards.** A hospital receives patient information only through an authorized sharing flow.

## Example journey

1. A patient photographs a lab report and receives an explanation in Telugu.
2. A doctor reviews the original report and confirms or corrects the advice.
3. The patient grants a hospital limited access to relevant records.
4. If urgent help is needed, the app shows hospitals with recently reported bed availability and helps alert a chosen contact.

![Proposed ArogyaSathi architecture](assets/architecture.svg)

## How we would build it

| Part | Proposed technology |
| --- | --- |
| Mobile app | Flutter |
| Backend and permissions | FastAPI |
| Data and uploaded files | PostgreSQL and protected object storage |
| Report assistance | OCR and evaluated AI models with doctor review |
| Location and alerts | Maps, GPS and push notifications |
| Health record exchange | ABDM sandbox first; approved integration only in a later phase |

**First prototype:** three working flows using sample data: patient uploads a report and sees an AI explanation; doctor reviews and replies; user finds a hospital using clearly labelled simulated bed data. Consent controls, ambulance integration and ABHA connectivity follow after testing and partner access.

## Safety and privacy

AI suggestions are **not a diagnosis or prescription**; clinical decisions belong to qualified professionals. Bed counts are facility reports, not guaranteed reservations. The prototype uses synthetic patient data. A real deployment would need clinical validation, secure role-based access, patient consent, partner agreements and review of applicable privacy rules. ABDM's sandbox provides a path to test integration before any production connection. [ABDM integration guidance](https://abdm.gov.in/strapicms/uploads/HIP_HIU_Guidelines_f85df336ec.pdf) · [Official DPDP Rules](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf)

**Status:** This is a concept README with illustrative screens and architecture, not a deployed medical app.
