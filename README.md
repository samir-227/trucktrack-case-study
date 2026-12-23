# TruckTrack — Case Study

A food-truck discovery and management platform with separate customer and merchant experiences. Live on Google Play.

- **Role:** Flutter Developer (remote freelance, Belgium)
- **Period:** July – December 2025

> Note: the source code lives on the client's account. This repository is a case study describing the product, my role and the technical decisions — it contains no client code or confidential details.

## Overview

Food trucks move — that is the point of them, and also the problem. Customers want to know which trucks are near them and where they are trading; merchants want to publish where they will be and manage their presence.

TruckTrack serves both sides:

- **Customers** discover food trucks and see where they are on the map.
- **Merchants** manage their truck's presence and information.

## My role

I worked remotely as the Flutter Developer for a client in Belgium, building the customer and merchant experiences in Flutter/Dart, including the maps and location features and the role-based flows for the two user types.

## Key features

- Discover food trucks and browse their details
- Maps and location: see trucks on the map and where they are trading
- Merchant management: merchants maintain their truck's presence and information
- Two user types with separate roles, permissions and flows (customer vs merchant)

## Tech stack

- **Mobile:** Flutter, Dart
- **State management:** Cubit
- **Maps & location:** Google Maps

## Architecture decisions

- **Two roles, one app foundation.** Customers and merchants share the same platform but need different permissions and different flows. The app was structured so each role gets its own navigation and capabilities, while shared pieces (truck data, maps, common UI) are reused rather than duplicated.
- **Permissions modelled explicitly.** What a user can see and do depends on their role, so role checks were treated as part of the app's core logic — not scattered as one-off conditions in individual screens.
- **Location as a first-class feature.** Because a food truck's location changes, maps and location handling were central to the discovery experience rather than an add-on screen.
- **Cubit for predictable state.** Feature state was managed with Cubit, keeping each screen's loading, loaded and error states explicit and easy to reason about across both role flows.

## Challenges & lessons

Building for two user types in one product doubles many design questions: the same truck is a discovery result for a customer and a managed asset for a merchant. Keeping those perspectives separate in the flows — while sharing the underlying data and map components — was the main architectural challenge.

Lessons I took from this project:

- Define roles and permissions early; retrofitting them is painful.
- Shared components with role-specific flows beat two copy-pasted apps.
- Remote freelance work runs on clear, written communication about scope and progress.

## About this repository

This is a public case study only. The production source code is on the client's account and is not included here.

---

Samir Medhat Elnawawy — Flutter Developer · https://github.com/samir-227 · https://www.linkedin.com/in/samir-medhat-elnawawy/
