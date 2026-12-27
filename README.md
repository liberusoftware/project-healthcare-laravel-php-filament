# project-healthcare-laravel-php-filament

Liberu Health — Laravel + Filament 5 + Livewire 4 clinical administration and operations host (starting with Liberu Clinical).

> **Status:** Provisioned application host repository. See the [implementation roadmap](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/IMPLEMENTATION-PLAN.md) and [clinical safety & regulatory assurance](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/SAFETY-AND-REGULATORY.md) before writing production code.

## Host References

- **Boilerplate foundation:** [`project-boilerplate-laravel-php-filament`](https://github.com/liberusoftware/project-boilerplate-laravel-php-filament)
- **Technology specification:** [Wayfinder / Technology Spec](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/TECHNOLOGY-IMPLEMENTATION.md#3-laravel--filament-5--livewire-4)

## Liberu Health Product Offerings

- **Liberu Clinical** — patient records, consultations, appointments, diagnoses, observations, allergies, medication history, prescriptions, investigations, referrals, care plans and clinical documents (first delivery).
- **Liberu Hospital** — admissions, patient administration, wards, beds, transfers, theatres, emergency care, nursing workflows, discharge and hospital operations.
- **Liberu Pharmacy** — prescriptions, clinical/legal checks, dispensing, stock, procurement, controlled-drug governance, reconciliation and patient counselling.
- **Liberu Pharma** — medicinal product data, formulations, manufacturing, batch genealogy, quality, regulatory affairs, pharmacovigilance, distribution and cold chain.
- **Liberu Laboratory** — orders, specimens, accessioning, workflows, quality controls, results, authorisation and reporting.
- **Liberu Patient** — patient-facing records, appointments, communications, consent, care plans and approved self-service.
- **Liberu Doctor** — clinician workspace, consultations, task queues, prescribing workflows, results and referrals.
- **Liberu Health ERP** — finance, procurement, workforce, assets, inventory, contracts, reporting and governance.

## Documentation & Specifications

- [Liberu Health Overview](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/README.md)
- [Product & Functional Scope](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/HEALTHCARE.md)
- [Platform Architecture & Domain Boundaries](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/ARCHITECTURE.md)
- [Technology Implementation Specifications](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/TECHNOLOGY-IMPLEMENTATION.md)
- [Clinical Safety, Security & Regulatory Approach](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/SAFETY-AND-REGULATORY.md)
- [Implementation Roadmap & Release Gates](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/IMPLEMENTATION-PLAN.md)
- [Repository & Technology Host Plan](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/REPOSITORIES.md)
- [All Liberu Products & Technologies](https://github.com/liberusoftware/documentation/blob/main/TECHNOLOGIES.md)
- [Project Repositories by Presentation](https://github.com/liberusoftware/documentation/blob/main/projects/REPOSITORIES.md)

## Liberu Health Technology Repositories

| Technology | Repository | Role |
| --- | --- | --- |
| Laravel Filament | [`project-healthcare-laravel-php-filament`](https://github.com/liberusoftware/project-healthcare-laravel-php-filament) | Laravel + Filament 5 + Livewire 4 clinical administration and operations host (starting with Liberu Clinical). |
| Laravel Api | [`project-healthcare-laravel-api`](https://github.com/liberusoftware/project-healthcare-laravel-api) | Laravel 13 + PHP 8.5 shared OpenAPI 3.1 / FHIR R4 API backend for Liberu Health clients. |
| Laravel Inertia React | [`project-healthcare-laravel-inertia-react`](https://github.com/liberusoftware/project-healthcare-laravel-inertia-react) | Laravel + Inertia 3 + React 19.2 clinician and operations workspace. |
| Laravel Inertia Vue | [`project-healthcare-laravel-inertia-vue`](https://github.com/liberusoftware/project-healthcare-laravel-inertia-vue) | Laravel + Inertia 3 + Vue 3 clinician and operations workspace. |
| Laravel Rust | [`project-healthcare-laravel-rust`](https://github.com/liberusoftware/project-healthcare-laravel-rust) | Full-stack Laravel Rust (Axum/Tokio/SQLx + Inertia 3 + Filament) healthcare host. |
| Laravel Go | [`project-healthcare-laravel-go`](https://github.com/liberusoftware/project-healthcare-laravel-go) | Full-stack Laravel Go (net/http/Chi/pgx + Inertia 3 + Filament) healthcare host. |
| Next React | [`project-healthcare-next-react`](https://github.com/liberusoftware/project-healthcare-next-react) | Independent Next.js + React web application consuming Liberu Health APIs. |
| Nuxt Vue | [`project-healthcare-nuxt-vue`](https://github.com/liberusoftware/project-healthcare-nuxt-vue) | Independent Nuxt 4 + Vue SSR web application consuming Liberu Health APIs. |
| Mobile React | [`project-healthcare-mobile-react`](https://github.com/liberusoftware/project-healthcare-mobile-react) | React Native + Expo iOS/Android mobile client consuming Liberu Health APIs. |
| Mobile Flutter | [`project-healthcare-mobile-flutter`](https://github.com/liberusoftware/project-healthcare-mobile-flutter) | Flutter + Dart iOS/Android mobile client consuming Liberu Health APIs. |
| Dart Mobile | [`project-healthcare-dart-mobile`](https://github.com/liberusoftware/project-healthcare-dart-mobile) | Separately versioned Dart mobile host consuming Liberu Health APIs. |
| Dart Desktop | [`project-healthcare-dart-desktop`](https://github.com/liberusoftware/project-healthcare-dart-desktop) | Dart desktop operations/workstation host consuming Liberu Health APIs. |

<!-- presentation-family:begin -->
## Project family and presentation options

This repository hosts **Healthcare (Liberu Health) with Laravel and Filament**. Clinical, hospital, pharmacy, laboratory, pharma, patient, doctor and health ERP workflows. Its existing installation instructions and manifests govern this application. The other presentations are independent skeletons derived from their matching Boilerplate foundation; repository availability does not establish product feature parity.

### Other Laravel and Filament projects

| Project | Scope |
| --- | --- |
| [Boilerplate](https://github.com/liberusoftware/project-boilerplate-laravel-php-filament) | Shared application foundation and module composition |
| [Accounting ERP](https://github.com/liberusoftware/project-accounting-erp-laravel-php-filament) | Ledgers, tax, reporting and finance workflows |
| [Automation](https://github.com/liberusoftware/project-automation-laravel-php-filament) | AI gateways, approvals, rules and integrations |
| [Billing](https://github.com/liberusoftware/project-billing-laravel-php-filament) | Subscriptions, pricing, payments and provisioning |
| [Browser Game](https://github.com/liberusoftware/project-browser-game-laravel-php-filament) | Game worlds, players and community workflows |
| [CMS](https://github.com/liberusoftware/project-cms-laravel-php-filament) | Content authoring, publishing and delivery |
| [Control Panel](https://github.com/liberusoftware/project-control-panel-laravel-php-filament) | Infrastructure and hosting operations |
| [CRM](https://github.com/liberusoftware/project-crm-laravel-php-filament) | Relationships, sales pipelines and customer service |
| [Ecommerce](https://github.com/liberusoftware/project-ecommerce-laravel-php-filament) | Catalogs, checkout, orders and fulfillment |
| [Enterprise SAP](https://github.com/liberusoftware/project-enterprise-sap-laravel-php-filament) | Enterprise workspace and cross-product orchestration |
| [Genealogy](https://github.com/liberusoftware/project-genealogy-laravel-php-filament) | Family trees, research, evidence and collaboration |
| [Liberu Platform](https://github.com/liberusoftware/project-liberu-official-laravel-php-filament) | Official sites, staff applications and platform composition |
| [Maintenance](https://github.com/liberusoftware/project-maintenance-laravel-php-filament) | Assets, work orders, schedules and field operations |
| [Music DAW](https://github.com/liberusoftware/project-music-daw-laravel-php-filament) | Composition, recording, sequencing and audio production |
| [Music Label](https://github.com/liberusoftware/project-music-label-laravel-php-filament) | A&R, catalog/ISRC/UPC, rights/splits, DDEX distribution, sync publishing and royalties |
| [Real Estate](https://github.com/liberusoftware/project-real-estate-laravel-php-filament) | Listings, sales, lettings and agency operations |
| [Social Network](https://github.com/liberusoftware/project-social-network-laravel-php-filament) | Profiles, feeds, communities and moderation |

### Other presentations for Healthcare (Liberu Health)

- [Laravel · API](https://github.com/liberusoftware/project-healthcare-laravel-api): Shared OpenAPI 3.1 HTTP backend for independently deployed web, mobile and desktop clients.
- [Laravel · Inertia · Vue](https://github.com/liberusoftware/project-healthcare-laravel-inertia-vue): Laravel routes and sessions with Vue pages over the Inertia protocol.
- [Laravel · Inertia · React](https://github.com/liberusoftware/project-healthcare-laravel-inertia-react): Laravel routes and sessions with React pages over the Inertia protocol.
- [Laravel · Rust](https://github.com/liberusoftware/project-healthcare-laravel-rust): Full-stack Rust (`laravel-rust` / Axum / Tokio / SQLx) with Filament Rust and Inertia 3 React reuse.
- [Laravel · Go](https://github.com/liberusoftware/project-healthcare-laravel-go): Full-stack Go (`go.laravel.com` / Chi / pgx) with Filament Go and Inertia 3 React reuse.
- [Nuxt · Vue](https://github.com/liberusoftware/project-healthcare-nuxt-vue): Independent Vue application with Nuxt server rendering and reviewed API integration.
- [Next.js · React](https://github.com/liberusoftware/project-healthcare-next-react): Independent React application with explicit Next.js server/client boundaries.
- [React Native · Expo](https://github.com/liberusoftware/project-healthcare-mobile-react): Native iOS/Android application using React Native and Expo.
- [Flutter · Mobile](https://github.com/liberusoftware/project-healthcare-mobile-flutter): Flutter iOS/Android application using Dart and mobile widgets.
- [Dart · Desktop](https://github.com/liberusoftware/project-healthcare-dart-desktop): Dedicated Dart desktop application with a Flutter host for Linux, macOS and Windows.
- [Dart · Mobile](https://github.com/liberusoftware/project-healthcare-dart-mobile): Separate Dart mobile application with a Flutter host for iOS and Android.

Use the [presentation implementation guides](https://github.com/liberusoftware/documentation/blob/main/guides/presentation/README.md) and [product documentation](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/README.md) to select compatible modules, reviewed contracts and the correct deployment boundary. Laravel (or the approved Rust/Go host) remains authoritative for domain rules and tenant authorization across all clients.
<!-- presentation-family:end -->
