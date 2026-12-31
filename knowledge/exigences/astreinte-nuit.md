---
type: ServiceRendu
title: Astreinte de nuit
description: Service qui prend le relais du support client entre 20 h et 8 h.
x-socle-assertions:
- key: I01
  property: dureeConservation
  kind: declared
  value: P12M
  valid_from: 2026-06-01
  evidence:
  - source: compte-rendu-astreinte
    locator: 'ligne 8 : « La fiche du service prévoit de garder ses journaux 12 mois depuis le 1er juin
      2026. »'
    stance: supports
    revision: sha256:8d8c0d68d47adb3b974f1e3e264e69a103e20475709841c2a2df7400c13623ae
- key: I05
  property: dureeConservation
  kind: prescribed
  value: P6M
  valid_from: 2027-01-01
  evidence:
  - source: note-conservation-6-mois
    locator: 'ligne 5 : « À partir du 1er janvier 2027, les journaux de l''astreinte de nuit doivent être
      conservés 6 mois. »'
    stance: supports
    revision: sha256:349ca003e58eb13df72576c53075fd9ef1f38568aeac3e8889f5e32729024884
- key: I02
  property: soumisA
  kind: observed
  target: exigences/EX-2
  evidence:
  - source: compte-rendu-astreinte
    locator: 'ligne 12 : « Mesure du 14 décembre 2026 : la première réponse aux tickets critiques a pris
      4 heures en moyenne, au lieu des 2 heures exigées. »'
    stance: supports
    revision: sha256:8d8c0d68d47adb3b974f1e3e264e69a103e20475709841c2a2df7400c13623ae
- key: I03
  property: satisfait
  kind: observed
  target: exigences/EX-2
  valid_from: 2026-12-14
  evidence:
  - source: compte-rendu-astreinte
    locator: 'ligne 12 : « Mesure du 14 décembre 2026 : la première réponse aux tickets critiques a pris
      4 heures en moyenne, au lieu des 2 heures exigées. »'
    stance: contradicts
    revision: sha256:8d8c0d68d47adb3b974f1e3e264e69a103e20475709841c2a2df7400c13623ae
- key: I06
  property: dureeConservation
  kind: prescribed
  value: P24M
  valid_from: 2027-01-01
  evidence:
  - source: note-conservation-24-mois
    locator: 'ligne 5 : « À partir du 1er janvier 2027, les journaux de l''astreinte de nuit doivent être
      conservés 24 mois. »'
    stance: supports
    revision: sha256:bbd822d575dd71b509f926def172d3da6ed30276049403bf456d00c2f5227a07
- key: I04
  property: soumisA
  kind: derived
  target: exigences/EX-4
  valid_from: 2027-01-01
  evidence:
  - source: compte-rendu-astreinte
    locator: 'ligne 17 : « À partir du 1er janvier 2027, tout appel de nuit doit être consigné dans un
      ticket avant 9 h. »'
    stance: supports
    revision: sha256:8d8c0d68d47adb3b974f1e3e264e69a103e20475709841c2a2df7400c13623ae
sources:
- id: note-conservation-24-mois
  resource: /raw/note-conservation-24-mois.md
- id: compte-rendu-astreinte
  resource: /raw/compte-rendu-astreinte.md
- id: note-conservation-6-mois
  resource: /raw/note-conservation-6-mois.md
x-socle-classification: interne
generated:
  by: claude/essai-lot-a1
  at: 2026-12-31T14:30:00Z
verified:
- by: human:rapidoo
  at: 2026-12-31T14:01:27Z
  x-socle-content-hash: sha256:0d39fd8e969628037f779dc7257f4fac206ad77a8bca2991515d3691d4a5c320
- by: human:rapidoo
  at: 2026-12-31T16:47:18Z
  x-socle-content-hash: sha256:9eacb8df1c756d6a2b255ebf343c7bfdb427fd0117536675919e16f5c44ef8ce
---
> À partir du 1er janvier 2027, les journaux de l'astreinte de nuit doivent être conservés 24 mois.

> L'astreinte de nuit prend le relais du support client entre 20 h et 8 h.

> La fiche du service prévoit de garder ses journaux 12 mois depuis le 1er juin 2026.

> Mesure du 14 décembre 2026 : la première réponse aux tickets critiques a pris 4 heures en moyenne, au lieu des 2 heures exigées.

> À partir du 1er janvier 2027, les journaux de l'astreinte de nuit doivent être conservés 6 mois.
