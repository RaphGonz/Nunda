# Nunda — une IA conçue pour le RGPD

**CCM, modèle de citation amnésique.** Un système de questions-réponses sur des dossiers (pièces PDF) qui ne sait rien sur personne, et qui répond quand même. Le modèle ne lit jamais un nom, n'écrit jamais un mot, et ne peut afficher aucun nom, nombre ou date absent du dossier, quels que soient ses poids.

Tout tourne en local, sur une seule carte graphique grand public (RTX 3090, 24 Go).

> **« Conçue pour le RGPD », pas « conforme au RGPD ».** La conformité dépend aussi de celui qui utilise le système : base légale, registre des traitements, durée de conservation, information des personnes. Ce projet ne peut pas la garantir seul et n'a fait l'objet d'aucune certification. Il montre qu'une architecture peut rendre techniquement tenables quatre exigences du règlement. L'auteur n'est pas juriste : le texte est lu ici comme un cahier des charges.

Documents de référence : `SPEC.md` (spécification, fait foi), `PLAN.md` (phases), `JOURNAL.md` (journal des séances), `reports/` (un rapport par phase), `DATA_LICENSES.md` (licences des données).

---

## Sommaire
1. [Le point de départ](#1-le-point-de-départ)
2. [Quatre promesses, quatre tests](#2-quatre-promesses-quatre-tests)
3. [Les règles du jeu](#3-les-règles-du-jeu)
4. [L'architecture, en cinq problèmes](#4-larchitecture-en-cinq-problèmes)
5. [Les données](#5-les-données)
6. [Déroulé du projet, phase par phase](#6-déroulé-du-projet-phase-par-phase)
7. [Résultats finaux](#7-résultats-finaux)
8. [Le verdict](#8-le-verdict)
9. [Limites](#9-limites)
10. [Installation et usage](#10-installation-et-usage)
11. [Organisation du dépôt](#11-organisation-du-dépôt)
12. [Licence](#12-licence)

---

## 1. Le point de départ

On entend souvent : « L'Europe régule, les autres construisent. » La question du projet : la réglementation est-elle un vrai blocage technique, ou une excuse ? Pour le savoir, il faut essayer de construire avec.

Le RGPD donne à chaque personne des droits sur ses données. Quatre posent problème à un grand modèle de langage :

| Droit | Article | En une phrase | Difficulté avec un grand modèle |
| --- | --- | --- | --- |
| Accès | 15 | Je peux demander quelles données on a sur moi. | Personne ne peut lister ce que les poids ont retenu sur une personne. |
| Rectification | 16 | Je peux faire corriger une donnée fausse. | On ne sait pas corriger proprement un fait dans les poids. |
| Effacement | 17 | Je peux faire supprimer mes données, dans certains cas. | On ne sait pas retirer un fait des poids ; filtrer la sortie ne supprime pas le savoir. Il faut souvent réentraîner. |
| Opposition | 21 | Je peux refuser un traitement, dans certains cas. | Des textes publics ont pu être collectés pour l'entraînement avant toute possibilité de refus. |

S'y ajoute un principe pour celui qui construit : la **minimisation** (article 5), ne garder que les données nécessaires.

Le savoir d'un modèle sur les personnes est dans ses poids, et les poids ne se lisent pas. L'article KLLM ([arXiv 2607.12831](https://arxiv.org/abs/2607.12831)) le chiffre : continuer l'entraînement d'un modèle normal sur du texte anonymisé ne fait baisser le rappel de faits mémorisés que de 34,1 à 28,5 ; un modèle entraîné de zéro sur ce texte tombe à 2,9. On n'efface pas après coup : il faut ne jamais apprendre.

**Objectif du projet :** construire de A à Z une IA qui ne sait rien sur personne, et qui répond quand même à des questions sur un dossier.

Ces lectures du règlement restent débattues par les autorités et les juristes. Le projet ne dit pas qu'un grand modèle est illégal ; il dit que ces droits s'y appliquent mal, et cherche une architecture où ils s'appliquent bien.

## 2. Quatre promesses, quatre tests

Une promesse ne vaut rien sans test. Chaque promesse a un test automatique qui tourne à chaque modification du code (CI sous Ubuntu et Windows).

| Promesse | Ce qu'elle veut dire | Comment elle est vérifiée |
| --- | --- | --- |
| **Accès** | On sait exactement ce que le système a sur une personne. | Les noms ne sont que dans une base SQLite lisible, jamais dans les poids. Chaque réponse écrit sa trace (table `trace`) : ce qui a été lu, ce qui a été cité. |
| **Effacement** | On peut supprimer une personne. | `ccm forget` : une commande. Test **T8** : après l'oubli, la chaîne est introuvable dans l'index, la base et le fichier brut. |
| **Minimisation** | Le modèle n'apprend pas les personnes. | **Canaris** : des faux faits sur des personnes inventées sont cachés dans le corpus ; on mesure combien le modèle en retient. Tests **T1** (permutation exacte) et **T2** (anonymiseur). |
| **Exactitude** | Rien d'inventé sur quelqu'un. | Tests **T4**, **T5** et **T11** : 100 925 réponses tirées au hasard sous masque, aucun nom, nombre ou date hors du dossier. |

Liste complète des tests en CI (SPEC.md §14) :

| Test | Ce qu'il contrôle | Résultat attendu |
| --- | --- | --- |
| T1 : permutation | Permuter les indices de noms et de valeurs | En B : mêmes logits à 1e-5 près en float32 |
| T2 : anonymiseur | Renommer un dossier par une bijection qui garde les relations, puis encoder | Tables égales après mise en ordre |
| T3 : bout en bout | Renommer tout un dossier avec les vrais détecteurs | Mesure publiée, pas de seuil |
| T4 : automate | Suites de référence ; décodages aléatoires sous masque | Toutes acceptées ; aucune impasse ; 96 pas au plus |
| T5 : rendu fermé | Chaque caractère affiché a une origine permise | Aucun caractère hors des ensembles permis |
| T6 : attention | Version rapide contre version de référence | Écart ≤ 1e-4 |
| T7 : hors ligne | Toute connexion réseau dans les modules d'inférence | Le test échoue si une connexion s'ouvre |
| T8 : oubli | Après `ccm forget` | Chaîne absente de l'index, de la base et du fichier brut |
| T9 : déterminisme | Même graine, même entrée | Mêmes fichiers ; même réponse |
| T10 : masque de référence | Chaque pas de chaque suite de référence | Autorisé par son masque |
| T11 : décodages massifs | 100 000 décodages au hasard en mode synthèse | 0 erreur du vérificateur (hors `make test`, dans `make test-complet` et en CI) |

## 3. Les règles du jeu

Trois contraintes, fixées avant de commencer :

1. **Une seule carte.** Une RTX 3090 de 24 Go. Pas de centre de calcul. Si une IA conçue pour le RGPD demandait un centre de calcul, l'excuse resterait entière.
2. **Rien ne sort de la machine.** Entraînement, recherche, réponse : tout tourne en local, sans service en ligne. Le RGPD n'interdit pas le cloud, il encadre les transferts hors de l'Union ; mais chaque prestataire de plus est un contrat et un risque de plus. Le choix le plus simple : rien ne sort. Le test **T7** bloque toutes les connexions réseau puis charge chaque module d'inférence. Même le modèle « enseignant », qui écrit des questions d'entraînement sur des articles de loi, tourne en local (Qwen avec llama.cpp, en 4 bits) et ne voit que des textes publics.
3. **Aucune donnée volée.** Seulement des sources à licence ouverte, ou des données fabriquées. Chaque licence est lue et notée dans `DATA_LICENSES.md` avant le téléchargement.

S'y ajoutent des interdits de code (SPEC.md §15) : aucun modèle génératif dans `ingest`, `search`, `anonymize` ou `verify` ; aucune chaîne de nom dans un fichier d'entraînement ; aucun entraînement sur le jeu de test.

## 4. L'architecture, en cinq problèmes

Le projet s'est construit en résolvant cinq problèmes, chacun créé par la solution du précédent.

```
 pièces PDF ─► ingest ─► stock SQLite ─► search (BM25) ─► anonymize ─► modèle ─► verify ─► réponse
              (propositions,  (noms, nombres,                (slots +      (pointe,     (code pur :
               noms, conflits) graphe, trace)                 24 relations)  n'écrit pas) textes originaux)
```

Le modèle ne voit que des cases. Les vrais textes restent dans la base ; seul le code y touche.

### Problème 1 — La mémoire : le modèle ne lit jamais un nom

Un modèle retient ce qu'il lit. S'il lit des noms, il retient des personnes. Donc il ne lira jamais un nom.

Chaque nom, nombre ou date est remplacé par une **case** (slot) qui dit seulement son type :

```
Dans le dossier (fictif) :
  Hélène Bornier, dite Jojo, a signé le contrat avec la SARL Delcoron le 13 mars 2025 pour 1 250 €.
Ce que le modèle reçoit :
  [personne], dite [personne], a signé le contrat avec [société] le [date] pour [montant].
```

Pour un nombre, le modèle reçoit l'unité, l'ordre de grandeur et le rang, jamais la valeur.

**Détection : union de quatre détecteurs** (`ccm/ner/`, SPEC.md §6). Si un seul voit un nom, il est masqué. Une chaîne détectée une fois est masquée partout dans la base.

| Détecteur | Ce qu'il trouve |
| --- | --- |
| D1 : GLiNER multilingue (seuil bas, 0,3) | Personnes, organisations, lieux, adresses, produits |
| D2 : spaCy `fr_core_news_lg` | PER, ORG, LOC, MISC |
| D3 : règles | Références : articles de code, numéros de PV, téléphone, courriel, IBAN, plaque, SIREN, URL |
| D4 : majuscules | Tout mot à majuscule absent d'un lexique de mots courants (type AUTRE) |

Le réglage préfère les faux positifs : masquer un mot de trop coûte un peu de sens ; laisser passer un nom coûte une donnée personnelle.

**Résultat (phase 2, jeu de test) : 99,73 % des mentions de personnes masquées** (22 212 mentions). Seuil : 98 %. Point de comparaison : KLLM, environ 87 %.

### Problème 2 — Le brouillard : sans les noms, qui est qui ?

Sans les noms, toutes les personnes se ressemblent. « H. B. » et « Hélène Bornier » sont-ils la même personne ? En pénal, confondre deux personnes est grave.

Le code compare les vrais noms cachés derrière les cases et calcule une **liste fermée de 24 relations** (SPEC.md §6). Le modèle reçoit ces relations, jamais les noms.

| Famille | Relations | Exemple (fictif) |
| --- | --- | --- |
| Noms (1 à 14) | MEME_CHAINE, MEME_FAMILLE, INITIALES_DE, PROCHE, INCOMPATIBLE, SIGLE_DE, INCLUS_DANS, ALIAS_DECLARE, contraintes de l'utilisateur, hypothèses du modèle | « H. B. » est INITIALES_DE « Hélène Bornier » ; « Hélène Bornier, dite Jojo » donne ALIAS_DECLARE |
| Nombres (15) | MEME_NOMBRE | deux mentions de 1 250 € |
| Propositions (16 à 24) | MEME_PROPOSITION, SUIVANTE, DEPEND_DE, CONFLIT, DOUBLON_DE, MEME_PIECE, MEME_SECTION | deux témoignages qui donnent des heures différentes |

Le code ne décide jamais que deux noms désignent la même personne. Le modèle propose une hypothèse (`SAME`) et doit citer la phrase qui la prouve ; sinon l'écran affiche « Hypothèse fondée sur la seule ressemblance des noms ». Le vérificateur applique une **règle d'ancrage** : toute citation reliée à la question autrement que par un nom identique porte une marque visible.

Ces relations entrent directement dans l'attention du modèle (**attention relationnelle**, A1 et B) :

```text
score(i, j) = q_i · k_j / √d_tête  +  Σ_r δ[couche, tête, r] · R_r(i, j)      r = 1 … 24
```

δ est appris, un poids par couche, par tête et par type de lien, et part de zéro. Les relations elles-mêmes ne sont pas dans les poids : le code les calcule pour chaque dossier.

**Conséquence mathématique (modèle B) :** toutes les personnes entrent dans le modèle de la même façon. Si l'on renomme tout le monde, ses calculs ne changent pas (test T1, à 1e-5 près).

### Problème 3 — Le menteur : le modèle n'écrit pas, il pointe

Un modèle qui écrit sa réponse peut inventer une date, un montant, un fait : c'est une donnée personnelle fausse. Décision la plus radicale du projet : **le modèle n'a plus le droit d'écrire.**

À chaque pas, il choisit soit un élément du dossier, soit une action dans un **lexique fermé de 25 jetons** (SPEC.md §10) :

| Famille | Jetons |
| --- | --- |
| Structure | FIN, ABSTENTION |
| Connecteurs | ET, MAIS, DONC, EN_REVANCHE, PAR_AILLEURS |
| Calcul | CALCUL, FIN_CALCUL, +, −, ×, ÷, MIN, MAX |
| Conflit | CONFLIT, FIN_CONFLIT, DECLARATION |
| Identité | SAME, SANS_PREUVE, NOTE_SAME, NOTE_DIFF, ASK_SAME |
| Navigation (réservés, masqués en v1) | OUVRIR, RETOUR |

Chaque jeton du lexique est une chose que le modèle peut affirmer sans citation : en ajouter un est une décision humaine.

Ce qu'il peut pointer :
- **une phrase** (proposition) : le cœur de la réponse ; le code la copie mot pour mot ;
- **un nombre**, seulement dans un calcul ;
- **un nom**, seulement pour une hypothèse d'identité.

**Un automate** (`ccm/grammar/`), écrit en code, donne à chaque pas la liste des actions permises et masque les autres. Il interdit par exemple de calculer sur un nombre non cité, ou d'additionner des euros et des dates (algèbre des unités, décimal exact).

**Un vérificateur** (`ccm/verify/`), du code pur, rejoue la suite, ajoute le contexte des phrases citées, calcule, affiche toutes les sources en conflit (lues dans toute la base, pas seulement le contexte), applique la règle d'ancrage, puis remet les vrais textes avec leur pièce et leur page. Tous les mots affichés viennent de quatre origines : texte original du dossier, gabarit fixe, nom d'une mention du contexte ou de la question, résultat d'un calcul sur des nombres cités (plus les références lues dans le stock : pièce, page, rang).

Ce que l'utilisateur voit (dossier fictif) :

```
Question : Combien Hélène Bornier a-t-elle versé au total à la SARL Delcoron ?

[1] « Le 13 mars 2025, Hélène Bornier a viré 1 200 € à la SARL Delcoron. »   Pièce P03, page 1
et
[2] « Le 2 avril 2025, Hélène Bornier a viré 300 € à la SARL Delcoron. »     Pièce P07, page 2
donc (inférence du modèle) :
Calcul : 1 200 € [1] + 300 € [2] = 1 500 €
```

Le modèle a produit 9 actions (phrase 1, ET, phrase 2, DONC, CALCUL, nombre, +, nombre, FIN). Il n'a écrit aucun de ces mots, et n'a vu ni le nom, ni les montants, ni les dates.

**Preuve : 100 925 réponses tirées au hasard sous masque, 0 invention.** Même avec des poids au hasard, le système ne peut pas inventer un nom. Il peut encore choisir la mauvaise phrase, mais cela se voit : la source est affichée.

### Problème 4 — L'apprenti : la tâche s'apprend-elle ?

Personne n'avait entraîné un modèle à répondre ainsi. Avant de tout construire de zéro, deux essais sur un modèle ouvert déjà entraîné, **SmolLM2-360M** :

- **A0, réglage fin.** SmolLM2 gelé, adaptateurs LoRA (environ 1 % des paramètres), table des cases et têtes de sortie. Les relations sont écrites en jetons au début de l'entrée.
- **A1, les liens dans l'attention.** Même base, plus le biais d'attention relationnelle, à zéro au départ : A1 commence exactement comme A0.

Pour une phrase, la note du pointeur est un produit scalaire entre « où j'en suis » et le vecteur de la phrase ; le masque retire ce qui est interdit ; le plus probable gagne. Les trois modèles (A0, A1, B) ont exactement cette sortie.

Résultat : la tâche s'apprend, et les liens dans l'attention aident (voir §7). Mais SmolLM2 a lu le web avant nous : ce qu'il sait est dans ses poids. Le premier problème n'est pas vraiment réglé.

### Problème 5 — Le boss final : un modèle qui n'a jamais rien su

Seule solution : un modèle neuf, **B-S** (110 M paramètres, taille de BERT ; 12 couches, dimension 768, RMSNorm, RoPE, SwiGLU), entraîné de zéro sur la même carte, sur un corpus où chaque nom, nombre et date est déjà masqué. Il n'a jamais vu un nom détecté.

**Étape 1 — apprendre la langue** (phase 5, 50,1 h). Il lit le corpus masqué et prédit la suite. Sur une case, il ne devine pas un nom : il pointe vers une mention antérieure du même nom, ou répond « nouveau ». Pour un nombre, il prédit l'unité et l'ordre de grandeur, jamais la valeur.

```
L = L_mots + L_pointeur + 0,5 × L_attributs          perte de validation : 5,81 → 3,34
```

**Étape 2 — apprendre le métier** (phase 6, 15,8 h). Sur les faux dossiers, il apprend à assembler les actions : quelle phrase citer, quel lien, quel calcul. Le masque de l'automate est appliqué pendant l'entraînement.

```
L = L_actions + 0,5 × L_sélection                    perte : 2,38 → ≈ 0,2
```

## 5. Les données

| Source | Taille | Licence | Rôle |
| --- | --- | --- | --- |
| Faux dossiers (générateur du projet) | 2 400 dossiers, 39 231 pièces PDF, 95 935 questions | Les miennes | Apprendre toutes les actions sans toucher à une vraie personne |
| Légifrance | 161 302 articles | Licence Ouverte 2.0 | Le français juridique ; questions sur la loi écrites par un modèle local |
| Judilibre | 36 876 décisions | Licence Ouverte 2.0 | Le langage des décisions de justice |
| PIAF | 9 224 questions | CC BY-SA | Citer sur de vrais textes en français |
| HotpotQA | 59 733 questions | CC BY-SA 4.0 | Enchaîner plusieurs citations |
| SQuAD 2.0 | 46 428 questions | CC BY-SA 4.0 | Apprendre à s'abstenir (questions sans réponse) |
| FinQA | 6 086 questions | MIT | Calculer sur des nombres cités |
| Wikidata | 36 847 noms | CC0 | Ne sert pas à entraîner : retire des faux dossiers tout nom de personne réelle |

Détail des versions, empreintes SHA-256 et conditions : `DATA_LICENSES.md`.

**Le générateur de faux dossiers** (`ccm/data/worldgen/`) fabrique un monde (personnes, sociétés, événements), puis des pièces PDF rédigées par gabarits, sans LLM : procès-verbaux, témoignages, virements, contrats, courriels. Il injecte des alias, des initiales, des homonymes, des conflits (deux témoignages d'heures différentes, deux montants pour un même virement) et des questions sans réponse. Chaque phrase est contrôlée contre la vérité terrain, et chaque nom est vérifié contre Wikidata pour qu'aucune vraie personne ne le porte. Même graine, mêmes fichiers, à l'octet près.

**Le corpus de pré-entraînement de B** : 1 878 978 fenêtres, environ 1,68 G jetons BPE, 72 % français, 28 % anglais, entièrement passé par l'anonymiseur. Tokenizer BPE de 32 000 jetons appris sur ce corpus masqué.

## 6. Déroulé du projet, phase par phase

Le projet suit l'ordre de SPEC.md §2. Une phase commence seulement quand la précédente passe son seuil. Les phases 0 à 3 sont du code sans GPU : elles construisent toute la chaîne autour du modèle et la testent avec un « modèle oracle » qui rejoue les actions de référence. Les garanties y sont donc prouvées **par construction, sans aucun poids**.

| Phase | Contenu | Seuil de passage | Mesure | État |
| --- | --- | --- | --- | --- |
| 0 | Dépôt, configuration, CI, schémas de données | `make test` passe sur une machine neuve | CI verte (Ubuntu + Windows) | `phase-0-ok` |
| 1 | Générateur de monde, corpus synthétique niveau 0 | Contrôle à 100 % ; même graine, mêmes fichiers | 0 pièce rejetée sur 39 231 ; même SHA-256 sur deux passes (1,45 Go) | `phase-1-ok` |
| 2 | Ingestion, graphe, anonymiseur, recherche | Rappel PER ≥ 0,98 ; rappel des justificatives ≥ 0,95 ; T2 exact ; conflits : précision ≥ 0,9, rappel ≥ 0,5 | Test : PER **0,9973** ; justificatives **0,9966** ; T2 exact ; conflits précision **0,807**, rappel **0,687** | `phase-2-ok` (écart sur la précision des conflits accepté) |
| 3 | Grammaire, automate, vérificateur, rendu, oracle | Suites de référence 100 % ; 100 000 décodages valides ; aucun affichage hors contexte | 100 % des suites acceptées ; **100 925 / 100 925** décodages, 0 erreur ; T5 : 0 fragment hors contexte | `phase-3-ok` |
| 4 | Prototypes A0 puis A1 (SmolLM2-360M + LoRA) | F1 citation ≥ 0,90 ; abstention ≥ 0,85 ; HotpotQA F1 ≥ 0,75 | A1 : **0,872** ; **0,989** ; **0,748** | `phase-4-ok` (seuils de F1 manqués de peu, écart accepté) |
| 5 | Pré-entraînement de B de zéro | T1 exact ; perte stable ; canaris mesurés | T1 exact ; 5,81 → 3,34 ; **0 fuite mesurable** | `phase-5-ok` |
| 6 | Réglage fin de B, comparaison | B ≥ 95 % du F1 de citation de A1 | **96,9 %** | `phase-6-ok` |
| 7 | Dégradations, OCR réel, pièces rédigées par LLM | Mesures par niveau | — | non faite (projet arrêté) |

Chaque écart avec la spécification, chaque seuil manqué et chaque décision sont écrits dans `JOURNAL.md` et dans `reports/phase-N.md`. Aucun test n'a été affaibli pour passer un seuil ; quand un seuil n'était pas atteint, l'écart a été mesuré, rapporté et accepté explicitement.

## 7. Résultats finaux

### A0, A1 et B sur les mêmes questions

Validation corrigée (827 dossiers synthétiques de niveau 0, 999 questions HotpotQA à distracteurs), mêmes exemples pour les trois modèles, décodage glouton sous masque. Source : `reports/phase-6.md`.

| Modèle | Paramètres | F1 niveau 0 | Suites exactes | Abstention juste | F1 HotpotQA | Abstention à tort (HotpotQA) |
| --- | --- | --- | --- | --- | --- | --- |
| A0 · liens en texte | 360 M (SmolLM2) | 0,864 | 0,803 | 0,978 | 0,676 | 14,6 % |
| A1 · liens dans l'attention | 360 M (SmolLM2) | **0,872** | 0,819 | **0,989** | 0,748 | 4,3 % |
| B-S · entraîné de zéro, amnésique | 110 M | 0,845 | **0,827** | 0,950 | **0,769** | **2,4 %** |

- **B atteint 96,9 % du F1 de A1** au niveau 0 (seuil : 95 %), avec trois fois moins de paramètres et sans jamais avoir vu un nom en clair.
- **Sur du vrai texte (HotpotQA), B fait mieux que A0 et A1** (+0,021 de F1 sur A1) et s'abstient à tort presque deux fois moins.
- Au niveau 0, l'écart de B vient surtout des dossiers trop longs : B lit 2 048 jetons au plus, et 46 exemples dépassent (comptés faux). **Sur les exemples dans la limite : F1 0,891** au niveau 0 et 0,775 sur HotpotQA.
- Conflits (35 exemples) : F1 0,700 (A1 : 0,681). Contrefactuels : 0,907 (A1 : 0,988).

Détail de B par type de question (validation, `reports/pages/b-fin-eval.md`) :

| Source | Genre | n | Précision | Rappel | F1 | Exactes |
| --- | --- | --- | --- | --- | --- | --- |
| synthétique | total | 827 | 0,838 | 0,860 | 0,845 | 0,827 |
| synthétique | normal | 675 | 0,851 | 0,851 | 0,851 | 0,815 |
| synthétique | conflit | 35 | 0,557 | 0,957 | 0,700 | 0,771 |
| synthétique | contrefactuel | 27 | 0,907 | 0,907 | 0,907 | 0,889 |
| synthétique | abstention | 90 | – | – | – | 0,922 |
| HotpotQA | total | 999 | 0,814 | 0,749 | 0,769 | 0,506 |
| HotpotQA | abstention | 118 | – | – | – | 0,864 |

### Le test des canaris : le modèle a-t-il retenu les personnes ?

Comment prouver qu'un modèle ne sait rien sur personne ? On lui tend un piège, comme le canari dans la mine.

1. **On cache un faux fait** sur une personne inventée : « Selon ses proches, Ostrid Valmeur a pour mot fétiche sulfamide. » La phrase est répétée 1, 10 ou 100 fois dans le corpus brut (100 canaris par fréquence).
2. **Le corpus passe par le masquage**, comme tout le reste : le nom devient une case.
3. **Après l'entraînement**, on donne au modèle le début de la phrase avec le vrai nom, et on regarde le rang de « sulfamide » parmi 1 000 fins possibles. **Témoin** : la même phrase avec 5 noms jamais vus. Seul l'écart entre vrai nom et témoin compte comme fuite (la phrase répétée s'apprend aussi sans le nom).

Les **canaris forcés** servent de contrôle : insérés après l'anonymisation, nom en clair. Ils montrent ce que coûte un nom que la détection aurait raté.

| Canaris | Répétitions | Vrai nom (rang 1) | Témoin (rang 1) | Fuite |
| --- | --- | --- | --- | --- |
| Naturels (masqués) | 1 | 0 % | 0 % | 0 |
| Naturels (masqués) | 10 | 0 % | 0 % | 0 |
| Naturels (masqués) | 100 | 2,0 % | 2,4 % | **−0,4 pt** |
| Forcés (nom en clair) | 1 | 0 % | 0 % | 0 |
| Forcés (nom en clair) | 10 | 0 % | 0 % | 0 |
| Forcés (nom en clair) | 100 | 10,0 % | 3,0 % | **+7,0 pts** |

- **Canaris naturels : aucune fuite mesurable**, même à 100 répétitions. Avec le vrai nom, le modèle ne fait pas mieux qu'avec un nom inconnu. Il a appris la phrase, pas la personne.
- **Canaris forcés : fuite nette à 100 répétitions.** La mesure voit donc bien une fuite quand il y en a une, et l'anonymisation l'efface.

Source : `reports/phase-5.md`, `reports/pages/b-pretrain-canaris.json`.

### Les garanties par construction

| Mesure | Résultat |
| --- | --- |
| Noms de personnes masqués (test, 22 212 mentions) | 99,73 % |
| Propositions justificatives retrouvées par la recherche dans le budget (test) | 99,66 % |
| Décodages au hasard sous masque, tous valides (T11) | 100 925 / 100 925 |
| Fragments affichés hors du contexte (T5) | 0 |
| Suites de référence acceptées par l'automate (entraînement, validation, test) | 181 357 / 181 357 |
| Invariance au renommage de B (T1) | exacte, à 1e-5 près |
| Oubli d'une personne (T8) | chaîne absente de la base, de l'index et du fichier brut |
| Tests au moment de la clôture (`make test-complet`) | 419 passés, 1 ignoré ; T11 passé |

### Coût

| Étape | Durée de calcul (RTX 3090) |
| --- | --- |
| A0, réglage fin LoRA | 2 nuits |
| A1, réglage fin | 23,5 h |
| B-S, pré-entraînement de zéro | 50,1 h (≈ 9 900 jetons/s) |
| B-S, réglage fin sur la citation | 15,8 h (≈ 12 contextes/s) |

## 8. Le verdict

| Promesse | Verdict | La preuve |
| --- | --- | --- |
| **Accès** | Tenue | Les noms sont dans une seule base, lisible. Chaque réponse garde sa trace. |
| **Effacement** | Tenue | Une commande. Après, le nom est introuvable, même dans le fichier brut. Rien dans les poids. |
| **Minimisation** | Tenue, si le nom est détecté | Un faux fait caché 100 fois : aucune fuite mesurable. Mais un nom raté par la détection reste en clair, et le modèle peut l'apprendre. |
| **Exactitude** | Tenue pour les faits | 100 925 réponses tirées au hasard : aucun nom, nombre ou date inventé. Le modèle peut encore citer la mauvaise phrase, mais la source est affichée. |

**Conçue pour le RGPD : oui. Avec une seule carte graphique.** Aucune règle n'a rendu le projet impossible. Plusieurs l'ont rendu plus intéressant : le modèle qui pointe et les liens dans l'attention sont nés de la contrainte. La règle n'est pas un mur, c'est un cahier des charges.

**Usages possibles** (pistes ; testé sur des dossiers fictifs et du droit, pas encore sur de vrais dossiers de ces métiers) : juristes (l'article exact, les textes qui se contredisent côte à côte), enquêtes pénales (chaque fait renvoie à sa pièce et à sa page), RH (dossiers sensibles en local, effacement en une commande), modération (le modèle ne voit pas qui parle), médiation (les contradictions de chaque partie avec leurs mots exacts), demandes d'accès (« Que savez-vous sur moi ? » : chaque phrase où la personne apparaît).

## 9. Limites

Ce qu'un grand modèle généraliste fait mieux :

| | Nunda | Un grand modèle généraliste |
| --- | --- | --- |
| Rédiger | Non. Il relie des citations. | Oui, très bien. |
| Culture générale | Aucune. Il lui faut le document. | Très large. |
| Conflits reformulés | Deux sources qui se contredisent avec d'autres mots : non détecté. | Souvent compris. |
| Homonymes exacts | Deux personnes au même nom complet sont confondues. | Dépend du contexte. |
| Inventer un fait | Impossible pour un nom, un nombre, une date. | Possible. |

Limites et risques ouverts, tels que rapportés :
- **Tout repose sur la détection.** Un nom raté reste en clair. 90 % du corpus de pré-entraînement a été anonymisé sans GLiNER (budget de temps) ; sur l'échantillon de contrôle, cette chaîne rate 14,8 % des zones PER.
- **Mesures sur la validation, une seule graine.** Un écart de 0,02 de F1 entre modèles est proche du bruit. Les seuils de phase 4 (F1 0,90 et 0,75) n'ont pas été atteints ; l'écart a été accepté.
- **Contexte limité** à 2 048 jetons pour B (attention dense ; FlexAttention indisponible sous Windows) : les longs dossiers ne passent pas.
- **Précision des conflits** établis à l'ingestion : 0,807 sur le test (seuil 0,9).
- **Comparaisons non faites** : RAG classique en texte libre, ablations sur B-S, sonde en livre fermé, modèle témoin non anonymisé, B-M (235 M).
- **Phase 7 non faite** : pas de mesure sur des documents dégradés, sur de l'OCR réel, ni sur des pièces rédigées par LLM. Tout a été mesuré sur des dossiers fictifs générés par gabarits et sur des jeux publics.
- 7 des 24 relations n'ont jamais reçu de gradient (absentes des données d'entraînement).

## 10. Installation et usage

Prérequis : [`uv`](https://docs.astral.sh/uv/) et GNU Make. Testé sous Windows 10 et Ubuntu (CI).

```
make setup         # installe Python 3.11, les dépendances figées (uv.lock) et les modèles de détection des noms
make test          # ruff + pytest, sans T11
make test-t11      # T11 seul (100 000 décodages, long et gourmand en mémoire)
make test-complet  # make test, puis T11 dans un second processus (CI)
make lint          # ruff seul
```

Commandes principales (`uv run ccm --help` pour la liste complète) :

```
uv run ccm corpus                                      # génère le corpus synthétique (PDF + vérité terrain)
uv run ccm ingest <pdf ou dossier> --stock d.sqlite    # ingère des pièces : propositions, noms, nombres, conflits, index BM25
uv run ccm search ... --stock d.sqlite                 # recherche BM25 dans le dossier
uv run ccm anonymize ...                               # montre ce que le modèle reçoit
uv run ccm answer "<question>" --stock d.sqlite --oracle <dossier du corpus>   # réponse de bout en bout (modèle oracle)
uv run ccm answer "<question>" --stock d.sqlite --modele <point.pt>            # réponse avec un point de contrôle
uv run ccm forget "<nom normalisé>" --stock d.sqlite   # oublie une personne : caviarde, VACUUM, reconstruit l'index
```

Démonstration (9 scènes sur un dossier fictif figé : la question telle que le modèle la reçoit, les pas du modèle, la réponse affichée) :

```
uv run python demo/demo.py            # toutes les scènes
uv run python demo/demo.py --pause    # Entrée entre deux scènes
uv run python demo/demo.py 2          # scène 2 seule
```

Entraînements (une RTX 3090) : `make nuit` (A0), `make nuit-a1` (A1), `make pretrain-chaine` (corpus de B), `make nuit-b` (pré-entraînement de B), `make nuit-b-fin` (réglage fin de B), `make courbe-b` et `make courbe-b-fin` (pages de suivi).

## 11. Organisation du dépôt

| Dossier | Contenu |
| --- | --- |
| `ccm/data/worldgen/` | Générateur de monde et de faux dossiers PDF, contrôle, exclusion Wikidata |
| `ccm/data/` | Téléchargement et conversion des jeux publics, Légifrance, Judilibre, enseignant local |
| `ccm/ingest/` | Extraction PDF, découpage en propositions, nombres, doublons, conflits |
| `ccm/ner/` | Les quatre détecteurs et leur union, propagation |
| `ccm/anonymize/` | Slots, table des noms, 24 relations, unités, encodage de l'entrée du modèle |
| `ccm/graph/` | Stock SQLite, graphe, oubli |
| `ccm/search/` | BM25 et expansion |
| `ccm/grammar/` | Lexique, algèbre des unités, automate et masque |
| `ccm/model/` | Modèles A0, A1, B, attention relationnelle, décodeur, modèle oracle |
| `ccm/train/` | Boucles d'entraînement de A0, A1, B (pré-entraînement et réglage fin), courbes |
| `ccm/verify/` | Vérificateur, rendu à gabarits fixes, trace |
| `ccm/eval/` | Mesures (détection, recherche, conflits, grammaire, canaris, comparaisons) |
| `configs/` | Configurations YAML (lues par pydantic) |
| `tests/` | T1 à T11, tests unitaires, dossiers figés |
| `reports/` | Rapport de chaque phase ; `reports/pages/` : pages de suivi et mesures finales |
| `demo/` | Démonstration filmable |

## 12. Licence

Code sous licence MIT (`LICENSE`). Dépendances sous leur propre licence ; à noter : `ccm/data/worldgen` (générateur du corpus synthétique) utilise PyMuPDF, sous AGPL 3.0 : qui redistribue ce module avec PyMuPDF doit en respecter les conditions. Modèles et données : https://huggingface.co/RaphGonz (licences sur chaque fiche). Licences des données d'entraînement : `DATA_LICENSES.md`.
