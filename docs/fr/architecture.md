# Architecture de l'écosystème Protobuf (v2)

`Aegis-AI-Proto` contient les contrats protobuf partagés par la Gateway et Brain, et utilise `buf` pour générer les stubs gRPC. C'est la source de vérité des **contrats protobuf** ; d'autres contrats (activités Temporal, payloads HTTP et de stockage, JSON) existent ailleurs.

## Version 2 (MVP)

Neuf fichiers `.proto` définissent **huit services** ; `topology.proto` ne définit que des messages.

| Service | Rôle |
| --- | --- |
| `ScanService` | Démarrer et lire les scans, `WatchScanStatus`, `UpdateScanStatus`, rapports, bundle de debug et champs de rapport Crew |
| `VulnerabilityService` | Vulnérabilités avec `source`, `proof_level` et, dans `main`, `remediation = 11` ; preuves |
| `AgentService` | Enregistrement, vérification du secret opérationnel, liens d'upload, liste et résumé de statut |
| `AuthService`, `InternalAuthService` | Connexion, définition du mot de passe par invitation, opérations de compte et de profil |
| `CompanyService` | Onboarding, rotation et révocation du token de déploiement, flux de mise à jour d'entreprise, lecture d'audit |
| `BillingService` | Solde, ledger, ajustements, préflight et consommation |
| `PingService` | Prouve que son propre chemin RPC répond, pas la santé du cluster |

Les messages de topologie décrivent hôtes, conteneurs, processus et ports. Des champs comme payloads, loot et horodatages n'établissent pas une preuve signée cryptographiquement.

## Synchronisation CI/CD du code

`.github/workflows/proto-sync.yml` s'exécute lors des pushes sur `main` et `dev` (et sur `workflow_call`). Il génère les stubs Go et Python, retire l'appel `ValidateProtobufRuntimeVersion` des fichiers Python `_pb2.py` (cela ne garantit pas une compatibilité universelle) et pousse le code généré vers les dépôts Gateway et Brain.

- Pousser du code généré n'est pas un déploiement, et le succès dépend de l'exécution du workflow et des permissions des identifiants.
- Le workflow copie les stubs Go dans `internal/grpc/`, alors que la Gateway importe `internal/agrpc/aegis/v2`. Ne présumez pas que la synchronisation met à jour le package client actif.
- `main` définit `persist-credentials: false` au checkout afin que le token n'interfère pas avec le push inter-dépôts.
