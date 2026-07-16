# 🔬 anomaly_tabular — Recherche compositionnelle en détection d'anomalies tabulaire

> **Thèse** : aucun détecteur d'anomalies ne domine partout. On compose les meilleurs (SOTA inclus) et on apprend **quand utiliser lequel**, en caractérisant les domaines de données. La performance vient de la sélection, pas d'un énième détecteur.

Ce dépôt présente la méthodologie et les résultats consolidés du volet **tabulaire**. Projet frère : [anomaly_tsad](https://github.com/cyril-bgs-dev-tech/anomaly_tsad) (séries temporelles). Vue d'ensemble : [portfolio](https://cyril-bgs-dev-tech.github.io/Portfolio/projets_research_Sota_AD_Tab/).

---

## 1. L'ancre : reproduire ADBench exactement

Avant toute prétention, le harnais d'évaluation est validé par reproduction des détecteurs de référence — protocoles et hyperparamètres des dépôts officiels, pas réinventés :

| Détecteur | Score reproduit (ADBench, 47 datasets) |
|-----------|-----------------|
| IsolationForest | 0.762 |
| COPOD | 0.744 |
| ECOD | 0.742 |
| PCA | 0.740 |
| KNN | 0.699 |

**Infrastructure** : runner parallèle CPU (~28 workers process, 1 thread BLAS/worker), routage GPU (RTX 5090) pour les modèles deep/foundation, **cache JSON reprenable par tâche** — un crash ou un redémarrage machine ne perd aucun calcul. Chaque écart au publié passe une checklist : métrique, splits/seeds, HP, préprocessing, version des données, variance, librairies.

## 2. Le corpus étendu : 502 datasets, 20 domaines

ADBench seul ne permet pas d'étudier la spécialisation. Le corpus est étendu par harvest multi-sources (médical, vision, pharma, finance, réseau, génomique, industrie, audio, agriculture…), avec méta-features label-free par dataset et suivi de provenance (natif vs proxy).

## 3. Le pool : 18 « rails » + foundation models

Détecteurs spécialisés par mécanisme — distance, densité, reconstruction, spectral, diffusion, covariance robuste (famille MRCD maison), modèles causaux — plus **TabICL** et **TabPFN** (foundation models tabulaires), tous au même protocole.

**Discipline d'admission** : un rail n'entre que s'il devient argmax quelque part (oracle-lift). Le registre des négatifs (idées testées et réfutées) est tenu — TSPulse, surrogate-injection, cellMCD-4ᵉ-rail, OutFormer… documentés pour ne jamais re-brûler un puits sans fond.

## 4. Résultats — l'échelle du système

AUROC moyen, validation LODO, hypothèses **préenregistrées** avant les runs :

| Système | AUROC | Lecture |
|---|---:|---|
| IsolationForest (baseline) | 63.8 | largement dépassée |
| KNN (meilleur détecteur unique) | 69.8 | le « SOTA single » |
| Ensemble 18 rails (fusion de rang) | 71.3 | déjà mieux que tout single |
| **Tuned-domaine (préenregistré)** | **72.5** | +2.7 vs KNN (p = 5.1×10⁻⁷) |
| Oracle du pool | 78.3 | plafond de sélection parfaite |

Champion maison (MRCD) en préenregistrement : +1.5 pt médian vs IForest (p = 1.3×10⁻⁵, 92 datasets natifs), +3.1 pts hors échantillon (74 datasets jamais vus) — effet réel mais **modeste et non dominant** (nul vs KNN), rapporté tel quel.

## 5. Les découvertes qui structurent la suite

- **Le champion change selon le domaine** : diffusion #1 en activité, modèle causal non-linéaire #1 en agriculture, entropie spectrale #1 en audio. Gains du routage : +5.1 environnement, +3.3 agriculture, +3.0 réseau — et 0.0 sur médical/finance (dit honnêtement).
- **Régimes** : 168/502 datasets « mal posés » (IF-AUC < 0.55). Les **foundation models y dominent** tous les rails classiques, alors qu'ils sont médiocres en global. Le signal de routage existe ; le proxy label-free pour le capter reste à construire (meilleur candidat actuel : corr 0.165 — insuffisant).
- **Provenance** : ~1/3 d'anomalies natives seulement ; les proxys « rare class » favorisent mécaniquement KNN. La qualité du corpus fait partie du problème scientifique.

## 6. Ce que ça vaut au-dessus d'un système SOTA

Même en partant du meilleur single (KNN 69.8), la composition rapporte **+2.7 pts** aujourd'hui, avec un plafond oracle à **+8.5 pts** : ~70 % du gain accessible est encore dans le **gap de sélection** — pas dans un 19ᵉ détecteur (démontré par screening systématique).

## 7. Prochaines actions

1. Méta-routeur **par dataset** (kNN-sélecteur → LightGBM en ranking des rails), features label-free, LODO **niché** — battre 72.5
2. Proxy label-free du régime mal-posé (critère : corr > 0.5) → routage ciblé des foundation models
3. Fusion pondérée **par point** (la pondération douce bat déjà la fusion plate de +0.9)
4. Corpus : ~200 datasets natifs + lot de réplication séquestré
5. Baseline **MetaOD** re-run au même protocole + courbe de scaling du routeur (100 → 250 → 502) — conditions de publiabilité

---

**Statut** : recherche active (2026). Le harnais complet et le corpus sont en cours d'extraction pour publication reproductible ; les tables ci-dessus proviennent des runs consolidés (préenregistrements et registre des négatifs tenus tout du long).

📫 cyril.bgs.dev.tech@gmail.com · [Portfolio](https://cyril-bgs-dev-tech.github.io/Portfolio/)
