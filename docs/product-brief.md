# Production Shift Planner — Product Brief

## Summary
Production Shift Planner is a concept for dynamic, finite-capacity production scheduling. It helps manufacturing planners turn changing orders, resource availability, material readiness, priorities, and shop-floor events into feasible, explainable production plans—and revise those plans when conditions change. This repository documents the product concept; it does not claim a production-ready application or validated optimization engine.

## Problem
Production plans become stale when operating conditions diverge from assumptions: machines become unavailable, materials arrive late, rush orders appear, or processing differs from estimates. Planners reconcile due dates, capacity, sequencing, and priorities across tools and manual workflows.

## Intended users
Production planners, production supervisors, operations managers, and industrial engineering teams. The initial target manufacturing segment remains a hypothesis until validated.

## Desired outcomes
- Feasible schedules that respect explicitly supplied constraints.
- Controlled replanning after disruptions.
- Visibility into late orders, bottlenecks, and resource overload.
- Explainable changes and trade-offs.
- Human approval of operating plans.

No quantified improvement, schedule optimality, or operational result is claimed.

## Conceptual workflow
Define a planning horizon and order set; review data quality; propose a schedule; inspect constraints and risks; model a disruption; compare schedule versions; and obtain authorized planner approval. These are product-level workflows, not commitments to particular interfaces, algorithms, or integrations.

## Key concepts
- **Order:** demand to be produced, with quantity, due date, priority, and relevant attributes.
- **Operation:** a production step with processing requirements and precedence relationships.
- **Resource:** a machine, work center, labor pool, tool, or other capacity-constrained resource.
- **Calendar:** available and unavailable periods for a resource or operation.
- **Material readiness:** whether required inputs are available when an operation is scheduled.
- **Constraint:** a rule or limit a proposed schedule must respect or explicitly flag.
- **Schedule version:** a reviewable proposal with a clear planning context and change explanation.
- **Disruption:** an event that makes the current plan invalid or less useful.

## Trust and decision boundaries
Confirmed source data must be distinguished from assumptions and missing values. The product must not silently invent capacity, material availability, processing times, or precedence rules. A planner must understand why a schedule changed and retain authority to approve or reject it. This is decision support, not a replacement for production supervision, safety procedures, quality release, or authorized operational judgment.

## Non-goals
Replacing ERP/MES/WMS or maintenance systems; autonomous machine control; guaranteeing globally optimal schedules or perfect delivery; personnel, safety, or quality decisions; universal manufacturing coverage; or selecting algorithms, architecture, databases, cloud, vendors, APIs, or integrations.

## Evidence status
The repository description establishes the dynamic scheduling concept across changing machine/resource availability, orders, materials, priorities, and shop-floor conditions. User segments, workflows, outcomes, and capability areas require customer discovery.