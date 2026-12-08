# ALINEX License Registry

This repository is the license registry of **ALINEX for Autodesk Revit**. The ALINEX add-in reads
[`licenses.json`](licenses.json) to verify the license of the computer it runs on.

## How it works

- Every entry is **digitally signed** (RSA 3072 / SHA-256) by the ALINEX publisher. ALINEX accepts only entries whose
  signature matches the public key built into the add-in, so editing, copying or forking this file cannot create,
  extend or move a license.
- A computer is identified only by a **one-way hash** of its Machine ID. The licensee's name is stored **encrypted** for
  that computer. No e-mail addresses, phone numbers or other personal data are published here.
- Licenses are issued, renewed, suspended and revoked by the publisher with ALINEX License Manager, which commits this
  file. Changes reach users at their next check (when Revit starts, or ALINEX > License > Check now).

## Get a license

In Revit, open the **ALINEX** tab > **License**, fill in your details and click **Email request**.
You will receive a confirmation as soon as your license is active.

## Entry format

| Field       | Meaning                                                        |
|-------------|----------------------------------------------------------------|
| `id`        | License number, e.g. `ALX-2026-0001`                            |
| `machine`   | SHA-256 hash of the licensed computer's Machine ID              |
| `edition`   | Professional, Enterprise, Educational or Evaluation            |
| `modules`   | Included modules: AI, STR, DOC, BIM, CAD                        |
| `issued`    | Issue date (yyyy-MM-dd)                                         |
| `expires`   | Last valid day (yyyy-MM-dd); empty for a perpetual license      |
| `status`    | `active`, `suspended` or `revoked`                              |
| `holder`    | Licensee, encrypted for the licensed computer                   |
| `signature` | Publisher signature over all fields above                       |

Copyright (c) 2026 Omar Ali. ALINEX is not affiliated with Autodesk, Inc. Autodesk and Revit are registered trademarks of Autodesk, Inc.
