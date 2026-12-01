# Élément innovant — Détection runtime & réponse automatique (SOAR)

## Falco (détection)
Falco surveille les appels système des conteneurs via une sonde **eBPF** et lève
des alertes en temps réel. Des **règles personnalisées** (`k8s/falco/falco-rules.yaml`)
ont été ajoutées pour JobBoard (ex. lecture de `/etc/passwd`, shell dans un conteneur).

## Falco Talon (réponse automatique — SOAR)
Falco Talon est un **moteur de réponse** : il réagit aux événements de Falco et
exécute automatiquement une action. Chaîne complète :

```
Attaque → Falco (détecte) → Falcosidekick (transmet) → Falco Talon (réagit) → pod terminé
```

### Règle de réponse (`k8s/falco/talon-values.yaml`)
Si un **shell** est ouvert dans un conteneur du namespace `jobboard`, Talon
exécute l'action `kubernetes:terminate` → le pod compromis est **tué**, puis
Kubernetes recrée un pod sain (auto-réparation).

### Installation (résumé)
```bash
# Falco + Falcosidekick + Talon (chart Falco >= 6.0.0)
helm upgrade falco falcosecurity/falco -n falco --reuse-values -f k8s/falco/talon-values.yaml \
  --set responseActions.enabled=true \
  --set falcosidekick.enabled=true \
  --set falcosidekick.config.webhook.address=http://falco-talon:2803
```

### Preuve
Lors de la démo : ouverture d'un shell dans le backend → la session est tuée
(`exit code 137`), les logs de Talon montrent l'action `Terminate Pod ... status=success`,
et un nouveau pod backend est recréé automatiquement.

## Valeur
La chaîne couvre tout le cycle : **Prévention** (pipeline) → **Détection** (Falco)
→ **Réponse automatique** (Talon) → **Auto-réparation** (Kubernetes).
