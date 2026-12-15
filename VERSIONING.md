# Guide de versioning — pipeline DVF Nièvre

## Ce qui est versionné, et où
- Code : `pipeline_maj.py`, dans Git. Le commit utilisé est enregistré dans le tag MLflow `version_code`.
- Données : `dvf_nievre_2025.csv` et `dvf_nievre_2026_s1.csv`, dans Git. Leurs empreintes SHA-256 sont dans les tags MLflow `empreinte_reference` et `empreinte_nouveau`.
- Paramètres : dans chaque run MLflow (`seuil_psi`, `marge_min`, `type_modele`, `max_depth`, `n_estimators`, `graine`).
- Modèles : registry MLflow, modèle `dvf_prix_nievre`, un numéro par version et les alias `champion` / `challenger`.
- Environnement : `requirements-ci.txt`, dans Git, et Python 3.12.

## Retrouver ce qui a produit le champion actuel
1. Dans MLflow, ouvrir le modèle `dvf_prix_nievre` et repérer la version qui porte l'alias `champion`.
2. Lire son tag `run_pipeline` : c'est l'identifiant du run MLflow qui l'a produite.
3. Ouvrir ce run (expérience `dvf_pipeline_m3`) et relever `version_code`, les deux empreintes, les paramètres et la MAE.
4. Retrouver le code avec `git show <version_code>`.

Au 15/12/2026, le champion est la version 8 (MAE 40 640 €). Son `version_code` vaut `notebook` : aucun commit ne lui correspond.
La version 11, produite par le commit `dd62868` (tag `v1.0`) avec les mêmes données et les mêmes paramètres, obtient la même MAE : c'est ce commit qu'il faut rejouer.

## Rejouer le pipeline à l'identique
Sous Linux, macOS ou WSL (l'exécution locale de Kubeflow ne fonctionne pas directement sous Windows).

1. Récupérer le dépôt :
   ```bash
   git clone https://github.com/CecileLouisy/m3-pipeline-dvf.git
   cd m3-pipeline-dvf
   ```
2. Créer l'environnement :
   ```bash
   python3 -m venv ~/venv-dvf
   source ~/venv-dvf/bin/activate
   pip install -r requirements-ci.txt
   ```
3. Se placer sur la version voulue et lancer le pipeline :
   ```bash
   git checkout v1.0
   python pipeline_maj.py
   ```
4. Vérifier dans `resultat_pipeline.json` :
   - `empreinte_reference` = `7f1f46c5dc90f339`
   - `empreinte_nouveau` = `1d6f294e3ec1441b`
   - `drift_psi_max` ≈ 0,019 et `mae` ≈ 40 640

Sur une machine neuve, le registry est vide : le modèle est comparé à la référence naïve et devient la version 1. La décision est donc différente, mais la MAE doit être la même.

## Règles de l'équipe
- Nommage des versions (tags Git) : `vMAJEUR.MINEUR`, avec un message (`git tag -a`). On augmente le mineur pour une amélioration, le majeur si les données attendues ou la règle de promotion changent.
- Qui peut promouvoir un modèle, et comment : seulement le pipeline, lancé depuis un code commité, si le PSI maximal est inférieur à 0,25 et le gain d'au moins 2 % sur le même jeu de test. En cas de drift, un membre de l'équipe examine les données avant toute relance. Jamais de promotion depuis un notebook.
- Ce qui ne va jamais dans Git : les secrets (`.env`, `*.key`), la base `mlflow.db`, les dossiers `mlruns/`, `c:/` et `sorties_kfp/`, les environnements Python (`.venv/`).
