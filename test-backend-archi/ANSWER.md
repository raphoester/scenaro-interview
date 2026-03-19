# Détail de la solution: moteur de replay

---

## 1. Le problème

Scenaro permet aux propriétaires de sites e-commerce de personnaliser un assistant vocal/textuel via des **ScenarioVersions**. Les **ScenarioVersions** sont des configurations de prompts compilées.

Quand un product owner modifie un prompt, il n'existe aujourd'hui aucun moyen systématique de vérifier si le changement est une amélioration avant de passer en production.

L'objectif est de construire un système qui **rejoue une conversation avec une nouvelle ScenarioVersion** et compare le comportement avec l'original, en produisant une évaluation.

---

## 2. Ce qu'on teste réellement

La première question : qu'est-ce qui change entre la V1 et la V2 d'une **ScenarioVersion** ?

Une **ScenarioVersion** contient :

- `system_prompt_data`: la personnalité, les règles et la stratégie de l'assistant
- `icebreaker_prompt_data`: la phrase d'accroche
- `features[].description`: instructions par fonctionnalité, compilées dans le system prompt
- `tools[].description_prompts`: comment les tools sont décrits au LLM
- `tools[].responses[].instruction_prompt`: instructions injectées dynamiquement dans les messages de retour de tool

**Une idée de MVP plus simple pourrait consister en la limitation du scope au system prompt.** Mais à la réflexion, réduire le scope ne réduit pas la complexité, donc on décide de tester n'importe quel changement. Donc chacun de ces champs est un levier à évaluer dans le test.

---

## 3. Le moteur de replay

Une conversation n'est pas une liste plate de messages. C'est un arbre (via `parent_message_id`), impliquant des sorties LLM, des appels et des résultats de tools tous interdépendants.

Rejouer signifie décider : **qu'est-ce qu'on injecte tel quel (verbatim), et qu'est-ce qu'on régénère ?**

**Messages utilisateur -> injectés verbatim.** Ils proviennent de la vraie conversation historique V1 (ou d'un scénario de test conçu). Aucun LLM ne les génère.

**Messages LLM -> régénérés** avec le system prompt de V2. C'est l'intérêt du test.

**Résultats de tools -> c'est la décision difficile.**

L'approche naïve est de figer les résultats de tools V1 et de les rejouer (mocks). Mais en faisant ça on a un problème, car si le LLM de V2 appelle un tool avec des arguments différents, il y aura un mismatch au niveau des résultats.

**L'approche retenue : une couche de tools fake.** Plutôt que de figer les résultats bruts de V1, on construit des implémentations en mémoire de chaque tool. Un catalogue produits fake, un panier fake... seedés avec les données des résultats de tools de la conversation originale. Ce qui donne :

- Des résultats déterministes et reproductibles
- Un état cohérent entre les tools (le panier reflète réellement les appels `add_to_cart`)
- Des réponses sensées même si V2 appelle les tools avec des arguments légèrement différents

**Les fakes statiques** (catalogue produits) doivent être seedés. **Les fakes stateful** (panier, état de session) non. Ils démarrent vides et sont mutés naturellement pendant le replay.

**Point débattable :** si V2 appelle un tool avec des paramètres complètement différents (ex. chercher "bordeaux rouge" alors que le fake ne contient que des rosés), il ne retourne rien, et le LLM répond en conséquence. Ce n'est pas un bug dans le fake ; c'est un vrai signal de divergence. Le fake le fait remonter correctement.

---

## 4. Sourcing des messages utilisateur

Les messages utilisateur sont des inputs historiques fixes injectés verbatim. **Mais il y a une limite structurelle :** chaque message utilisateur dans la conversation originale a été écrit en réponse à la V1. Si la V2 répond différemment, le message utilisateur suivant peut devenir contextuellement incohérent.

Exemple tiré du sample : l'utilisateur dit _"Non, je ne suis pas très fan du Tavel"_, ce qui n'a de sens que si Louis a mentionné le Tavel. Si le Louis V2 ne mentionne pas le Tavel, cette réplique est hors contexte.

**C'est accepté comme une limite connue du replay.** La dégradation de cohérence au fur et à mesure que V2 diverge de V1 est elle-même un signal. Elle indique à quel point le flux conversationnel a changé. L'alternative (un LLM qui génère des réponses utilisateur contextuellement adaptées) est plus fragile et plus difficile à évaluer. Pour le MVP, des messages fixes avec des limites documentées est le bon choix.

**Évolution de l'approche :** plutôt que de rejouer de vraies conversations historiques, le pattern plus solide est de **concevoir des scénarios de test synthétiques**: une séquence de messages utilisateur représentant un scénario connu (ex. "client cherchant un rosé pour l'été"). Cela donne un contrôle total sur l'input, rend le test reproductible, et permet de configurer le fake précisément autour du flux attendu. V1 et V2 tournent côte à côte contre le même scénario, rendant la comparaison équitable.

---

## 5. Stratégies d'évaluation

Le doc spécifie _"évaluations binaires et factuelles"_ sans donner plus de détails.

Voici une proposition de framework d'évaluation en trois niveaux, par ordre de complexité d'implémentation :

1. **Checks binaires**: Le LLM a-t-il appelé `add_to_cart` ? a-t-il appelé `highlight_products` avant de mentionner des noms de vins ? Entièrement automatisable, déterministe, zéro ambiguïté. -> **MVP**
2. **Checks factuels**: a-t-il recommandé les bons IDs produits ? le filtre de recherche correspondait-il à la demande utilisateur ? Également automatisable depuis les arguments d'appels de tools enregistrés. -> **MVP**
3. **Checks qualitatifs**: le ton était-il meilleur ? la conversation plus naturelle ? La revue humaine est possible out of the box, mais un LLM-as-judge serait plus smart. -> **Hors MVP**

**Point débattable :** le LLM-as-judge introduit son propre non-déterminisme. Pour un système conçu pour valider la qualité des prompts, utiliser un LLM pour évaluer un LLM nécessite un calibrage soigneux et est lui-même un problème de prompt engineering.

---

## 6. Architecture

**API Design:**

- `POST /test-runs` -> accepte le scénario + les IDs de ScenarioVersion V1/V2 -> retourne un `run_id` (async)
- `GET /test-runs/:id` -> retourne le statut + l'export de comparaison complet

**Le run est async**: deux conversations LLM avec plusieurs tours prennent du temps. Le client poll ou s'abonne.

**Le scénario de test est un artifact de première classe**: les séquences de messages utilisateur et les configurations de fake doivent être versionnées et réutilisables. Sinon chaque changement de prompt nécessite de reconfigurer le test depuis zéro.

---

## 7. Interface non-tech

Le doc cible des **product owners**, pas des ingénieurs. Toute la couche technique (configuration des fakes, internals du recorder, séquences d'appels de tools, etc...) doit être invisible.

Ce que voit le product owner :

- Un moyen de décrire un scénario de test en langage naturel ("un client cherchant un rosé pour l'été")
- Une timeline côte à côte lisible du comportement V1 vs V2
- Des verdicts clairs sur les critères binaires/factuels

**Question ouverte non adressée par la spec :** qui configure le catalogue fake ? Un product owner ne peut pas être censé écrire des données de fixture. Soit le système les dérive automatiquement d'un snapshot du catalogue, soit il embarque un dataset par défaut sensé.

---

## Récap des points débattables

| Décision                                                    | Justification                                      | Débattable parce que                                 |
| ----------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------------- |
| Fakes plutôt que mocks                                      | La qualité des arguments est un signal             | Plus de travail d'implémentation en amont            |
| Messages utilisateur fixes                                  | Plus simple, la divergence est elle-même un signal | La cohérence se dégrade quand V2 diverge             |
| Scénarios de test synthétiques plutôt que replay historique | Reproductible, contrôlé, équitable                 | Ne reflète pas le comportement réel des utilisateurs |
| Éval binaire/factuelle pour le MVP                          | Déterministe, automatisable                        | Rate les améliorations qualitatives                  |
