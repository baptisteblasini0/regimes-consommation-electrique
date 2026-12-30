# Les changements de régime de la consommation électrique française

**Peut-on retrouver, sans donner les dates à l'ordinateur, les moments où la consommation d'électricité de la France a changé de comportement ?**

La consommation varie surtout avec le froid, le jour de la semaine et la saison. Ces variations cachent les vrais changements. Ce projet procède donc en deux étapes :

1. **un modèle** apprend le comportement normal sur 2016-2019, puis prévoit la consommation jusqu'en octobre 2026 ;
2. **un algorithme de détection de ruptures** cherche les dates où l'écart entre le réel et la prévision change durablement.

## Résultats

- **Mars 2020 ressort nettement.** L'algorithme place une rupture dans la semaine du 13 mars 2020, celle du premier confinement (17 mars). La consommation tombe alors 7,5 GW sous la prévision, en moyenne, pendant deux mois.
- **Depuis fin 2022, la consommation est plus basse d'environ 2 à 3 GW** qu'en 2016-2019, à météo et calendrier égaux. La fourchette dépend d'une hypothèse, discutée plus bas.
- **La date de la rupture de 2022 est fragile** : fin juillet ou mi-octobre selon le réglage.

![Consommation réelle et consommation prévue par le modèle](figures/reelle_vs_prevue.png)

*Le modèle connaît la température et le calendrier, mais n'a appris que sur 2016-2019. En haut, les moyennes par semaine. En bas, un zoom par jour sur le début de 2020 : la prévision suit bien le réel jusqu'à mi-mars, puis les deux courbes se séparent.*

## Données

Deux jeux publics de la plateforme [ODRÉ](https://odre.opendatasoft.com), sous Licence Ouverte v2.0 :

| Jeu | Source | Contenu |
|---|---|---|
| [`eco2mix-national-cons-def`](https://odre.opendatasoft.com/explore/dataset/eco2mix-national-cons-def/) | RTE | consommation française, toutes les 30 minutes |
| [`temperature-quotidienne-regionale`](https://odre.opendatasoft.com/explore/dataset/temperature-quotidienne-regionale/) | Weathernews France | température par jour et par région |

Je calcule une consommation moyenne par jour (GW) et la moyenne simple des températures des 13 régions (°C). Il manque 37 jours de température, presque tous des derniers jours de mois. Il reste 3 920 jours complets, de janvier 2016 à octobre 2026.

## Étape 1 : un modèle de la consommation normale

Une régression linéaire par moindres carrés, ajustée sur les 1 461 jours de 2016 à 2019 :

```math
C_t = a + g \, x_t + h \, z_t + (\text{samedi, dimanche, férié}) + (\text{saison}) + r_t
```

- $C_t$ est la consommation moyenne du jour $t$ (GW) et $T_t$ la température (°C) ;
- $x_t = \max(0, 15 - T_t)$ mesure le besoin de chauffage, et $z_t = \max(0, T_t - 18)$ le besoin de climatisation ;
- la saison est un sinus et un cosinus de période un an ;
- $r_t$ est le résidu : ce que le modèle n'explique pas.

Chaque variable a été ajoutée après avoir regardé où le modèle précédent se trompait :

| Modèle | Erreur-type (GW) | R² |
|---|---|---|
| Froid seul | 4,33 | 0,844 |
| + week-end | 3,20 | 0,915 |
| + jours fériés | 2,95 | 0,928 |
| + saison | 2,47 | 0,949 |
| + climatisation | 2,30 | 0,956 |

Un degré perdu sous 15 °C ajoute environ 1,7 GW, et un degré gagné au-dessus de 18 °C environ 0,65 GW.

**Vérification :** en prévoyant chaque année de 2016 à 2019 avec un modèle ajusté sur les trois autres, l'erreur quadratique moyenne est de 2,35 GW, très proche de 2,30.

## Étape 2 : les ruptures

Je calcule les résidus de 2016 à 2026 sans réajuster le modèle, puis leur moyenne par semaine. L'algorithme PELT (Killick et al., 2012 ; bibliothèque [`ruptures`](https://centre-borelli.github.io/ruptures-docs/)) cherche l'escalier qui suit le mieux ces moyennes, en payant une pénalité $\beta$ pour chaque rupture.

![Ruptures détectées dans les résidus](figures/ruptures.png)

| Période ($\beta = 200$) | Écart moyen à la prévision |
|---|---|
| Janvier 2016 à mi-mars 2020 | 0,0 GW |
| Mi-mars à mi-mai 2020 | −7,5 GW |
| Mi-mai 2020 à fin juillet 2022 | −1,3 GW |
| Fin juillet 2022 à octobre 2026 | −3,3 GW |

La pénalité est choisie à la main, donc j'ai testé plusieurs valeurs :

| $\beta$ | Ruptures trouvées |
|---|---|
| 50 | 13/03/2020, 15/05/2020, 14/10/2022, 28/04/2023, 29/05/2026, 31/07/2026 |
| 100 | 13/03/2020, 15/05/2020, 14/10/2022, 28/04/2023 |
| 150, 200, 250 | 13/03/2020, 15/05/2020, 29/07/2022 |
| 300, 400 | 13/03/2020 |

### Pourquoi ne pas regarder directement la consommation ?

La consommation brute a baissé de 4,1 GW entre 2016-2019 et la période qui commence en novembre 2022. Mais il a aussi fait plus doux (14,0 °C en moyenne contre 13,1 °C). Le modèle sépare les deux : environ 0,8 GW viennent de la météo et du calendrier, et 3,3 GW restent inexpliqués.

### Et si la consommation baissait déjà avant 2020 ?

Le modèle suppose un niveau stable sur 2016-2019. Si on lui ajoute une tendance, il trouve −0,2 GW par an, avec une incertitude de −0,5 à +0,1 : quatre ans ne suffisent pas pour trancher. Si cette tendance s'était prolongée :

- l'écart depuis novembre 2022 passerait de −3,3 à −1,9 GW ;
- la rupture de 2022 disparaîtrait dès $\beta = 200$ ;
- celle de mars 2020 resterait présente jusqu'à $\beta = 300$.

C'est pourquoi j'annonce « environ 2 à 3 GW », et non un chiffre unique.

## Limites

- **Une rupture n'est pas une cause.** En 2022, les prix, la sobriété et l'activité industrielle se mélangent, et le modèle ne les sépare pas.
- **Le nombre de ruptures dépend de** $\beta$, choisi à la main.
- **Le froid et la saison se ressemblent** : les 1,7 GW par degré ne mesurent pas toute la sensibilité au froid.
- **La température est une moyenne simple des régions**, sans tenir compte de leur population.
- **Les fêtes de fin d'année sont mal prévues** : le modèle ne connaît que les jours fériés, et prévoit trop de consommation entre Noël et le Nouvel An.
- **L'effet d'un degré est supposé le même** tous les jours de la semaine.

## Refaire les calculs

Il faut Python 3 et quelques bibliothèques (testé avec Python 3.13) :

```bash
pip install numpy pandas matplotlib holidays ruptures jupyter
```

Les données ne sont pas dans le dépôt. Pour les télécharger, depuis le dossier du projet :

```bash
mkdir -p donnees
BASE=https://odre.opendatasoft.com/api/explore/v2.1/catalog/datasets
curl -G "$BASE/eco2mix-national-cons-def/exports/csv" \
  --data-urlencode "select=date,heure,date_heure,consommation" \
  --data-urlencode "where=date_heure>='2015-12-31' and date_heure<'2026-10-31T23:00:00Z'" \
  -o donnees/conso.csv
curl "$BASE/temperature-quotidienne-regionale/exports/csv" -o donnees/temperature.csv
```

Il suffit ensuite d'exécuter [`etape1.ipynb`](etape1.ipynb) de haut en bas. Il contient les deux étapes et recrée les figures.

## Suite prévue

Comparer ces résultats avec un modèle de fondation pour séries temporelles (Chronos-Bolt) : les groupes de semaines qu'il forme sont-ils plus parlants que ceux obtenus avec des statistiques simples ?
