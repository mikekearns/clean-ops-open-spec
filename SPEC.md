# Clean Ops Open Spec — v2.5

A vendor-neutral, machine-readable JSON-LD format for describing, exchanging, and verifying cleaning plans across property management systems, turnover apps, CMMS platforms, and inspection tools.

Canonical home: https://cleanopsopenspec.org — this file is a point-in-time snapshot matching the version tagged above. See CHANGELOG.md for how the format got here.


## 01 · Overview

*A cleaning plan is a tree of tasks.*

Every .cleanops document is plain JSON-LD. It describes where work happens, what must be done, the order it must happen in, and what proves completion.

**Requirements**

- Use CleaningPlan as the top-level @type.
- Declare the canonical <a href="https://json-ld.org/" target="_blank" rel="noopener">JSON-LD</a> @context.
- Give every task a stable task_id.
- Version the plan and each task independently.

```json
{
  "@context": "https://cleanopsopenspec.org/context.jsonld",
  "@type": "CleaningPlan",
  "plan_id": "property-01",
  "version": "2.5",
  "zones": []
}
```

**Notes**

- The .cleanops extension remains provisional.
- Unknown fields must be preserved during a lossless round trip.


## 02 · Hierarchy

*One tree, any scale.*

A dot-separated zone.path addresses the same structure from a single suite to a multi-building campus: site, level, zone, room, fixture, and task.

**Requirements**

- Paths are lowercase and machine-safe.
- Sibling keys must be unique.
- Every zone may expose a qr_code_url.
- Moving a task does not change its task_id.
- zone_type (v2.5) categorizes the zone — restroom, food_prep, clinical, iso_lab, office, exterior, mechanical, or general — so a validator can flag an unsafe route between zone types without parsing labels (see Chapter 05).
- surface (v2.5) names the zone's dominant material, e.g. marble, terrazzo, rubber, or lvt, so a task's chemicals can be checked against it without re-stating the surface on every task (see Chapter 04).

```json
{
  "zone": {
    "path": "building.floor_3.zone_03.primary_bath.vanity",
    "label": "Primary bath vanity",
    "zone_type": "restroom",
    "surface": "marble",
    "qr_code_url": "https://example.org/z/8f2a1c1e"
  }
}
```

**Notes**

- Consumers may render only the hierarchy levels relevant to their operation.
- QR URLs should resolve to the current version while preserving prior audit references.
- zone_type and surface are optional — omit them and a validator simply skips the checks that depend on them.


## 03 · Task Object

*The task is the durable unit of work.*

The task object binds human instructions to machine-enforceable controls. IDs survive edits; labels and instructions may evolve with semantic versions.

**Requirements**

- task_id is required and immutable.
- label must be readable without inspecting parent objects.
- order_rank is an integer within the zone.
- recurrence distinguishes routine, turnover, and deep-clean work.
- after_dwell_of (v2.4) marks a task as the return step for another task's background dwell, and stays locked until that dwell elapses — see Chapter 05.
- duration_sec (v2.5) estimates hands-on labor time, in seconds, separate from any chemical's dwell_sec — the basis for a true minimum-turnover calculation (see Chapter 05).
- task_class (v2.5) tags a task's role in the sequence — general, high_surface, floor, ppe_change, disinfect, restock, safety_check, or reset — so ordering and cross-contamination rules can be checked without parsing the label text.
- surface_tags (v2.5) overrides the zone's surface for this one task, when it touches a different material than the zone's default.

```json
{
  "task_id": "tsk_01HZX9Q3",
  "label": "Wipe disinfected surfaces once dwell is complete",
  "order_rank": 40,
  "after_dwell_of": "tsk_01HZX9Q2",
  "proof_required": true,
  "task_class": "general",
  "duration_sec": 90,
  "version": "1.0.0"
}
```

**Notes**

- Task revisions increment version without replacing task_id.
- Instructions should be imperative and observable.
- Splitting one task into an apply step and a return step is a definition change: the apply step keeps its task_id with a major task-version bump, and the return step gets a new task_id.
- duration_sec and task_class are optional metadata — a plan without them is still valid; a validator that uses them just has more to check.


## 04 · Chemicals & Safety

*Safety rules travel with the task.*

Product, dilution, wet-contact time, PPE, hazards, and lockout instructions live beside the work they constrain.

**Requirements**

- dwell_sec is measured in seconds.
- PPE is an array of explicit equipment labels.
- Product references should include an SDS or internal catalog ID.
- A safety hold blocks completion until released.
- chemicals is an array — a single object is accepted for one product and treated as a one-item array.
- dwell_mode (v2.4) sets enforcement: advisory (default, v2.3 behavior), blocking, or background.
- rewet_check (v2.4), if true, restarts a background timer when the cleaner reports dry surfaces and reapplies.

```json
{
  "chemicals": [{
    "product": "Sporicidal hydrogen peroxide",
    "dilution": "RTU",
    "dwell_sec": 300,
    "dwell_mode": "background",
    "timer_label": "AHP dwell, ICU bay 12",
    "rewet_check": true,
    "ppe": ["N95 respirator", "isolation gown", "nitrile gloves"]
  }]
}
```

**Notes**

- The format does not certify products or prescribe clinical policy.
- Implementations should display safety controls before execution begins.
- A background dwell does not block the checklist — see Chapter 05 for the runtime rules and the linked return task (after_dwell_of, Chapter 03).
- Implementations may infer a hazard class (e.g. chlorine/bleach, acid, ammonia) from the product name to flag an unsafe sequence, or check a product against a zone's surface (v2.5, Chapter 02) or a task's surface_tags (v2.5, Chapter 03) — this is validator-side inference, not a stored field.


## 05 · Sequencing & Exceptions

*order_rank is binding, not a suggestion.*

Conformant software executes tasks in ascending order. Skips require an exception with a reason, actor, and timestamp that remains in the audit history. A background dwell (v2.4) is the one case where working ahead is not a skip.

**Requirements**

- Do not complete rank N while a lower rank remains open.
- Exceptions must never silently rewrite the plan.
- Capture the responsible actor.
- Record timestamps as <a href="https://www.iso.org/iso-8601-date-and-time-format.html" target="_blank" rel="noopener">ISO 8601</a> UTC.
- Completing a task whose chemical has dwell_mode: "background" starts a timer and lets the checklist advance — the linked return task (after_dwell_of) stays locked until the timer elapses.
- Working ahead past a locked return task is not a skip and needs no exception; completing a return task before its dwell ends does.
- A blocking dwell (dwell_mode: "blocking") keeps that task's own checkbox disabled until dwell_sec has elapsed.
- task_class (v2.5) lets a validator catch a floor task ranked ahead of a high_surface task in the same zone — debris falling onto a just-mopped floor.
- zone_type (v2.5) lets a validator flag a route that moves from a restroom zone straight into a food_prep zone with no ppe_change task logged in between.
- duration_sec (v2.5), summed across a zone's tasks plus any blocking dwell_sec and unabsorbed background dwell_sec, gives the true minimum turnover time — a scheduled window shorter than that is a scheduling bug, not a performance problem.

```json
{
  "exception": {
    "reason": "Room occupied — return after 14:00",
    "actor_id": "usr_204",
    "timestamp": "2026-11-23T18:42:00Z"
  }
}
```

**Notes**

- Offline clients may queue exceptions, but must retain the device timestamp.
- A supervisor may require review by local policy.
- This same exception shape covers an early return-task completion — reason, actor, and timestamp — recorded like any other skip.


## 06 · Versioning

*task_id outlives the plan around it.*

Plan versions describe the document release. Task versions describe definition changes. Execution records point to both so history remains reconstructable.

**Requirements**

- Use semantic versioning for the specification.
- Preserve task_id across non-destructive edits.
- Store plan_version and task_version on completion.
- Never mutate a signed audit record.
- For a background or blocking dwell (v2.4), the completion record should also carry dwell_started_at, dwell_met_at, and dwell_elapsed_sec so the contact time is provable, not just claimed.

```json
{
  "completion": {
    "task_id": "tsk_01HZX9Q2",
    "plan_version": "2.4.0",
    "task_version": "1.2.0",
    "completed_at": "2026-11-23T19:11:00Z",
    "dwell_started_at": "2026-11-23T19:01:00Z",
    "dwell_met_at": "2026-11-23T19:11:00Z"
  }
}
```

**Notes**

- Breaking schema changes require a new major version.
- Deprecations should remain readable for at least one major release.
- v2.3 readers ignore the new v2.4 fields under JSON-LD rules and still load v2.4 plans — the return task just shows as an ordinary later task, without the lock.


## 07 · Import & Export

*Plain JSON travels anywhere.*

A .cleanops file has no proprietary wrapper. Scheduling tools, inspection apps, portals, and spreadsheets may import it directly or produce a conformant export.

**Requirements**

- UTF-8 JSON is the canonical interchange form.
- JSON-LD expansion must not lose extension fields.
- CSV exports are projections, not canonical plans.
- Validate before import and report every rejected path.

```json
{
  "export": {
    "format": "application/ld+json",
    "spec_version": "2.4",
    "generated_at": "2026-11-23T20:00:00Z",
    "checksum": "sha256:…"
  }
}
```

**Notes**

- Webhooks should transmit IDs and versions, not display labels alone.
- Checksums are recommended for stored or signed artifacts.


## 08 · Photo Proof

*Documentation lives on the task, not a separate report.*

When proof_required is true, the task cannot complete without evidence captured at or after execution. Multi-photo proof may describe wide or segmented zones.

**Requirements**

- Evidence includes a capture timestamp.
- Associate every asset with task_id and completion_id.
- Declare minimum and maximum photo counts.
- Retention and privacy remain implementation policy.
- Put proof_required on the return task, not the apply task, for a background or blocking dwell (v2.4) — evidence taken at application cannot show the contact time was met.
- Proof on a return task (after_dwell_of) must be timestamped at or after the apply task's dwell_met_at, unless an exception was logged under Chapter 05.

```json
{
  "proof": {
    "required": true,
    "min_items": 2,
    "items": [{"type": "image", "captured_at": "2026-11-23T19:10:24Z"}]
  }
}
```

**Notes**

- Do not embed large media blobs in the plan document.
- Implementations should use durable URLs plus integrity metadata.


## 09 · QR Lookup

*One scan, the right view — whatever the building.*

A QR code is a door into the plan, and different applications need different doors. A guest suite wants one hidden code for the whole turnover; a tower wants one per zone plus a public spill-report code in the lobby; a job site wants a code per build phase; a mechanical room wants a code on the furnace itself. qr_codes is a list, and each code declares what it covers, who scans it, and what it opens.

**Requirements**

- qr_codes is an array; a zone may carry zero, one, or several codes. qr_code_url remains a shorthand for a single staff checklist code.
- scope declares coverage: plan, level, zone, phase, or asset. A plan- or level-scoped code may be shared by many zones.
- audience declares who scans it: staff, inspector, guest, resident, or public. Non-staff codes must never expose chemicals, access notes, or other zones.
- opens declares the action: checklist, status, report_issue, log, or punch_list.
- Every url is opaque and stable, and resolves to the latest published version — editing the plan never requires reprinting.
- Print a short_code under every QR for manual lookup when a camera fails.
- A scan records presence and time; it is not proof of completion on its own.

```json
{
  "zone": {
    "path": "tower_b.lobby",
    "qr_codes": [
      {
        "url": "https://example.org/z/8f2a1c1e",
        "scope": "zone",
        "audience": "staff",
        "opens": "checklist",
        "placement": { "mount": "behind_desk", "height_cm": 100 }
      },
      {
        "url": "https://example.org/z/41c09b7d",
        "scope": "level",
        "audience": "public",
        "opens": "report_issue",
        "placement": { "mount": "notice_board", "height_cm": 150 }
      }
    ]
  }
}
```

**Notes**

- Pick scope by how the work is dispatched: per turnover → plan; per room round → zone; per build phase → phase; per machine → asset.
- Place staff codes on the staff side — inside cabinet or closet doors in rentals and homes, behind desks in lobbies, outside the door for rooms that must not be entered wet.
- Laminate or use weatherproof labels for wet, exterior, and construction locations; phase codes are retired and replaced when the phase closes, and the old URL redirects to the closed punch list.
- Resolvers should redirect retired codes to their successor and keep old IDs answering for audits.
