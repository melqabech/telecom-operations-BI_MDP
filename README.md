# Telecom Operations Performance & Dynamic Decision Support

Pilotage des interventions télécoms terrain : pipeline Python, base PostgreSQL, rapport Power BI (Power Query, DAX, 5 pages), **automatisation des reportings** (rapports hebdomadaires et mensuels contrôlés, Excel / HTML / PDF, alertes, diffusion par e-mail) et aide à la décision dynamique par MDP / Approximate Dynamic Programming.

> Données d'interventions **synthétiques** (simulation, 12 mois, 5 régions marocaines) : elles ne décrivent aucune entreprise réelle. Les mesures de qualité réseau proviennent de NordicDat (Zenodo 10964584, CC-BY-4.0), bloc indépendant.

Le projet complet (code, données préparées, notebooks, rapports PDF, `Telecom_Operations.pbix`, module d'automatisation des reportings) est dans **`telecom_operations_bi.zip`**. Voir son `README.md` pour l'installation et les résultats.

## Aperçu du rapport Power BI

| | |
|---|---|
| ![Vue d'ensemble](captures/01_vue_ensemble.png)<br>**1. Vue d'ensemble** : KPI, SLA par région, flux mensuels, backlog quotidien | ![Performance opérationnelle](captures/02_performance_operationnelle.png)<br>**2. Performance opérationnelle** : SLA région × priorité, tranches de retard, décomposition du délai |
| ![Sites et équipes](captures/03_sites_equipes.png)<br>**3. Sites et équipes** : carte des sites, matrice des équipes, productivité des techniciens | ![Qualité réseau](captures/04_qualite_reseau.png)<br>**4. Qualité réseau** : NordicDat, 5G NSA vs LTE (bloc indépendant) |
| ![Décision dynamique](captures/05_decision_dynamique.png)<br>**5. Décision dynamique** : comparaison des politiques FCFS / EDD / Priorité / Myopic / MDP + ADP (simulation) | |

