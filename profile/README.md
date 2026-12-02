# Snuffelmarkt

A second-hand marketplace inspired by Marktplaats. Sellers put items up for a fixed price or (later) as an auction, and buyers can browse, bid, message the seller and pay.

This is my semester project at Fontys ICT. The goal is to build the whole life of a listing, from creating it to a finished sale.

## Repositories

| Repository | What it is | Stack |
|---|---|---|
| [snuffelmarkt-api](https://github.com/snuffelmarkt/snuffelmarkt-api) | REST API | Java 25, Spring Boot 4, PostgreSQL, Flyway |
| [snuffelmarkt-ui](https://github.com/snuffelmarkt/snuffelmarkt-ui) | Web frontend | React 19, Vite, Tailwind CSS, shadcn/ui |

## How it's built

- The backend uses onion architecture with domain-driven design, and is written test-first.
- Tests: JUnit, Mockito and H2 on the backend, Cypress on the frontend.
- CI/CD on GitLab: build, test, SonarQube and an automatic deploy to a university VM with Docker Compose. The VM is only reachable over the university VPN, so there's no public demo yet.

## Status

| | |
|---|---|
| Done | Fixed-price listings: create, view, edit, delete |
| Planned | Auctions and bidding, accounts, messaging, payments |

## Design

The app is still work in progress and uses default styling for now. This is the Figma prototype it's working towards. It scored 89.5 on a System Usability Scale test with five classmates.

<p>
  <img src="https://github.com/snuffelmarkt/.github/raw/main/profile/images/design-landing.jpg" alt="Landing page design in Figma" width="49%">
  <img src="https://github.com/snuffelmarkt/.github/raw/main/profile/images/design-listing.jpg" alt="Listing page design in Figma" width="49%">
</p>

And this is the app as it is now:

<img src="https://github.com/snuffelmarkt/.github/raw/main/profile/images/app.png" alt="The current listings page" width="70%">

Made by [CootsAndLoons](https://github.com/CootsAndLoons).
