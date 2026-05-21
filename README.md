# MCA Fashion Prep & Djoulie's Study Portal

Research and preparation project for Djoulie's Fashion Design Certification at the Miami Fashion Institute, Miami Dade College (starting August 2026).

This repository contains a high-fidelity, interactive, and fully mobile-responsive study portal dashboard designed to help Djoulie organize her schedules, track supplies/textbooks, practice foundational skills, and manage outreach emails.

## Features
- **Countdown Timer:** Tracking time left until the program start on August 24, 2026.
- **Dynamic Progress Checklist:** Real-time completion tracker linked to `localStorage` to persist checked items across visits.
- **Curriculum & Schedule Tab:** Weekly calendars and semester-by-semester course sequences.
- **Supplies & Textbook Sourcing:** Integrated budget tables and smart money-saving tips.
- **Outreach Email Drafts:** Custom templates (e.g. graduate show tickets, volunteering, orientation questions) with click-to-copy and instant mailto dispatch.
- **Research Prompts Tab:** Quick copy links for all 12 deep research prompts.

## Key Files
- [index.html](file:///Users/coreyduke/Desktop/PERSONAL-DESKTOP/MCA_FASHION_PREP/index.html) - The single-page dashboard containing all inline styles, interactive scripts, and SVG icons. Completely portable.
- [vercel.json](file:///Users/coreyduke/Desktop/PERSONAL-DESKTOP/MCA_FASHION_PREP/vercel.json) - Custom routing, clean URLs, and basic security headers optimized for Vercel.
- [RESEARCH_PROMPTS.md](file:///Users/coreyduke/Desktop/PERSONAL-DESKTOP/MCA_FASHION_PREP/RESEARCH_PROMPTS.md) - Source copy of the deep research prompts organized in phases.

## How to Deploy to Vercel
This project is configured for **zero-config static deployment** on Vercel:

1. **Via Vercel Dashboard (Drag and Drop):**
   - Go to [Vercel](https://vercel.com).
   - Drag and drop this project folder directly into the Vercel deploy tool.
   - Vercel will automatically host it and give you a live URL in seconds.

2. **Via GitHub Integration (Recommended):**
   - Push this folder to a GitHub repository.
   - Link the repository to your Vercel account.
   - Any updates pushed to GitHub will instantly trigger a live production deployment.

3. **Via Vercel CLI (Local Terminal):**
   - Run `npm i -g vercel` to install the CLI.
   - Run `vercel` in this directory and follow the prompts.
