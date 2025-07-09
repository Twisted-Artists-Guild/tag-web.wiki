# 🎨 Frontend Features Overview — `tag-web`

This file outlines the public-facing UI and artist dashboard capabilities planned for Twisted Artists Guild’s frontend application.

---

## 🌐 General Public Features

### 🖼️ Art-Only Social Platform

- Like, love, comment, and share art posts with optional commentary
- Direct and group messaging between users
- Report and commend any message, comment, or artist profile
  - Automated triage with final arbitration by moderation committee
- Privacy controls: public, friends-only, or limited-audience posts
- Follow public profiles; send/accept friend requests

### 🔍 Search & Discovery

- Advanced art listing search engine
  - Optimized via Azure Functions
- Filterable by category, price, artist, medium, or location

### 🏆 Competitions & Voting

- Weekly, Monthly, Quarterly, Annual contests
  - Submissions aligned to prompts (text, photo, audio, video)
  - Public voting ranks Top 10 entries
  - Winners receive stock, cash, external advertising support
  - Permanent archives with curated AI training data
- Prompt themes and sub-category filters
- Public comment sections for voter feedback

### 🛒 Art Purchasing

- Buy direct from artists: originals, tickets, merch, services
- Support modern artisan gigs like web design or custom graphics

### 💖 Artist Sponsorships

- Monthly contributions unlock perks:
  - Exclusive merch, backstage access, member-only content

### 👤 Personal Profiles

- View art you’ve liked/loved
- Showcase your created artist profiles
- Optionally hide private data or activity

### 📆 Event Calendar

- Artist-hosted event listings with ticketing
- Public users can submit art-related events
- Stretch: crawler integration to surface local/regional art events

### 🌸 Bloomscrolling Experience

- Endless homepage feed designed for joy—not ads
- Personalized algorithm matches user tastes
- Feed filtering: for-sale only, by category, or by artist
- Internal promo tags (e.g. "Sponsored", "Contest Winner")

---

## 🧑‍🎨 Artist-Facing Features

### 🧾 Artist Portfolios

- Describe your style and background
- Link internal/external listings, events
- Activity timeline with privacy controls
- External profile links (socials, personal websites)
- Monthly sponsorship settings

### 🖼️ Art Listings System

- Upload images, videos, descriptions
- Choose minimalist themes that complement the art style 
- Support direct sales or gallery-based info
- Enable purchase of prints, commissions, services
- Shipping label generator (PDF and mobile-print ready)
- Tax automation via Stripe Tax or preferred vendor
- Stretch: tax withholding transfer logic

### 🧑‍🎨 Supported Art Types

#### Physical Art
- Paintings, sculpture, textiles, dye work, metalsmithing
- Sell originals and prints
- Commission workflow with milestones, deposits, tips

#### Digital Art Services
- Graphic design, music production, website builds
- Downloadable work or delivered via email/portal
- Commissions or client review-based delivery confirmation

#### Performance Art
- DJs, bands, troupes, circus, theater, dance
- Event ticketing system (free or paid)
- Physical merchandise sales

#### Academic/Instructional Art
- Artists or studios teaching classes
- Ticket-based or subscription-based models
- Automated recurring ticket generation for monthly/weekly classes

---

