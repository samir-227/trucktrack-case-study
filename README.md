# TruckTrack — Case Study

**Discover. Order. Enjoy.**

A food-truck discovery, ordering and management platform that connects food truck owners and users on one platform — built for food enthusiasts, truck owners and adventurous eaters. Live on Google Play.

- **Role:** Flutter Developer (remote freelance, Belgium)
- **Period:** July – December 2025

> Note: the source code lives on the client's account. This repository is a case study describing the product, my role and the technical decisions — it contains no client code or confidential details.

## Overview

Food trucks move — that is the point of them, and also the problem. Users want to know which trucks are near them, what they serve and how to order; owners want to publish where they are trading, manage their menu and keep track of orders and performance.

TruckTrack serves both sides on one platform:

- **Users** discover nearby food trucks, browse menus and order directly.
- **Owners** manage their truck profile, products and location, receive orders and follow analytics.

## My role

I worked remotely as the Flutter Developer for a client in Belgium, building the user and owner experiences in Flutter/Dart, including the maps and location features, ordering flows, owner management tools and the role-based flows for the two user types.

## Key features

### For Users

- Discover nearby food trucks on an interactive map, with directions and distance
- Browse complete menus with photos, prices and descriptions
- Order directly from nearby trucks
- Save favorite trucks for quick access

### For Owners

- Create and manage the truck profile: details, photos and current location
- Product management with names in Arabic and English, prices, images and categories
- Real-time location updates so users see where the truck is trading
- Instant order notifications with the order details

### Analytics Dashboard

Owners get an analytics dashboard to understand how the truck is performing:

- Order volume over daily, weekly and monthly periods
- Total sales / revenue over time
- Top-selling items
- Peak hours insights, showing when demand is highest

## Tech stack

- **Mobile:** Flutter, Dart
- **State management:** Cubit
- **Maps & location:** Google Maps

## Architecture decisions

- **Two roles, one app foundation.** Users and owners share the same platform but need different permissions and different flows. The app was structured so each role gets its own navigation and capabilities, while shared pieces (truck data, menus, maps, common UI) are reused rather than duplicated.
- **Permissions modelled explicitly.** What a user can see and do depends on their role, so role checks were treated as part of the app's core logic — not scattered as one-off conditions in individual screens.
- **Location as a first-class feature.** Because a food truck's location changes, maps, distance, directions and real-time location updates were central to the discovery experience rather than an add-on screen.
- **Bilingual product data.** Menu items carry names in both Arabic and English, so product management and menu display were designed around bilingual content from the start.
- **Cubit for predictable state.** Feature state was managed with Cubit, keeping each screen's loading, loaded and error states explicit and easy to reason about across both role flows, including the analytics views.

## Challenges & lessons

Building for two user types in one product doubles many design questions: the same truck is a discovery result and ordering destination for a user, and a managed business with products, orders and analytics for its owner. Keeping those perspectives separate in the flows — while sharing the underlying data and map components — was the main architectural challenge.

Lessons I took from this project:

- Define roles and permissions early; retrofitting them is painful.
- Shared components with role-specific flows beat two copy-pasted apps.
- Owners need insight, not just orders — analytics (volume, top items, peak hours) turns the app into a business tool.
- Remote freelance work runs on clear, written communication about scope and progress.

## About this repository

This is a public case study only. The production source code is on the client's account and is not included here.

---

Samir Medhat Elnawawy — Flutter Developer · https://github.com/samir-227 · https://www.linkedin.com/in/samir-medhat-elnawawy/
