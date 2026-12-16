# Schémas exécutables

Formes **exécutables** du [contrat de preuve](../docs/fr/proof-contract.md). Le
contrat en prose fait foi ; ces schémas en sont la traduction machine, sans
changement sémantique. En cas de divergence, le contrat l'emporte et le schéma
est en défaut.

| Fichier | Objet | Consommé par |
|---|---|---|
| [`finding.schema.json`](finding.schema.json) | `Finding` + `Evidence` + `loot_data` (contrat §2–§4) | Worker-Pentest (validation en sortie), Brain (validation à l'ingestion) |

## Usage

JSON Schema **Draft 2020-12**. Validation côté producteur et côté Brain avec la
même source :

```python
import json
from jsonschema import Draft202012Validator

schema = json.load(open("finding.schema.json", encoding="utf-8"))
Draft202012Validator(schema).validate(finding)  # lève en cas de non-conformité
```

## Règles encodées

- Champs obligatoires d'un `Finding` : `vuln_type` (non vide), `severity` (enum
  majuscule), `target_endpoint` (présent, peut être vide), `description` (non
  vide), `evidences`.
- `source` et `proof_level` sont **optionnels sur le fil** (le Brain les remplit
  / recalcule, cf. contrat §2 note de compatibilité) mais, présents, doivent
  être des valeurs du contrat.
- `proof_level` ∈ {`detected`, `exploited`} ⇒ **au moins une** evidence (miroir
  de la règle Brain « un finding au-dessus de `unverified` exige une evidence »).
- Chaque `Evidence` exige `payload_used` (non vide) et `loot_data` ; chaque
  `loot_data` exige `tool` et `status` (enum).
- Clés supplémentaires **autorisées** partout (contrat §2.1, §3.1).

## Synchronisation

Ce fichier est la **source**. Les copies vendorées dans
`Aegis-AI-Worker-Pentest` et `Aegis-AI-Brain` doivent rester identiques à
celle-ci (même mécanisme que les stubs `aegis/v2/*`).
