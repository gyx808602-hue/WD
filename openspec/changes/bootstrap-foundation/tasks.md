## 1. Framework Bootstrap

- [ ] 1.1 Define the repository layout for `apps/mobile`, `apps/api`, `packages/contracts`, `infra`, and supporting root configuration files
- [ ] 1.2 Initialize the Expo mobile shell with Expo Router, NativeWind, TanStack Query provider, and Zustand store bootstrap
- [ ] 1.3 Initialize the NestJS API shell with modular folders for `auth`, `users`, `avatars`, `clothes`, `looks`, `jobs`, `storage`, and `ai`
- [ ] 1.4 Add baseline persistence and infrastructure wiring for Prisma, PostgreSQL, Redis, BullMQ, and environment variable templates
- [ ] 1.5 Define the initial shared API and data contracts needed by authentication, job polling, upload, and look rendering flows

## 2. Identity And User Baseline

- [ ] 2.1 Implement `POST /api/auth/login`, JWT issuing, token validation, and protected backend guards
- [ ] 2.2 Implement current user query support and connect the mobile auth store plus route gating flow
- [ ] 2.3 Add login page, authenticated app entry routing, and logout or session-expiry recovery handling

## 3. Avatar Flow

- [ ] 3.1 Implement avatar creation, current avatar query, and regeneration endpoints plus related job records
- [ ] 3.2 Add avatar queue processing for image preparation, avatar generation, and result persistence
- [ ] 3.3 Build `avatar/create` and `avatar/preview` pages with upload, polling, preview, and confirm-use interactions

## 4. Closet Flow

- [ ] 4.1 Implement clothes create, list, update, and delete endpoints plus clothing persistence fields for category, tags, and processing state
- [ ] 4.2 Add clothing processing jobs for background removal, category recognition, and tag extraction
- [ ] 4.3 Build `closet/index` and `closet/edit-item` flows with category tabs, item list refresh, metadata correction, and deletion

## 5. Outfit And Look Flow

- [ ] 5.1 Implement outfit render orchestration, including slot validation and default white top and white bottom fallback
- [ ] 5.2 Build the `outfit/index` flow with category switching, slot selection, render polling, and preview feedback
- [ ] 5.3 Implement Look save, list, detail, and delete endpoints plus image output persistence
- [ ] 5.4 Build `looks/index` and `looks/[id]` flows with saved look browsing, detail preview, re-entry to editing, and export actions

## 6. Jobs, Storage, And AI Hardening

- [ ] 6.1 Integrate object storage upload, asset addressing, and signed URL handling for avatar, clothes, and look outputs
- [ ] 6.2 Wrap image understanding and image generation providers behind the `ai` module with provider-neutral interfaces
- [ ] 6.3 Standardize job status, error payload, retry policy, and observability fields across avatar, clothes, and look pipelines
- [ ] 6.4 Add smoke tests or verification scripts for login, avatar, closet, render, look save, and job polling critical paths
