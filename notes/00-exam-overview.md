# 00 — Exam Overview

Covers: Course Introduction, About the Exam, Exam Objectives, What's New in 004,
Your Study Plan

Reference file, not study material. Check this when booking or planning.

## Exam essentials

| | |
|---|---|
| Code | HCTA0-004 |
| Duration | 60 minutes (extra time available for non-native English speakers, requested at registration) |
| Delivery | Online proctored via **Certiverse** (HashiCorp dropped PSI in 2025) |
| Language | English only |
| Cost | $70.50 USD, no free retake |
| Validity | 2 years |
| Results | Immediate pass/fail |
| Booking | developer.hashicorp.com/certifications/signin |

## Question format

- Multiple choice (one answer)
- Multi-select (the question states how many to pick)
- True/false

Cloud-agnostic but references specific platforms. Scenario- and code-based
questions. Not deliberately tricky.

## Exam day logistics

- Government ID required, must match registration
- Quiet private room, stable internet, webcam and mic
- Proctor watches; software flags eyes moving off screen

## The 8 objectives

1. Infrastructure as Code (IaC) with Terraform
2. Terraform Fundamentals
3. Core Terraform Workflow
4. Terraform Configuration
5. Terraform Modules
6. Terraform State Management
7. Maintain Infrastructure with Terraform
8. HCP Terraform

## What changed from 003 to 004

003 retired January 8, 2026. Roughly 70% of content overlaps. Same format,
duration, question types, and 2-year validity.

Four additions:

1. **Explicit dependencies and lifecycle rules** — `depends_on`,
   `create_before_destroy`
2. **Custom validation conditions** — `validation` blocks on input variables
3. **Ephemeral values and write-only arguments** — keeping sensitive data out
   of state
4. **Expanded HCP Terraform coverage** — workspaces, projects, governance,
   collaboration

Those four are where 004-specific questions live.

## Why people fail

- Passive reading without hands-on practice
- No timeline or accountability
- Studying everything equally instead of targeting gaps
- Never actually booking the exam
- Memorizing practice exams instead of understanding them

## The 70/30 rule

70% hands-on practice, 30% theory and reading. Write configurations, deploy real
resources, break things and fix them, work through error messages. You can't
learn Terraform by reading.

## Study pathways

| Path | Experience | Timeline |
|---|---|---|
| Beginner | little to none | 8–12 weeks, full coverage |
| Practitioner | some | 4–6 weeks, gaps + HCP Terraform |
| Experienced | regular user, 6+ months | 2–3 weeks, 004 updates + exam prep |

Recommended (not required): 6+ months of Terraform experience, basic terminal
skills, cloud architecture fundamentals.

## Resources

- Course code: github.com/btkrausen/hashicorp
- Free labs: github.com/btkrausen/terraform-associate-labs (GitHub Codespaces)
- Official exam objectives: developer.hashicorp.com → certifications

## Open questions

- (nothing yet)
