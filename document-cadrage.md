
# Finaliser le cadrage du projet (sujet, disponibilité des données, approche, etc.)

## Sujet

Étude du sommeil d'un individu sur le long terme, en prenant compte des facteurs externes pouvant influencer ses habitudes

## Sources de données

Export des données de sommeil de l'application utilisé par le membre du groupe (Sleep As Android), [documentation ici](https://docs.sleep.urbandroid.org/devs/csv.html), déjà récupérées.

Calendriers à trouver:
- scolaire: export ADE (vacances, jours universtiaires et examens)
- Dates liés à la pandémie Covid (début en France, dates des confinements subis)
- Jours fériés


## Représentations souhaitées:

- Diagramme de cercles concentriques avec un style proche de celui d'une horloge où chaque cercle représente le temps moyens de sommeil agrégé sur une période paramétrable (semaine, mois, trimestre, année...)

- Le déficit de sommeil l'individu qui fait l'objet de l'étude
- Le calcul du déficit de sommeil d'un individu 
- La régularité du sommeil avec des filtres par semaines, week-end, ...
- L'évolution de la qualité du sommeil dans le temps avec possibilité d'ajouter des timelines représentant des périodes de l'année (vacances, congés noël, confinement, covid, ...) dont le survol à la souris aura un effet sur l'affichage de la courbe
- L'histogramme du temps moyens de sommeil pré covid et pendant la covid
- L'influence de certains événements du calendrier sur les heures de coucher et de réveil


# Identifier les travaux important liés au projet

- Nettoyer le CSV pour ne préserver que les données utiles
- Trouver les calendriers nécessaires

# Proposer les premières pistes de conception

[Scan de notre 1ère conception](https://github.com/gningdevelopper/ProjetSleepdataviz/blob/main/Scan%201er%20Concept%20DataViz.png)
<img src="https://github.com/gningdevelopper/ProjetSleepdataviz/blob/main/Scan%201er%20Concept%20DataViz.png" />

Ce sont 2 visualisation différentes, avec leurs options associés. Celle d'en-haut est une horloge 24h représentant les durées de sommeils moyennes avec les heures d'endormissement et de réveil moyennes, inspirée de [cet infographic](https://infographic.tv/data-visualization-oc-my-sleep-in-2018-working-towards-fixing-the-bad-patterns/) de l'utilisateur _noel. Les options sont des filtres, par exemple la période, se  limiter aux week-ends, etc. et qui viendront affecter la quantité de données affichés. On espère pouvoir ajouter plusieurs fois cet élément en parallèle afin de permettre à l'utilisatuer de faire des comparaisons plus facilement.

La deuxième visualisation est une courbe d'évolution représentant la période dans son ensemble, associé à une frise chronologique sur laquelle on peut voir des périodes choisies (vacances, confinements,...). Passer la souris sur une période mettra en valeur cette période sur la courbe d'évolution par une aire colorée.

# Filtres envisagés:
- 

# Choix techniques

- D3 (bien sûr)
- Visual Studio Code avec l'extension Live Serveur pour développer
- git pour la gestion de version
- Discord pour communiquer à distance

