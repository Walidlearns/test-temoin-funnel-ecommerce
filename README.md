# Test contre témoin et funnel e-commerce

**Power BI · DAX · Test statistique**

**La campagne augmente le taux de conversion de 43 %, et l'écart est significatif (p < 0,001).** Ce tableau de bord Power BI répond à deux questions, à partir de deux jeux de données indépendants : une campagne publicitaire a-t-elle vraiment fait vendre, et où un site e-commerce perd-il ses visiteurs ?

![Démonstration du tableau de bord : un clic sur une tranche de publicités recalcule le test statistique](images/demo_interactive.gif)

*Un clic sur une tranche recalcule tout le test. Entre 14 et 27 publicités vues, l'écart n'est pas significatif (p = 0,67) ; entre 28 et 100, il l'est (p < 0,001).*

 [Télécharger le rapport Power BI (.pbix)](powerbi/test_temoin_funnel.pbix) ·  [Voir le rapport en PDF](powerbi/test_temoin_funnel.pdf)

## 1. La campagne a-t-elle fait vendre ?

![Page Test contre témoin](images/test_temoin.png)

588 101 utilisateurs, répartis entre un groupe **test** (la publicité) et un groupe **témoin** (une annonce d'intérêt général au même emplacement).

| Indicateur | Résultat |
| --- | ---: |
| Taux de conversion, test | 2,55 % |
| Taux de conversion, témoin | 1,79 % |
| Écart | +0,77 point |
| Lift | +43,1 % |
| Intervalle de confiance à 95 % | +0,60 à +0,94 point |
| Score z | 7,37 |
| Achats en plus estimés | 4 343 |

**Décision : généraliser en ajustant.** L'effet est réel, mais la rentabilité reste à vérifier : le coût de la campagne et la marge par achat ne sont pas connus.

L'écart n'apparaît qu'au-delà de 27 publicités vues, mais ce nombre n'a pas été tiré au sort : les plus exposés sont aussi les plus actifs. On compare donc test et témoin *dans* une même tranche, pas les tranches entre elles.

## 2. Où le site perd-il ses visiteurs ?

![Page Funnel](images/funnel.png)

- **Fiche produit** : seuls 20,5 % des utilisateurs qui voient un produit l'ajoutent au panier.
- **Commande** : seuls 45,5 % de ceux qui commencent leur commande vont jusqu'à l'achat.
- **Publicité au clic (cpc)** : le plus faible taux de conversion des 4 sources connues, 0,98 % contre 1,39 % pour les quatre réunies. C'est un constat fragile, car on ne connaît ni le chiffre d'affaires ni le coût par source.

## Mesures DAX

Le test statistique est calculé directement dans Power BI, sans passer par un autre outil.

```dax
Taux de conversion = [Acheteurs] / [Utilisateurs]

Taux test = CALCULATE([Taux de conversion], S2_test_temoin[groupe] = "test")

Taux témoin = CALCULATE([Taux de conversion], S2_test_temoin[groupe] = "témoin")

Lift = ([Taux test] - [Taux témoin]) / [Taux témoin]
```

Le score z mesure si l'écart est trop grand pour être dû au hasard :

```dax
Score z =
VAR n_test = CALCULATE([Utilisateurs], S2_test_temoin[groupe] = "test")
VAR n_temoin = CALCULATE([Utilisateurs], S2_test_temoin[groupe] = "témoin")
VAR taux_commun = ([Taux test] * n_test + [Taux témoin] * n_temoin) / (n_test + n_temoin)
VAR flottement = SQRT(taux_commun * (1 - taux_commun) * (1 / n_test + 1 / n_temoin))
RETURN ([Taux test] - [Taux témoin]) / flottement

p-value = 2 * (1 - NORM.S.DIST(ABS([Score z]), TRUE()))
```

## Limites

- **Groupes déséquilibrés** : le témoin ne représente que 4 % des utilisateurs, ce qui limite la précision, surtout dans les petites tranches.
- **Significatif ne veut pas dire rentable** : sans coût ni marge, le test ne dit pas si la campagne rapporte de l'argent.
- **Sources non additionnables** : dans le funnel, un même utilisateur peut apparaître dans plusieurs sources. Elles se comparent donc en taux, pas en volume.
- **Sources masquées** : `<Other>` et `(data deleted)` ne sont pas interprétables et pourraient changer le classement.

## Contexte et sources

Projet réalisé dans le cadre du MSc 2 Manager en Data Marketing.

- **Test contre témoin** : [Marketing A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing), Kaggle, licence CC0 (domaine public).
- **Funnel** : comptages tirés de l'[échantillon public GA4](https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset) du Google Merchandise Store, données anonymisées de novembre 2020 à janvier 2021.
