# FastTrack Fitness — Homepage Design Spec
Date: 2026-06-19

## Overview
A bold, dark-themed gym homepage for "FastTrack Fitness" built with HTML and CSS flexbox. The user is building this themselves as a Codecademy assignment to learn flexbox layout.

## Color Scheme
- Background: `#1a1a1a` (near-black)
- Surface/cards: `#2c2c2c`
- Accent: `#f5c518` (bold yellow)
- Text: `#ffffff` (white)
- Muted text: `#aaaaaa`

## Typography
- Google Font: "Oswald" for headings (bold, condensed — fits the gym vibe)
- Google Font: "Open Sans" for body text (clean, readable)

## Page Sections

### 1. Navbar
- Flexbox row, `justify-content: space-between`
- Left: "FastTrack" logo text in yellow
- Right: nav links — Home, Programs, Team
- Background: `#1a1a1a`, sticky at top

### 2. Hero
- Full-width banner
- Flexbox column, `justify-content: center`, `align-items: center`
- Headline: "Train Hard. Go Fast."
- Tagline: "FastTrack Fitness — built for people who mean it."
- CTA button: "Get Started" in yellow

### 3. Programs (Products)
- Section heading: "Our Programs"
- 3 cards: Strength Training, Cardio Blast, HIIT Circuit
- Each card: icon/emoji, title, short description
- Flexbox row with `flex-wrap: wrap`, each card `flex: 1`, `min-width: 250px`
- Cards shrink/stack as viewport narrows

### 4. Team
- Section heading: "Meet the Coaches"
- 3–4 coach cards: name, role, short bio
- Same flexible row layout as Programs

### 5. Footer
- Simple centered line: "© 2026 FastTrack Fitness. All rights reserved."
- Flexbox center alignment

## Flexbox Concepts Practiced
- `display: flex`
- `flex-direction` (row vs column)
- `justify-content` (space-between, center)
- `align-items` (center)
- `flex-wrap: wrap`
- `flex: 1` and `min-width` for responsive cards
- `gap` for spacing between flex children
