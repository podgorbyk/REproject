# REproject — simulateurs de tranche nucléaire Mk2 (V 2.6)

Deux simulateurs **pédagogiques et fictifs** dans un seul fichier `index.html`, entièrement dans le navigateur. Aucune dépendance (hors polices Google, facultatives), aucun serveur. Au démarrage, un écran propose le choix :

| Simulateur | Tranche fictive | Pupitres |
|---|---|---|
| **REP / PWR** | 3 boucles, 1 050 MWe | Synoptique, Neutronique, Primaire, Secondaire, Turbine, Auxiliaires, Alarmes (7) |
| **RBMK-1000** | 2 × 500 MWe, 3 200 MWth, 211 grappes, 8 GMPP | Synoptique, Réacteur (grappes, ORM, carte du cœur), Circuit (GMPP, tambours, eau alimentaire), Turbines (TG, BRU-K, condenseur), Sûreté (SAOZ, cavité, diesels, blocage des protections), Alarmes (6) |

Le bouton **⇄ Simulateur** (en-tête) ou le menu permet de changer à tout moment ; l'état de chaque simulateur est sauvegardé séparément.

> Les modèles sont simplifiés et les valeurs stylisées. Ce n'est pas un outil d'ingénierie et il ne représente aucune installation réelle.

## Héberger sur GitHub Pages
1. Créez un dépôt et ajoutez `index.html` (et ce `README.md`) à la racine.
2. *Settings → Pages → Build and deployment → Deploy from a branch* → branche `main`, dossier `/ (root)`.
3. Le simulateur est en ligne sur `https://<utilisateur>.github.io/<dépôt>/`.

## Utilisation (écran 16/9 recommandé, 1920×1080 mis à l'échelle)
| Action | Commande |
|---|---|
| Changer de pupitre | molette, ← / →, touches 1–7 (REP) ou 1–6 (RBMK), onglets du bas |
| Vue globale | touche **M** ou onglet MOSAÏQUE (pupitres en direct, clic pour ouvrir) |
| Pause / observation | Espace / **O** (fige tout, aide au survol des instruments) |
| Acquitter | **A** ou bouton ACQUITTER |
| Vitesse ×1 à ×300 | boutons de l'en-tête (retombe à ×1 sur nouvelle alarme rouge) |
| SCRAM (REP) / AZ-5 (RBMK) | soulever le capot, puis cliquer |
| Menu | Échap |

## Mode catastrophe ☢
Bouton ☢ dans l'en-tête, à gauche du SCRAM / AZ-5 (deux clics : armer puis confirmer). Il coupe **toutes les sécurités automatiques** pour explorer des scénarios qui n'arriveraient jamais en réalité :
- **REP** : déclenchements réacteur et turbine, injection de sécurité automatique, soupapes PORV (mode auto) et SV du pressuriseur, ASG / EAS / diesels automatiques, isolement de l'enceinte.
- **RBMK** : AZ-5 automatiques, SAOZ automatique, soupapes de sûreté, déclenchements des TG.
Le SCRAM / AZ-5 **manuel** et toutes les commandes manuelles restent disponibles. Les pannes et la physique (dégradation du combustible, fusion…) continuent normalement. Cliquer à nouveau sur le bouton rétablit les protections.

## Particularités du RBMK
- 9 groupes de grappes (RR1–6, USP, AR, AZ), marge opérationnelle de réactivité (ORM), empoisonnement xénon/iode sur deux zones axiales, effet de vide, régulation automatique (puissance ou pression) ou manuelle.
- Bilan de réactivité en direct, tambours-séparateurs, 8 GMPP, 2 turbogroupes, BRU-K, condenseur, SAOZ, cavité du réacteur et bassin de barbotage, 3 diesels.
- Chaîne de dégradation continue : gaines, combustible, cavité, plaque supérieure, graphite. La simulation ne s'arrête pas sur incident : il faut conduire la suite.
- Protections automatiques, dont certaines bloquables en mode instructeur (comme lors d'un essai).

## Scénarios (menu → Scénarios)
- **REP** : plein régime, redémarrage, suivi de charge, pic xénon, perte d'un GMPP, déclenchement turbine, perte d'eau alimentaire, LOOP, black-out total, brèche primaire, PORV bloquée, rupture de tube de GV, rupture de ligne vapeur, perte de la source froide, chute de grappe, dilution, perte du condenseur.
- **RBMK** : plein régime, démarrage, suivi de charge, fosse xénon, **essai de sécurité (scénario inspiré des conditions de 1986, fictif)**, perte d'un GMPP, déclenchement turbine, perte d'eau alimentaire, perte d'une boucle, black-out, rupture de tube de force, rupture du collecteur d'eau, ouverture de BRU-K, oscillations xénon, insertion de réactivité.

Chaque scénario a son briefing et ses objectifs. Le menu **Pannes** permet d'injecter des défauts à la volée.

## Sauvegarde
5 emplacements par simulateur + autosauvegarde (localStorage, chaque minute et à la fermeture), export/import `.json` (le fichier indique le simulateur), copier/coller du texte. Les sauvegardes sont propres au navigateur et au site. L'export de fichier fonctionne dans `index.html` hébergé ou ouvert localement.

## Son
Sons synthétisés en direct (ventilation, pompes, turbine, vapeur, diesels, grappes, klaxon rouge / carillon ambre répétés jusqu'à l'acquittement, sirène de SCRAM / AZ-5, Geiger, annonces vocales fr-FR optionnelles). Démarre au premier clic ; réglages dans Menu → Son.


## Principe de fonctionnement (PDF)

Le fichier `principe-de-fonctionnement-REproject.pdf` décrit les modèles et liste chaque hypothèse avec son état de vérification. Le lanceur (page de choix du réacteur) contient un lien « Principe de fonctionnement ». **Déposez le PDF dans le même dossier que `index.html`** (racine du dépôt GitHub) pour que le lien fonctionne.
