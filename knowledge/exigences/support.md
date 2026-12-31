---
type: ServiceRendu
title: Support client
description: Service qui traite les tickets et garde leurs journaux.
sources:
  - {id: fiche, resource: /raw/fiche-support.md}
  - {id: mesure, resource: /raw/mesure-decembre-2026.csv}
generated: {by: compilateur/0.1, at: 2026-12-01T09:00:00Z}
verified:
  - {by: "human:relecteur", at: 2026-12-02T09:00:00Z, x-socle-content-hash: "sha256:7d06a8362110c77c5ae029fff66043304d244c9ef427b293137f71955481f734"}
x-socle-packs: [exigences@0.1]
x-socle-assertions:
  - key: S01
    property: satisfait
    kind: declared
    target: exigences/EX-1
    valid_from: 2026-01-01
    evidence: [{source: fiche, locator: section 4, stance: supports}]
  - key: S02
    property: satisfait
    kind: observed
    target: exigences/EX-1
    valid_from: 2026-12-01
    evidence: [{source: mesure, locator: ligne 12, stance: contradicts}]
  - key: S03
    property: satisfait
    kind: observed
    target: exigences/EX-2
    valid_from: 2026-12-01
    evidence: [{source: mesure, locator: ligne 20, stance: supports}]
  - key: S04
    property: dureeConservation
    kind: declared
    value: P12M
    valid_from: 2026-01-01
    evidence: [{source: fiche, locator: section 4, stance: supports}]
  - key: S05
    property: dureeConservation
    kind: observed
    value: P8M
    valid_from: 2026-12-01
    evidence: [{source: mesure, locator: ligne 12, stance: supports}]
---
Le support déclare garder ses journaux 12 mois. La mesure de décembre n'en trouve que 8.
