# 🌿 EcoTrack AI – Carbon Footprint Coach

**SDG 13: Climate Action**

EcoTrack AI helps people in India understand their personal carbon footprint and gives them an AI-generated plan to reduce it.

## Problem
Most people don't know how much CO₂ their daily choices produce, or which habits matter most. Without that knowledge, effort goes into low-impact actions while high-impact ones (commuting, electricity, flights) go unchanged.

## Objective
Make carbon footprints easy to measure and act on, so individuals can cut emissions in a way that fits their own lifestyle.

## Features
- **Footprint calculator**: enter commute, electricity, diet, flights and waste to get your yearly CO₂e in tonnes.
- **Dashboard**: a bar for each category, plus a comparison against the 1.5 °C target of about 2.3 t per person.
- **AI action plan**: a personalised plan ranking the best reductions with estimated savings and cost.
- **Eco-Coach chatbot**: ask climate and sustainability questions and get answers based on your own data.
- **Fallback tips**: rule-based suggestions if the AI is unavailable.

## How it works
1. The user enters lifestyle details.
2. Emissions are calculated per category using approximate emission factors (for example, Indian grid electricity ≈ 0.71 kg CO₂/kWh).
3. The results and the user's inputs are sent to a generative AI model (Claude), which writes the action plan and answers chat questions.

## Tech stack
- HTML, CSS, JavaScript (single-file web app)
- Generative AI: Claude (Anthropic)
- Hosting: Claude artifacts

## Screenshots
| Dashboard | AI Plan | Eco-Coach |
|---|---|---|
| ![Dashboard](screenshots/1-dashboard.png) | ![Plan](screenshots/2-ai-plan.png) | ![Chat](screenshots/3-eco-coach.png) |

## Run it
- **Live demo:** [paste your published app link here]
- **Locally:** download `ecotrack.html` and open it in a browser. The calculator and dashboard work offline. The AI plan and chat need the hosted version, and otherwise show rule-based tips.

## Limitations
Emission factors are approximate estimates, so results are indicative rather than exact.

## Future scope
- Mobile app
- Scan electricity bills with OCR
- Live grid-emission data
- Monthly tracking and streaks
- Hindi and Marathi support
- School and community leaderboards

## Author
[Your Name] – [Your College/Program]
