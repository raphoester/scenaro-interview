# Challenge R&D : Replay de discussions pour validation des modifications de prompts

## Contexte

Scenaro propose des assistants vocaux et visuels personnalisables. Les comportements sont pilotés par des **prompts** compilés dans des **ScenarioVersion**. Lorsqu'un product owner modifie ces prompts, il n'a aujourd'hui **aucun moyen systématique** de vérifier que les changements améliorent ou dégradent le comportement avant mise en production.

L'objectif métier : **évaluer et valider des modifications de prompts** en rejouant des discussions existantes avec une nouvelle version de prompts, puis en appliquant des évaluations binaires et factuelles.

---

## Ressources à disposition

| Ressource | Rôle |
|-----------|------|
| **platform-api** | API : conversations, messages, ScenarioVersion |
| **voice-agent** | Agent vocal : prompts, LLM, tools |
| **Conversation** | Métadonnées |
| **Message** | Contenu des échanges |
| **ScenarioVersion** | Prompts compilés |

**Exemples :**

- [`examples/conversation-sample.json`](examples/conversation-sample.json)
- [`examples/scenario-version-sample.json`](examples/scenario-version-sample.json)

---

## Schéma du problème

```mermaid
flowchart LR
    subgraph Input["Entrées"]
        Conv[Conversation A]
        Msg[Messages A]
        SV1[ScenarioVersion V1]
        SV2[ScenarioVersion V2]
    end

    subgraph Problème["Problème central"]
        Q["Rejouer les messages de A avec V2 alors que A a été créée avec V1 ?"]
    end

    subgraph Output["Sorties attendues"]
        R1[Réponses V1 - originales]
        R2[Réponses V2 - rejouées]
        Compare[Comparaison]
        Verdict[Évaluation binaire / factuelle]
    end

    Conv --> Msg
    Msg --> Q
    SV1 --> R1
    SV2 --> Q
    Q --> R2
    R1 --> Compare
    R2 --> Compare
    Compare --> Verdict
```

---

## Challenge attendu

**Rejouer une conversation avec une version de prompts différente de celle utilisée à l'origine.**

### Stratégie d'implémentation

Quelle approche incrémentale adopter ?

### Questions d'architecture

Quelles questions d'architecture se posent ?

### Briques techniques

Quelles briques techniques à utiliser ?

### Ce qui sera jugé

Le **raisonnement**, le **questionnement** et l'**aspect incrémental** de la solution. On vise une approche MVP : tester, améliorer, concevoir, puis implémenter. L'objectif est de voir comment le candidat structure son approche et mène l'enquête.
