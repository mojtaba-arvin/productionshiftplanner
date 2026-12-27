# Capability Scope

Product-level scope only; this is not an implementation specification.

| Area | Proposed capability | Boundary to validate |
|---|---|---|
| Planning context | Define horizon, shifts, order set, and priorities | Which planning unit and horizon matter first? |
| Finite capacity | Represent available time/capacity for machines or work centers | Plant-specific calendars and alternate-resource rules |
| Operation sequencing | Respect precedence and production steps | Routing quality, rework, and overlap |
| Material readiness | Surface operations blocked by unavailable inputs | Requires reliable material signals; no integration is claimed |
| Setup/changeover | Account for relevant sequence-dependent setups | Determine which setup families matter |
| Priorities/due dates | Express priorities and show trade-offs | Customer owns priority policy |
| Disruption response | Replan after downtime, late material, rush demand, or changed estimates | Show downstream impact and schedule movement |
| Evaluation | Explain lateness, overload, bottlenecks, and conflicts | Agree on metric definitions |
| Scenario comparison | Compare alternatives with the accepted plan | Expose assumptions, not false certainty |
| Human approval | Review and accept proposed plans | Operational authority remains with the manufacturer |

## Candidate inputs
Orders, quantities, release/due dates, priorities; operations, routings, precedence and processing estimates; resource definitions, capacity, calendars and downtime; material requirements and availability; setup requirements; shifts; and actual progress/disruptions when available. Missing, stale, estimated, or contradictory inputs must be visible and must not be treated as confirmed.

## Candidate outputs
A time-phased schedule by order/operation/resource; feasibility and constraint status; late-order risk; resource loading and bottleneck visibility; schedule change summaries; explanations of material schedule movements; and a review/approval state.

## Constraint categories
Potential hard constraints include resource availability, precedence, material readiness, and mutually exclusive resource use. Potential soft objectives include due-date performance, priority adherence, setup reduction, flow time, and schedule stability. A hard constraint must never be silently downgraded to a preference; customers define exceptions and authority.

## Product quality principles
- Feasibility and violations are explicit.
- Assumptions and input freshness are visible.
- Replanning is controlled and explainable.
- Users can compare proposals with the accepted plan.
- Approval authority remains with the customer.
- Do not claim optimality unless objective, constraints, and proof standard justify it.

## Non-goals pending validation
Universal support for every manufacturing model; automatic dispatch or machine control; predictive maintenance, forecasting, procurement, inventory optimization, or quality management as separate domains; workforce surveillance; autonomous approval; guaranteed integration with named ERP/MES/MRP providers.

## Open decisions
Initial segment, scheduling granularity, minimum input set, hard/soft constraint policy, planning horizon, explainability, and acceptable replanning behavior remain discovery questions. No technical design is selected.