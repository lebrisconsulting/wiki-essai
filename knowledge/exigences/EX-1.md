---
type: Exigence
title: Conservation des journaux
description: Durée de conservation des journaux du support.
sources:
  - {id: note-2024, resource: /raw/note-2024.md}
  - {id: politique-2026, resource: /raw/politique-support-2026.md}
generated: {by: compilateur/0.1, at: 2026-12-01T09:00:00Z}
verified:
  - {by: "human:relecteur", at: 2026-12-02T09:00:00Z, x-socle-content-hash: "sha256:7ad7430fc23d936e7f8802e0495e2bed616d35ce70b53e37a994afa47db3f1e2"}
x-socle-packs: [exigences@0.1]
x-socle-classification: interne
x-socle-assertions:
  - key: A00
    property: dureeConservation
    kind: prescribed
    value: P6M
    valid_from: 2024-01-01
    valid_to: 2025-12-31
    evidence: [{source: note-2024, locator: ligne 2, stance: supports}]
  - key: A01
    property: dureeConservation
    kind: prescribed
    value: P12M
    valid_from: 2026-01-01
    supersedes: A00
    evidence: [{source: politique-2026, locator: ligne 3, stance: supports}]
---
Les journaux du support doivent être conservés 12 mois depuis 2026.[^politique-2026]

[^politique-2026]: Politique de support 2026, ligne 3.
