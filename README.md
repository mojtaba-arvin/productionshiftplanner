# Production Shift Planner

**Dynamic production scheduling for changing orders, resource availability, materials, priorities, and shop-floor conditions.**

Production Shift Planner is a product concept for manufacturing teams that need to create and revise finite-capacity schedules as operating conditions change. It aims to help planners understand feasible alternatives, constraints, bottlenecks, delivery risk, and the consequences of replanning—while keeping approval with authorized people.

This repository currently documents the product scope. It does not claim a production-ready scheduling application, validated optimization engine, customer deployment, or measured operational results.

## Who it is for
- Production planners maintaining daily and shift-level schedules.
- Production supervisors coordinating execution and disruptions.
- Operations managers assessing delivery risk and capacity trade-offs.
- Industrial engineering teams reviewing recurring planning constraints.

The initial manufacturing segment remains to be validated.

## Product concept
- Build a planning context from orders, operations, resources, calendars, and priorities.
- Make data gaps, assumptions, and constraints visible.
- Propose a finite-capacity schedule for review.
- Assess disruptions such as equipment downtime, late materials, and rush orders.
- Compare schedule revisions and explain important changes.
- Keep acceptance and operational authority with the manufacturer.

## Documentation
- [Product brief](docs/product-brief.md)
- [Capability scope](docs/capability-scope.md)
- [Competitor and alternative landscape](docs/competitor-landscape.md)
- [Naming and positioning](docs/naming-and-positioning.md)
- [Product discovery questions](docs/product-discovery.md)
- [Project positioning and repository metadata](docs/project-positioning.md)

## Boundaries
This is decision support, not autonomous machine control or a replacement for ERP, MES, WMS, maintenance, quality, safety, or production supervision systems. Missing or estimated inputs must not be treated as confirmed. No algorithm, architecture, database, vendor, API, or integration has been selected in these product documents.

## Status
Product concept and discovery scope. Customer validation and any implementation authorization are separate steps.