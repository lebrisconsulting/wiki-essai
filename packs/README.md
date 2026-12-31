# Packs de domaine

Un pack ajoute un domaine sans modifier le noyau. C'est le test de généricité du projet.

| Fichier | Rôle |
| --- | --- |
| `questions.yaml` | Questions auxquelles le domaine doit répondre. **À écrire en premier.** |
| `pack.yaml` | Types et propriétés permis, avec leurs types reliés et leur cardinalité |
| `ontology.yaml` | Les mêmes types en LinkML, pour RDF et SHACL |
| `extraction.md` | Consignes données au compilateur |

Les noms doivent être distincts de ceux de LOKF : `Service` ou `predicate` provoquent un conflit.
Un verbe vague comme « concerne » n'est pas une relation : il ne permet aucune conclusion.
