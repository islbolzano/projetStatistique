# projetStatistique

Projet académique de S5 (partie 2), Monsieur Benkassmi Mohamed.

Enquête nationale sur la consommation et les dépenses des ménages (ENCDM) 2014, Haut-Commissariat au Plan (HCP).

## Structure

```
notebooks/
  analyse_encdm.ipynb               # exploration et analyse des données ENCDM
data/
  data_indiv.sav                      # données individuelles (SPSS)
  data_menage.sav                     # données ménages (SPSS)
  nomenclature_bien_service_2014.xlsx # nomenclature des biens et services
  note_technique.xlsx                 # note technique
  base_analyse(in).csv
docs/
  dossier_equipe.pdf
  note_de_synthese.pdf
  rapport_HCP_ENCDM_2014.pdf          # rapport HCP ENCDM 2014
  rapport_equipe.pdf
  rapport.txt                         # compte rendu de l'analyse
  resume_programme_ENCDM.docx
figures/
  budget_selon_milieu.jpeg
  courbe_lorenz.png
  loi_engel.jpeg
  pression_budgetaire.jpeg
  regression.jpeg
results/
  resultats_encdm_comparaison_hcp.csv # comparaison des indicateurs avec le HCP
```

Les fichiers `.sav` s’ouvrent avec SPSS, PSPP ou Python (`pyreadstat`).
Le notebook lit les fichiers `.sav` depuis `data/` et écrit ses résultats dans `results/`.
