<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Tous les guides](../README.fr.md)

# Zendure Classic pour Homey – Guide

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md)

<img src="bilder/icon-app.png" alt="Icône de l'app Zendure Classic : hub blanc sur fond vert" width="96">

**Version 2.0.4** · État décembre 2026 · [App dans le Homey App Store](https://homey.app/a/com.andresensoft.zendureclassic/) · [Questions sur le forum](https://community.homey.app/t/160523)

Avec l'app **Zendure Classic**, vous intégrez d'anciens appareils Zendure dans Homey Pro : surtout le **SolarFlow Hub 1200** et le **Hub 2000**, mais aussi l'**AIO 2400** et l'**Ace 1500**. Vous voyez la puissance solaire, la batterie et la sortie vers la maison, vous pouvez créer des Flows et, si vous le souhaitez, modifier certains réglages du hub depuis Homey.

> 🔁 **Vous utilisez encore l'ancienne app « Zendure Classic Legacy »** (icône grise) ? Elle continue de fonctionner, la migration est recommandée mais pas obligatoire. La marche à suivre et les différences entre les apps se trouvent au [chapitre 11](#11-migration-depuis-lancienne-app).

> ℹ️ **Remarque :** L'app n'est pas officielle et ne vient pas de Zendure. Elle a été testée avec le SolarFlow Hub 2000 et la batterie AB2000. Les Hub 1200, AIO 2400 et Ace 1500 sont pris en charge, mais n'ont pas été testés. Pour les appareils plus récents (Hyper 2000, SolarFlow 800 à 4000), il existe l'app officielle **« Zendure »** dans le Homey App Store.

## Sommaire

1. [Prérequis](#1-prérequis)
2. [Installation](#2-installation)
3. [Saisir la Cloud Key](#3-saisir-la-cloud-key)
4. [Ajouter les appareils](#4-ajouter-les-appareils)
5. [Ce qu'affichent les appareils](#5-ce-quaffichent-les-appareils)
6. [« Affichage seul » et commande](#6--affichage-seul--et-commande)
7. [Cartes Flow](#7-cartes-flow)
8. [Widgets pour le tableau de bord](#8-widgets-pour-le-tableau-de-bord)
9. [Homey Energy](#9-homey-energy)
10. [Paramètres de l'app et diagnostic](#10-paramètres-de-lapp-et-diagnostic)
11. [Migration depuis l'ancienne app](#11-migration-depuis-lancienne-app)
12. [Questions fréquentes et erreurs](#12-questions-fréquentes-et-erreurs)
13. [Nouveautés des dernières versions](#13-nouveautés-des-dernières-versions)

**Aide rapide :** [Trouver la Cloud Key](#3-saisir-la-cloud-key) · [Migrer depuis l'ancienne app](#11-migration-depuis-lancienne-app) · [Activer la commande](#6--affichage-seul--et-commande) · [Chercher un message d'erreur](#12-questions-fréquentes-et-erreurs)

Touchez les images pour les agrandir.

## 1. Prérequis

- **Homey Pro** avec la version 12.3.0 de Homey ou plus récente.
- Votre appareil Zendure est configuré dans l'**app Zendure** et en ligne.
- L'**Authorization Cloud Key** de l'app Zendure ([chapitre 3](#3-saisir-la-cloud-key)).
- L'app se connecte via le **Zendure Cloud**. Homey a donc besoin d'Internet, mais pas du même réseau que le hub.

> ⚠️ **Important :** Zendure n'autorise qu'**une seule** connexion cloud de ce type par compte à la fois. Si vous utilisez déjà la Cloud Key dans Home Assistant, ioBroker ou une autre app Homey, les connexions se coupent mutuellement. N'utilisez la clé qu'à un seul endroit.

[↑ Sommaire](#sommaire)

## 2. Installation

1. Ouvrez la page dans le Homey App Store : https://homey.app/a/com.andresensoft.zendureclassic/
2. Touchez **Installer** et choisissez votre Homey.

> 🔁 **Vous utilisez encore l'ancienne app « Zendure Classic Legacy » ?** Lisez alors le [chapitre 11](#11-migration-depuis-lancienne-app) avant d'ajouter les appareils. Dans ce cas, vous n'avez pas besoin de saisir à nouveau la Cloud Key.

Vous reconnaissez l'app à l'icône verte tout en haut de cette page. L'icône grise est celle de l'ancienne app.

L'app est disponible en allemand, anglais, néerlandais, français, italien et espagnol. Elle utilise la langue de votre Homey.

[↑ Sommaire](#sommaire)

## 3. Saisir la Cloud Key

1. Ouvrez l'**app Zendure** sur votre téléphone et connectez-vous avec le compte dans lequel vos appareils sont configurés.
2. Allez dans **Profil** et touchez **Authorization Cloud Key**.
3. Copiez la clé affichée **en entier**.
4. Dans l'app Homey : **Apps → Zendure Classic → Paramètres**. Tant qu'aucune clé n'est enregistrée, vous y trouvez les instructions et le champ **« Authorization Cloud Key »**.
5. Collez la clé dans le champ et touchez **Enregistrer**.

Après environ 15 secondes, la carte **« Zendure Cloud »** en haut indique **« Connecté via le Zendure Cloud »** avec une coche verte. En dessous, sous **« Appareils du compte Zendure »**, vous voyez les appareils trouvés. Plus tard, vous modifiez la clé via la ligne **« Zendure Cloud Key »**.

<img src="bilder/fr/settings.png" alt="Page des paramètres : connexion au Zendure Cloud et appareils du compte" width="320">

> ⚠️ Traitez la Cloud Key comme un mot de passe. Elle donne accès aux données de vos appareils. L'app ne l'envoie que chiffrée et uniquement aux serveurs de Zendure.

L'app n'affiche que les appareils qu'elle prend en charge. Elle masque les compteurs, les prises et les appareils SolarFlow plus récents du même compte.

[↑ Sommaire](#sommaire)

## 4. Ajouter les appareils

1. Dans l'app Homey, touchez **Appareils → +** et choisissez **Zendure Classic**.
2. Choisissez le type d'appareil et ajoutez l'appareil :
    - **Zendure Solaire** pour les valeurs solaires
    - **Zendure Batterie** pour la batterie
3. Ajoutez **les deux** pour chaque appareil Zendure. L'ordre n'a pas d'importance.

Si vous avez plusieurs appareils Zendure ou si votre appareil porte un nom personnel dans l'app Zendure, les appareils Homey reprennent ce nom, p. ex. « Balcon Solaire » et « Balcon Batterie ». Le nom proposé est dans la langue réglée dans Homey.

| Icône | Appareil |
|---|---|
| <img src="bilder/icon-solar.png" alt="Icône de l'appareil Zendure Solaire" width="48"> | **Zendure Solaire** |
| <img src="bilder/icon-battery.png" alt="Icône de l'appareil Zendure Batterie" width="48"> | **Zendure Batterie** |

[↑ Sommaire](#sommaire)

## 5. Ce qu'affichent les appareils

**Zendure Solaire :**

- **Puissance solaire** totale
- **Entrées solaires 1 et 2.** Si votre appareil signale d'autres entrées, elles apparaissent automatiquement.
- **Production solaire aujourd'hui** (repart de 0 à minuit) et **production solaire totale**
- **Sortie vers la maison :** ce que le hub fournit actuellement à l'onduleur ou à la maison

**Zendure Batterie :**

- **Niveau de charge** en pour cent
- **Puissance batterie :** positive pendant la charge, négative pendant la décharge
- **État de la batterie :** en charge, en décharge ou en veille
- **Température batterie** (cellule la plus chaude)
- **Tension de cellule max. et min.** et **écart de tension des cellules.** Un petit écart signifie que les cellules sont bien équilibrées.
- **Santé de la batterie** (si l'appareil la transmet). Avec plusieurs batteries, c'est la plus faible qui compte.
- **À la limite de décharge :** ce que fait le hub quand la batterie est vide (veille ou arrêt)
- **Énergie chargée** et **énergie déchargée**
- **Plan énergétique :** le plan réglé dans l'app Zendure, p. ex. Smart CT, Ajustement ou Programmation
- **Limite de charge, limite de décharge, bypass, réinitialiser le bypass, bip sonore :** les réglages actuels du hub. Ils apparaissent dès que le hub les transmet.
- **Charge depuis le réseau** et **prise de secours,** si votre appareil en dispose

**Les deux appareils :**

- **Alarme de connectivité** (à partir de la version 2.0.3) : s'active si aucune donnée n'est arrivée pendant 15 minutes et se désactive au message suivant. Si le hub s'éteint la nuit parce que la batterie est vide, l'alarme se déclenche aussi.

Les valeurs viennent du Zendure Cloud. Le hub signale généralement les changements en quelques secondes. En plus, l'app demande toutes les valeurs chaque minute.

### Icônes dans l'appareil

En plus des icônes de Homey pour la puissance, l'énergie, le niveau de charge, la température et la tension, l'app utilise ces icônes :

| Icône | Valeur |
|---|---|
| <img src="bilder/symbol-state.png" alt="Icône État" width="32"> | État de la batterie, À la limite de décharge |
| <img src="bilder/symbol-cells.png" alt="Icône Cellules" width="32"> | Écart de tension des cellules, Santé de la batterie |
| <img src="bilder/symbol-limit.png" alt="Icône Limite" width="32"> | Limite de charge, Limite de décharge |
| <img src="bilder/symbol-bypass.png" alt="Icône Bypass" width="32"> | Bypass, Réinitialiser le bypass |
| <img src="bilder/symbol-bell.png" alt="Icône Cloche" width="32"> | Bip sonore |
| <img src="bilder/symbol-mode.png" alt="Icône Plan énergétique" width="32"> | Plan énergétique |

[↑ Sommaire](#sommaire)

## 6. « Affichage seul » et commande

Pour l'instant, seuls le **SolarFlow Hub 1200** et le **Hub 2000** peuvent être commandés. Pour l'AIO 2400 et l'Ace 1500, l'app affiche uniquement les valeurs.

Chaque appareil batterie démarre en mode **« Affichage seul »**. Homey affiche alors uniquement les valeurs et ne modifie rien. Ainsi, rien ne peut être déréglé par erreur.

**Activer la commande :**

1. Ouvrez l'appareil **Zendure Batterie**, puis la **roue dentée (paramètres)**.
2. Sous **« Commande »**, désactivez l'option **« Affichage seul »**.
3. Si besoin, verrouillez certains réglages : décochez p. ex. **« Commander le bypass »**.

Des curseurs, des sélecteurs et des interrupteurs apparaissent alors dans l'appareil pour les réglages autorisés. Les actions Flow fonctionnent également.

- **Limite de charge** (70–100 %) : le hub charge la batterie jusqu'à ce niveau.
- **Limite de décharge** (0–50 %) : le hub décharge la batterie jusqu'à ce niveau.
- **Bypass** (automatique / toujours désactivé / toujours activé) : le bypass envoie l'énergie solaire directement à l'onduleur, sans passer par la batterie.
- **Réinitialiser le bypass** (activé / désactivé) : remet le bypass en automatique le lendemain, après une commutation manuelle.
- **Bip sonore** (activé / désactivé) : bip du hub

**Bon à savoir :**

- Le hub enregistre ces réglages **de façon permanente**. Ne les modifiez donc qu'occasionnellement, pas toutes les minutes. L'app autorise au maximum une modification par minute et par réglage.
- Après chaque modification, l'app attend la confirmation du hub (jusqu'à 20 secondes). Homey n'affiche la nouvelle valeur qu'à ce moment-là.
- Si un appareil est en « Affichage seul » ou si un réglage est verrouillé, l'app refuse toute commande, qu'elle vienne de l'appareil ou d'un Flow.

> ℹ️ **La puissance fixe et le plan énergétique** ne peuvent volontairement **pas** être réglés depuis Homey. Avec Smart CT, le Zendure Cloud envoie lui-même une nouvelle puissance au hub toutes les quelques secondes et écraserait aussitôt toute valeur venant de Homey. Le plan énergétique se règle dans l'app Zendure. Homey l'affiche et peut y réagir dans des Flows.

[↑ Sommaire](#sommaire)

## 7. Cartes Flow

Toutes les cartes de l'app appartiennent à l'appareil **Zendure Batterie**. Pour les mesures comme la puissance ou la température et pour l'alarme de connectivité, il y a les **cartes standard** de Homey, p. ex. « L'énergie a changé ». Elles existent pour les deux appareils.

**Quand …**

- L'état de la batterie a changé (avec l'état)
- Le plan énergétique a changé (avec le plan énergétique)

**Et …**

- La batterie est / n'est pas en charge, en décharge ou en veille
- Le plan énergétique est / n'est pas Smart CT, Ajustement, Programmation, Priorité batterie, Prix de l'électricité ou Aucun plan

**Alors …**

- Définir la limite de charge à X %
- Définir la limite de décharge à X %
- Régler le bypass sur automatique / toujours désactivé / toujours activé
- Réinitialiser le bypass en automatique : activé/désactivé
- Bip sonore : activé/désactivé

Les cartes Alors ne fonctionnent que si « Affichage seul » est désactivé et si le réglage concerné est autorisé ([chapitre 6](#6--affichage-seul--et-commande)).

**Exemple « Réserve en cas de tempête » :** Quand une alerte météo arrive (p. ex. d'une app météo) → Alors *Définir la limite de décharge à 40 %*. Plus tard, revenez à votre valeur habituelle avec un deuxième Flow.

**Exemple « Info en cas de changement de plan » :** Quand *Le plan énergétique a changé* → Alors *Envoyer une notification* avec le tag *Plan énergétique*.

**Exemple « Plus de données » :** Quand l'*alarme de connectivité* de Zendure Batterie s'active (carte standard de Homey) → Alors *Envoyer une notification*.

[↑ Sommaire](#sommaire)

## 8. Widgets pour le tableau de bord

Pour chaque widget, choisissez l'**appareil** dans ses paramètres. Vide ou **« Tous les appareils (total) »** additionne tous les appareils Zendure. Les images montrent des données d'exemple.

**Zendure Flux d'énergie** : solaire, batterie et maison avec le sens du flux. Avec l'option « Afficher les entrées solaires et les détails de la batterie », vous voyez aussi les entrées, la température et la santé de la batterie.

<img src="bilder/fr/widget-energieflow.png" alt="Widget Flux d'énergie" width="320">

**Zendure Batterie** : niveau de charge sous forme d'anneau, charge ou décharge avec puissance, santé de la batterie et température.

<img src="bilder/fr/widget-akku.png" alt="Widget Batterie" width="320">

**Zendure Courbe du jour** : solaire, maison et batterie au fil de la journée par pas de 5 minutes, avec le niveau de charge en dessous. Touchez ou survolez la courbe pour voir les valeurs à une heure donnée.

<img src="bilder/fr/widget-verlauf.png" alt="Widget Courbe du jour" width="320">

**Zendure Bilan du jour** : énergie du jour en kWh : solaire, vers la maison, batterie chargée et déchargée, ainsi que la part de la batterie dans la consommation de la maison.

<img src="bilder/fr/widget-bilanz.png" alt="Widget Bilan du jour" width="320">

**Zendure Entrées solaires** : puissance par entrée avec production du jour et part, par appareil si vous en avez plusieurs.

<img src="bilder/fr/widget-solar.png" alt="Widget Entrées solaires" width="320">

Les valeurs du jour repartent de zéro à minuit (fuseau horaire de votre Homey). L'app les calcule elle-même à partir de la puissance. Elles peuvent donc différer légèrement de celles de l'app Zendure. Pendant que Homey redémarre ou si aucune donnée n'arrive, l'app ne compte pas.

[↑ Sommaire](#sommaire)

## 9. Homey Energy

- **Zendure Solaire** apparaît dans Homey Energy comme **installation solaire** avec puissance et production.
- **Zendure Batterie** apparaît comme **batterie domestique** avec niveau de charge, puissance de charge et de décharge ainsi qu'énergie chargée et déchargée.

[↑ Sommaire](#sommaire)

## 10. Paramètres de l'app et diagnostic

Sous **Apps → Zendure Classic → Paramètres**, vous trouvez une vue d'ensemble :

- **Zendure Cloud :** connexion au Zendure Cloud, dernier message et nombre de messages. Une coche verte signifie connecté, un point d'exclamation rouge signale une erreur avec sa raison.
- **Appareils du compte Zendure :** une carte par appareil avec le nom, le modèle et, à droite, l'heure du dernier message. « Données obsolètes » signifie que rien n'est arrivé depuis plus d'une heure. Touchez une carte pour ouvrir la page de l'appareil avec le numéro de série, le nombre de messages et de rapports complets, ainsi que les commandes et le dernier message de cet appareil uniquement.
- **Zendure Cloud Key :** instructions et champ pour la clé
- **Commandes :** réglages envoyés par Homey à vos appareils et modifications faites dans l'app Zendure, avec l'heure et la source
- **Dernier message :** les dernières valeurs reçues du hub
- **Migration depuis Zendure Classic Legacy :** apparaît tout en haut tant que l'ancienne app est encore installée ([chapitre 11](#11-migration-depuis-lancienne-app))

Le bouton en haut à gauche ou le geste de retour vous ramène au niveau précédent. La page suit le mode clair ou sombre de votre téléphone.

**En cas de problème :**

1. Reproduisez le problème.
2. Envoyez un **rapport de diagnostic** depuis la page de l'app et décrivez brièvement ce qui s'est passé.
3. Vos questions et retours sont aussi les bienvenus sur le **forum Homey** : allemand https://community.homey.app/t/160740, anglais https://community.homey.app/t/160523

[↑ Sommaire](#sommaire)

## 11. Migration depuis l'ancienne app

Depuis la version 2.0, Zendure Classic est une nouvelle app dans l'App Store. L'ancienne app s'appelle **« Zendure Classic Legacy »** et a une icône grise. Elle continue de fonctionner tant qu'elle est utilisée, mais ne reçoit plus de nouvelles fonctions. La migration est donc **recommandée mais pas obligatoire**.

**Ce que la nouvelle app reprend :** la Cloud Key, les noms des appareils, « Affichage seul » et les réglages autorisés, les compteurs et les valeurs du jour.

**Ce qui ne se fait pas automatiquement :** vous devez basculer les Flows et les widgets du tableau de bord à la main, car Homey ne permet pas aux apps de les modifier. L'historique (Insights) et les valeurs dans Homey Energy repartent de zéro avec le nouvel appareil.

### Comment migrer

1. **Mettre à jour l'ancienne app.** Il lui faut au moins la version 1.1.9, sinon elle ne peut pas transmettre sa connexion.
2. **Installer la nouvelle app.** Elle attend tant que l'ancienne app est encore connectée au Zendure Cloud.
3. **Renommer les anciens appareils** (astuce), p. ex. en « Zendure Batterie ancien ». L'ancien et le nouveau se distinguent alors facilement dans les Flows.
4. **Ajouter à nouveau les appareils :** **Appareils → + → Zendure Classic**, puis Zendure Batterie ou Zendure Solaire. Les appareils de l'ancienne app sont en haut de la liste. Avec le premier appareil, la nouvelle app reprend la connexion. L'ancienne app n'affiche alors plus de valeurs.
5. **Basculer les Flows :** ouvrez chaque Flow avec un ancien appareil Zendure et choisissez la carte du nouvel appareil. Réinsérez aussi les tags comme la puissance.
6. **Basculer les tableaux de bord :** ajoutez à nouveau le widget, choisissez l'appareil et supprimez l'ancien widget.
7. **Supprimer l'ancienne app** quand tout fonctionne. Homey affiche ensuite comme défectueux les Flows qui utilisent encore d'anciens appareils.

Vous voyez l'avancement dans les paramètres de l'app sous **« Migration depuis Zendure Classic Legacy »**, p. ex. « Repris : 3 sur 4 appareils ».

<img src="bilder/fr/move.png" alt="Page de migration dans les paramètres de l'app avec les trois étapes" width="320">

> ⚠️ Les Flows avec les anciens appareils ne fonctionnent plus à partir de l'étape 4. Prévoyez un peu de temps pour les basculer et faites de préférence les étapes 4 à 6 à la suite.

### Si vous gardez l'ancienne app

L'ancienne app (version 1.1.9) a les mêmes appareils, cartes Flow et widgets, ce guide est donc aussi valable pour elle. Dans les paramètres de l'app, elle s'appelle « Zendure Classic Legacy » et est grise. Ces améliorations n'existent que dans la nouvelle app :

- Alarme de connectivité après 15 minutes sans données
- Les compteurs et les valeurs du jour s'arrêtent quand aucune donnée n'arrive
- reconnexion plus fiable, surtout avec plusieurs hubs
- contrôle plus strict de la Cloud Key

Les nouveaux utilisateurs ne trouvent plus l'ancienne app dans l'App Store.

[↑ Sommaire](#sommaire)

## 12. Questions fréquentes et erreurs

Touchez une question ou un message pour voir la réponse.

<details>
<summary><b><i>Cloud Key manquante …</i></b></summary>

Saisissez la clé de l'app Zendure ([chapitre 3](#3-saisir-la-cloud-key)).

</details>

<details>
<summary><b><i>Cloud Key invalide …</i></b></summary>

Copiez et collez à nouveau la clé **en entier**.

</details>

<details>
<summary><b><i>La Cloud Key renvoie vers un serveur inconnu … et n'a pas été envoyée.</i></b></summary>

Copiez à nouveau la clé **en entier** depuis l'app Zendure. Si le message persiste, indiquez le nom du serveur affiché sur le [forum](https://community.homey.app/t/160523), mais jamais la clé elle-même.

</details>

<details>
<summary><b><i>Aucun appareil compatible trouvé pour cette Cloud Key …</i></b></summary>

Utilisez la clé du compte dans lequel l'appareil est configuré. Les appareils Zendure plus récents sont pris en charge par l'app Zendure officielle.

</details>

<details>
<summary><b><i>Accès refusé (Not authorized) · nouvel essai à …</i></b></summary>

Le plus souvent, un autre système utilise la même clé, p. ex. Home Assistant, ioBroker ou une deuxième app Homey. Coupez la connexion à cet endroit. L'app réessaie après 10 minutes. Si vous enregistrez à nouveau la clé dans les paramètres de l'app, elle essaie immédiatement.

</details>

<details>
<summary><b><i>En attente de la migration : Zendure Classic Legacy est encore connectée.</i></b></summary>

L'ancienne app garde encore la connexion. Ajoutez vos appareils dans la nouvelle app, elle prendra alors le relais ([chapitre 11](#11-migration-depuis-lancienne-app)).

</details>

<details>
<summary><b><i>L'ancienne app Zendure Classic … mais ne peut pas transmettre la connexion</i></b></summary>

Mettez l'ancienne app à jour vers la version 1.1.9 ou plus récente, ou supprimez-la.

</details>

<details>
<summary><b><i>L'ancienne app n'a pas transmis la connexion. Nouvel essai dans une minute.</i></b></summary>

Patientez un peu, l'app réessaie chaque minute. Sinon, touchez **« Reprendre la connexion maintenant »** dans les paramètres de l'app sous « Migration depuis Zendure Classic Legacy ».

</details>

<details>
<summary><b>Les anciens appareils n'affichent plus de valeurs</b></summary>

La nouvelle app a repris la connexion. C'est normal. Si vous avez supprimé la nouvelle app, vous pouvez toucher **« Récupérer la connexion »** dans l'ancienne app.

</details>

<details>
<summary><b><i>Serveur Zendure injoignable …</i></b></summary>

Vérifiez la connexion Internet de Homey. L'app réessaie automatiquement.

</details>

<details>
<summary><b><i>Aucun appareil Zendure trouvé …</i> lors de l'ajout</b></summary>

Saisissez d'abord la Cloud Key et attendez que « Connecté » apparaisse.

</details>

<details>
<summary><b>Appareil « indisponible » : <i>En attente des données de l'appareil Zendure …</i></b></summary>

Le hub est-il en ligne dans l'app Zendure ? Après la connexion, cela peut prendre jusqu'à une minute.

</details>

<details>
<summary><b>Avertissement <i>Pas de connexion au Zendure Cloud …</i></b></summary>

Les valeurs affichées sont peut-être obsolètes. Consultez l'erreur dans les paramètres de l'app.

</details>

<details>
<summary><b>Avertissement <i>Aucun message de cet appareil depuis plus d'une heure.</i></b></summary>

Le hub est hors ligne, p. ex. sans Wi-Fi. Vérifiez dans l'app Zendure.

</details>

<details>
<summary><b><i>Commande verrouillée : désactivez « Affichage seul » dans les paramètres de l'appareil.</i></b></summary>

Voir [chapitre 6](#6--affichage-seul--et-commande).

</details>

<details>
<summary><b><i>Le réglage « … » est verrouillé dans les paramètres de l'appareil.</i></b></summary>

Cochez ce réglage dans les paramètres de l'appareil.

</details>

<details>
<summary><b><i>La commande n'est pour l'instant disponible que pour le SolarFlow Hub 1200/2000 …</i></b></summary>

L'AIO 2400 et l'Ace 1500 peuvent seulement être affichés.

</details>

<details>
<summary><b><i>Trop de modifications d'affilée – réessayez dans … s.</i></b></summary>

Une modification par minute est possible pour chaque réglage.

</details>

<details>
<summary><b><i>Le hub n'a pas confirmé la modification.</i></b></summary>

Vérifiez dans l'app Zendure si la modification est bien arrivée. Le hub est-il en ligne ?

</details>

<details>
<summary><b>Je voudrais une puissance fixe ou zéro injection</b></summary>

Le hub s'en charge lui-même : dans l'app Zendure, configurez le plan énergétique Smart CT avec un compteur, p. ex. un Shelly. Ce n'est pas réglable depuis Homey ([chapitre 6](#6--affichage-seul--et-commande)).

</details>

<details>
<summary><b>L'alarme de connectivité s'active la nuit</b></summary>

Le hub s'éteint quand la batterie est vide et n'envoie alors plus rien. L'appareil indique sous « À la limite de décharge » si votre hub s'arrête ou passe en veille quand la batterie est vide.

</details>

<details>
<summary><b>Les valeurs du jour diffèrent de l'app Zendure</b></summary>

L'app les calcule elle-même à partir de la puissance. De petits écarts sont normaux. S'il manque une période, Homey n'était pas connecté pendant ce temps.

</details>

<details>
<summary><b>Deux appareils identiques dans le compte Zendure</b></summary>

Dans les paramètres de l'app, sous « Appareils du compte Zendure », vous voyez le nom et le modèle. Choisissez le bon appareil lors de l'ajout.

</details>

Rien ne correspond ? Voici comment envoyer un rapport de diagnostic : [chapitre 10](#10-paramètres-de-lapp-et-diagnostic).

[↑ Sommaire](#sommaire)

## 13. Nouveautés des dernières versions

- **2.0.4 :** La Cloud Key est toujours envoyée chiffrée et uniquement aux serveurs de Zendure. Si une clé renvoie vers un serveur inconnu, l'app vous le dit.
- **2.0.3 :** Alarme de connectivité après 15 minutes sans données. Les compteurs et les valeurs du jour ne continuent plus sans données. Reconnexion plus fiable et, avec plusieurs hubs, un appareil n'affiche plus les valeurs d'un autre.
- **2.0.2 :** Les nouveaux appareils reçoivent un nom dans la langue de votre Homey.
- **2.0.0 :** Nouvelle app dans l'App Store avec migration depuis l'ancienne ([chapitre 11](#11-migration-depuis-lancienne-app)).

[↑ Sommaire](#sommaire)

[‹ Tous les guides](../README.fr.md)
