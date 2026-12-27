<div align="center">

# ESG Post Office

**Historical Flutter prototype · India Post sustainability reporting**

Resource monitoring, environmental information and mobile-first ESG workflows.

[Companion BRSR dashboard and mobile archive](https://github.com/sunnykumar-dev-105/mobile_computing) · [Project portfolio](https://github.com/sunnykumar-dev-105/sunnykumar-dev-105/blob/main/PROJECTS.md)

</div>

**From the archive to Post4Planet** · [Project website](https://post4planet.pages.dev/) · [Interactive study](https://sunnykumar-dev-105.github.io/#post) · [New implementation](https://github.com/sunnykumar-dev-105/post4planet)

The later research asks what a network should fund if every branch must retain an accessible service. It uses a fictional network to study that constraint.

## Overview

This prototype explores how postal-office teams might capture utility information, track operational sustainability and make environmental indicators easier to understand. It is part of the historical ESG/BRSR work, not a current commercial or governmental deployment.

| Area | Intended workflows |
| :--- | :--- |
| Resource management | Electricity, water, fuel and solar information |
| Sustainability metrics | Carbon-related indicators and environmental analytics |
| Operational dashboard | Historical overview of trends and resource activity |
| Mobile interaction | Flutter, Riverpod and Firebase integration |

## Technology

Flutter / Dart · Firebase Authentication · Cloud Firestore · Riverpod · ML Kit · historical AI integration. See `pubspec.yaml` for pinned project dependencies.

## Historical source and local setup

This project requires a compatibility and security review before running with real data. For isolated local inspection with empty configuration and disposable Firebase resources:

```sh
git clone https://github.com/sunnykumar-dev-105/esg-app.git
cd esg-app
cp .env.example .env
flutter pub get
```

A blank environment file satisfies the historical asset configuration; it does not enable AI access. Verify current SDK compatibility and configure your own test Firebase project before trying a build. No live credential should be added to a mobile application asset, even if git-ignored. Any production AI feature should call a purpose-built server-side integration that protects credentials.

## Security and limitations

- Do not publish an app containing provider secrets or use real operational records for testing.
- Legacy dependencies, access policies, calculated indicators and deployment behavior have not been revalidated in this documentation refresh.
- No measured carbon reductions, certified reporting accuracy, or current deployment are claimed.

The separate Post4Planet follow-on project is under development.
