# MedSync

**Healthcare appointment scheduling · PHP · MariaDB · HTML/CSS · Apache**

I built MedSync to explore how a patient could book a visit across multiple clinics from one portal. The prototype lets a test user register, sign in, choose a clinic and doctor, and save an appointment.

![MedSync walkthrough from account creation through booking confirmation with fictional data](medsync-demo.gif)

*Reconstructed walkthrough using fictional details. The original prototype ran locally in XAMPP.*

## What I built and tested

| Step | What happens in the prototype |
| --- | --- |
| Register | PHP hashes the password before saving the account. |
| Sign in | A parameterized query looks up the username. PHP verifies the submitted password against the stored hash. |
| Choose a visit | The scheduling form offers five clinic locations, three sample providers, a date, and a time. |
| Save the booking | A parameterized insert saves the booking in MariaDB. The app shows a confirmation after the insert succeeds. |

## How I checked the booking

The dashboard uses sample content, so its “Next Appointment” card couldn’t tell me whether the booking worked. During local testing, I checked the saved appointment directly in MariaDB after submitting the form.

When the original tables became inaccessible, I rebuilt a separate two-table demonstration database for accounts and appointments. That let me test the registration, sign-in, and booking workflow again with fictional data.

## Design and scope

I documented stakeholder needs, functional requirements, use cases, and data flows. The design included a five-entity data model and a proposed three-tier cloud architecture. The local prototype covered a smaller workflow. Cloud hosting and automated reminders remained design proposals.

Before using the system beyond a local demo, I would enforce sign-in on every booking request and prevent two users from reserving the same provider and time slot.

This academic prototype was developed in April 2026 and restored with assistance in December 2026. This repository contains only the project overview and animated walkthrough.

[Project details on my portfolio](https://yammany-rollins.vercel.app/#medsync) · [Yammany Rollins](https://github.com/yammanyrollins12712-eng)
