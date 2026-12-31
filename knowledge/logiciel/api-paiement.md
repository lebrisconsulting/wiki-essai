---
type: Composant
title: API de paiement
description: Composant qui encaisse les paiements.
sources:
  - {id: tests, resource: /raw/rapport-tests.txt}
generated: {by: compilateur/0.1, at: 2026-12-01T09:00:00Z}
verified:
  - {by: "human:relecteur", at: 2026-12-02T09:00:00Z, x-socle-content-hash: "sha256:b75b6acb91dcd94d3ec35852554cc794cec0568f9281a5a0a940dba3bc55c7ab"}
x-socle-packs: [projet-logiciel@0.1]
x-socle-assertions:
  - key: C01
    property: corrige
    kind: observed
    target: logiciel/TK-9
    valid_from: 2026-12-01
    evidence: [{source: tests, locator: ligne 48, stance: supports}]
---
La version de décembre passe les tests de paiement.
