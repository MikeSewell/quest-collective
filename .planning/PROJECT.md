# Quest Collective

## Vision

A community-driven travel platform built by and for Black travelers. Quest Collective surfaces the real spots — not tourist traps — through crowdsourced recommendations from a trusted community. Find hiking trails, rooftop lounges, 420-friendly spaces, coworking spots, and hidden gems verified by travelers who look like you.

## Goals

- Create a safe, trusted space for Black travelers to share and discover spots worldwide
- Surface authentic, community-verified locations that mainstream apps miss
- Build a self-sustaining community where users contribute and verify spots
- Provide filtering and discovery tools that match how travelers actually search
- Grow into the go-to resource for Black travel culture

## Target Users

- Black solo travelers
- Black digital nomads
- Black backpackers
- Black families traveling
- Anyone seeking diverse, authentic travel experiences

## Core Value Proposition

1. **Community Trust** — Spots verified by travelers who share your experience
2. **Real Categories** — 420-friendly, safe spaces, Black-owned — categories others won't show
3. **Algorithm + Community** — Smart recommendations backed by real user data
4. **Safety First** — Community reports, safe area indicators, verified spaces

## Tech Stack

- **Frontend:** React (Vite)
- **Backend:** ConvexDB (real-time, serverless)
- **Maps:** Mapbox GL JS
- **Auth:** Convex Auth (built-in, email + Google + Apple)
- **Hosting:** Hostinger VPS
- **Storage:** Convex file storage (images)

### Why Convex Auth?
- Native integration, no third-party service
- Built-in session management
- Works with Convex's real-time subscriptions
- Supports email, Google, Apple out of the box

## Constraints

- Mapbox free tier: 50k map loads/month (monitor usage)
- ConvexDB free tier limits (sufficient for launch)
- No native mobile app in v1 (responsive web first)
- Must be performant on mobile browsers

## Non-Goals (v1)

- Native iOS/Android apps
- Offline mode
- Trip planning / itinerary builder
- Booking integration
- Monetization features

---
*Created: 2026-03-03*
