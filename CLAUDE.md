# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a data analysis project focused on Oman's national labor market with gender-based analysis. The project analyzes workforce distribution across economic sectors, geographical regions (governorates and wilayahs), skill levels, and professional departments.

## Data Structure

### Primary Dataset: `joined tables.csv`

The dataset contains Omani workforce statistics with the following key dimensions:

- **Economic Classification**: `economic_sector`, `economic_activity`
- **Geographic Classification**: `governorate`, `wilayah` (sub-regional divisions)
- **Workforce Classification**: `skill_level`, `professional_department`
- **Gender Metrics**: `omani_workforce_male`, `omani_workforce_female`, `total_omani_workforce`
- **Time Period**: `quarter`, `year`

**Key Data Notes**:
- "NA" values appear in geographic fields for aggregated or unspecified location data
- Skill levels include: Specialist, Occupant, Technician, Skilled, Low skilled
- Data represents Q3 2025 snapshot of Oman's labor market

## Dashboard

### `oman_labor_gender_dashboard.html`

A self-contained HTML dashboard using:
- Chart.js 4.4.1 for data visualizations
- Custom CSS with CSS variables for dark theme
- Google Fonts: DM Sans (body) and Instrument Serif (headings)

**Design System**:
- Color palette defined in CSS `:root` variables
- Female workforce: `--female` (#E879A8, pink tones)
- Male workforce: `--male` (#60A5FA, blue tones)
- Dark theme with surfaces and borders for visual hierarchy

**When Modifying Dashboard**:
- Charts are rendered using Chart.js configuration objects
- Data must be transformed from CSV format to JavaScript arrays/objects
- Maintain the gender color scheme (pink/blue) for consistency
- Preserve responsive design patterns (clamp, grid auto-fit)
