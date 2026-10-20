# Détecter l'anomalie sans nouveau modèle — reproduire, spécialiser, mesurer

> Aucun détecteur ne domine partout. On reproduit le benchmark de référence à l'exact, on étend
> le corpus avec un **filtre de qualité explicite**, puis on mesure ce que rapporte le fait de
> **choisir** le bon détecteur plutôt que d'en inventer un nouveau.

| | | |
|---|---|---|
| **502** jeux · 19 domaines métier | **440** sources indépendantes | **72.8** AUROC×100 |
| corpus étendu et curé | regroupement anti-fuite | *headline pré-enregistré* |

### ▶ [Ouvrir la présentation interactive](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/)

[![Présentation interactive, accueil : 502 jeux, 440 sources, 72,8 d'AUROC préenregistré](assets/apercu-accueil.png)](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/)

| [Notre extension : 19 domaines, routeur contre oracle](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#ext) | [Tous les constats, négatifs compris](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#tests) |
|---|---|
| [![Notre extension : 19 domaines, routeur contre oracle](assets/apercu-extension.png)](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#ext) | [![Tous les constats](assets/apercu-constats.png)](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#tests) |

Chaque vue s'ouvre directement : [benchmark de référence](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#bench) · [extension](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#ext) · [constats](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#tests) · [enseignements](https://cyril-bgs-dev-tech.github.io/anomaly_tabular/#lessons).

🔗 Projet frère, volet séries temporelles : [anomaly_tsad](https://github.com/cyril-bgs-dev-tech/anomaly_tsad)

---

## ① Le benchmark de référence — identifié, puis reproduit à l'exact

**ADBench** (Han, Hu, Huang, Jiang & Zhao — NeurIPS 2022) sert d'ancre. Avant toute prétention, le harnais d'évaluation est validé par reproduction des détecteurs publiés.

**La checklist qui rend la reproduction opposable** : métrique · découpages et graines · hyperparamètres · prétraitement · version des données · variance · versions de bibliothèques. Un écart sur l'un de ces sept points suffit à rendre deux chiffres incomparables.

## ② Le corpus étendu — et le filtre qui décide de ce qu'on y admet

ADBench seul ne permet pas d'étudier la spécialisation : trop peu de jeux, domaines trop peu couverts. Le corpus est porté à **502 jeux · 19 domaines · 440 sources**, avec des méta-features indépendantes du label.

**Et le critère qui compte n'est pas le nombre de jeux, c'est la provenance de l'étiquette** :

| régime | volume | ce que l'étiquette désigne |
|---|---|---|
| **Anomalies natives** | **108 jeux · 77 sources · 9 domaines** | une anomalie **réellement observée** |
| Classe rare rebaptisée | le reste | une classe minoritaire de classification, renommée « anomalie » |

La seconde convention est celle de l'écosystème, **ADBench inclus**. Elle produit un régime **nettement plus facile** — `74.23` contre `67.53` en natif — et ne garantit aucune validité métier. **Dix domaines sur dix-neuf ne contiennent aucune anomalie native.**

Les publier séparément est la seule façon de savoir de quoi on parle.

## ③ Ce que rapporte le fait de choisir

Protocole **LODO groupé par source**, pré-enregistré, avec **29 jeux et sources scellés** — jamais vus pendant le réglage.

| comparaison | écart |
|---|---|
| routeur vs **ensemble fixe** de détecteurs | **+1.48** |
| routeur vs **spécialisation par domaine** | **+0.48** |
| sur le sous-corpus **natif** seul | **+1.67** |
| IForest, référence de l'écosystème | **+0.027** *(p = 0.001, pré-enregistré)* |

Le gain est réel, et il est **modeste** — c'est ce que dit le chiffre, et c'est ce qui est écrit.

## ④ La vérification honnête, et son résultat non significatif

Contre **OUTFORMER**, modèle fondation récent, comparaison tentée sur le sous-ensemble ADBench commun — seuls **25 de leurs 45 jeux** figurent dans le corpus curé, AUPRC recalculée depuis les scores bruts :

> routeur **66.47** vs OUTFORMER **65.75** — Δ +0.73 pt, **p = 0.65, non significatif**.

**Ce n'est pas un argument de vente, c'est une vérification.** Elle est publiée telle quelle.

## ⑤ Ce que le tabulaire nous apprend

- **Le conditionnement bat l'architecture** : choisir le bon détecteur rapporte plus que d'en construire un nouveau — mais le gain se compte en points, pas en dizaines de points.
- **La convention d'étiquetage décide du résultat.** Un corpus qui mélange anomalies natives et classes rares rebaptisées mesure surtout la proportion des secondes.
- **Le pré-enregistrement change ce qu'on peut affirmer.** Sans jeux scellés, tout écart de moins de deux points est indistinguable d'un choix a posteriori.
- **Un résultat non significatif est un résultat.** La comparaison à OUTFORMER ne conclut pas, et le dire vaut mieux que de choisir une autre métrique.

## Reproduire

Le chiffre du titre, **72,8**, vient de
[`results/router_lodosrc_actions_strict.csv`](results/router_lodosrc_actions_strict.csv) —
502 jeux, LODO groupé par source, colonnes `router_src`, `ens18`, `tuned_dom`, `oracle`. C'est
lui qui fait foi ; les moyennes de ses colonnes redonnent 72,79 · 71,31 · 72,31 · 78,71.

| fichier | ce qu'il porte |
|---|---|
| [`router_lodosrc_actions_strict.csv`](results/router_lodosrc_actions_strict.csv) | **le protocole du titre** — source-strict, 502 jeux |
| [`router_v5.csv`](results/router_v5.csv) | la variante LODO standard, pour comparaison |
| [`router_vs_outformer_v2.csv`](results/router_vs_outformer_v2.csv) | le duel contre OUTFORMER, 25 jeux communs |
| [`metaod_verdict.csv`](results/metaod_verdict.csv) | la comparaison à MetaOD |

⚠️ **Les deux fichiers de routeur ne décrivent pas le même protocole**, et leurs moyennes
diffèrent de deux dixièmes de point. `router_src` est le régime **strict** — regroupement par
source, plus dur, et c'est celui que ce dépôt publie comme résultat.
