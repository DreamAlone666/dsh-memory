# Session compatibility across DSH 0.2 and 0.3

## Problem

The Session Store split moved `foldSurface` out of `dsh-session`. Cold titles moved from the cache service to the projection registry. Both tested releases reject the old generic plugin message source when writing a v4 Session, so a worker could fail before its first model call even if the Host loaded.

## Decision

Read the old module namespace and import the store only when the old export is absent. Declare Host imports as peers so DSH resolves them for linked packages. Prefer the new projection methods, requesting only `title`. Never retry a cache miss or failure through a second API.

Write worker messages with `kind: 'plugin:dsh-memory'`, the identity assigned to this plugin by DSH's v3-to-v4 converter. Replay accepts both that identity and the exact legacy wrapper. Evidence matching, review identity, and proposal validation do not change.

## Alternatives considered

Static imports from either package break the other generation at load time. Duplicating the surface fold risks changing which events become evidence. Reclassifying plugin messages as human input would misattribute their origin.

## Consequences

No user data migration or receipt rewrite is needed. The standard Web Connection override remains for 0.2. The isolated Web check exercises both module layouts, actual title projections and worker replay against persisted logical events.
