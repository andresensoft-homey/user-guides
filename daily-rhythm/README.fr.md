<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Tous les guides](../README.fr.md)

# Rythme quotidien pour Homey – Guide

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="Icône de l'app Rythme quotidien : barres et horloge sur fond orange" width="96">

**Version 2.1.0** · État décembre 2026 · [App dans le Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Questions sur le forum](https://community.homey.app/t/161782)

**Rythme quotidien** apprend quand quelque chose se produit chaque jour chez vous, par exemple quand vous rentrez ou quand vous vous levez, et démarre vos Flows suffisamment tôt avant.

> ℹ️ L'App Store propose la version 2.0.3. Tout ce qui porte la mention **« à partir de la version 2.1.0 »** est déjà dans la [version de test](https://homey.app/a/com.andresensoft.dailyrhythm/test/) et arrivera plus tard dans le store.

> 🔁 **Vous utilisez encore l'ancienne app « Rythme quotidien Legacy »** (icône grise) ? La nouvelle reprend vos événements et tout ce qui a été appris. La marche à suivre se trouve au [chapitre 12](#12-déménagement-depuis-lancienne-app).

## Sommaire

1. [À quoi sert l'app](#1-à-quoi-sert-lapp)
2. [Installation](#2-installation)
3. [Ajouter un événement](#3-ajouter-un-événement)
4. [Signaler des événements](#4-signaler-des-événements)
5. [Comment l'app apprend](#5-comment-lapp-apprend)
6. [Réglages d'un événement](#6-réglages-dun-événement)
7. [Cartes Flow](#7-cartes-flow)
8. [Exemples](#8-exemples)
9. [Vacances, jours libres et exceptions](#9-vacances-jours-libres-et-exceptions)
10. [Page des réglages de l'app](#10-page-des-réglages-de-lapp)
11. [Widgets pour le tableau de bord](#11-widgets-pour-le-tableau-de-bord)
12. [Déménagement depuis l'ancienne app](#12-déménagement-depuis-lancienne-app)
13. [Questions fréquentes](#13-questions-fréquentes)
14. [Nouveautés des dernières versions](#14-nouveautés-des-dernières-versions)

**Aide rapide :** [Ajouter un événement](#3-ajouter-un-événement) · [Préchauffer](#8-exemples) · [Vacances et jours libres](#9-vacances-jours-libres-et-exceptions) · [Déménager depuis l'ancienne app](#12-déménagement-depuis-lancienne-app) · [Questions fréquentes](#13-questions-fréquentes)

Touchez les images pour les agrandir.

## 1. À quoi sert l'app

Beaucoup de choses se passent chaque jour à peu près à la même heure : vous rentrez, vous vous levez, vous allez vous coucher. Rythme quotidien apprend quand ces événements se produisent d'habitude chaque jour de la semaine et démarre vos Flows suffisamment tôt avant. Si un événement ne se produit pas, l'app peut aussi démarrer un Flow.

Exemples :

- **Arrivée :** Le chauffage au sol préchauffe deux heures avant.
- **Lever :** L'eau chaude ou le sèche-serviettes est prêt à temps.
- **Coucher :** La lumière est tamisée, la chambre aérée.

L'app ne commande elle-même aucun appareil. Elle fournit seulement la prévision. Vous décidez dans vos Flows de ce qui en découle. Sur le tableau de bord, des widgets vous montrent ce qui est prévu aujourd'hui ([chapitre 11](#11-widgets-pour-le-tableau-de-bord)). Toutes les données restent sur votre Homey.

[↑ Sommaire](#sommaire)

## 2. Installation

Il vous faut un **Homey Pro** avec Homey 12.4.5 ou plus récent.

1. Ouvrez la page dans le Homey App Store : https://homey.app/a/com.andresensoft.dailyrhythm/
2. Touchez **Installer** et choisissez votre Homey.

Lors de l'installation, Homey affiche une autorisation pour l'ancienne app Rythme quotidien. La nouvelle app s'en sert pour récupérer vos données lors du déménagement. Elle n'a pas d'autre droit.

Vous n'avez pas besoin d'appareil. À partir de la version 2.1.0, vous pouvez ajouter deux interrupteurs pour les vacances et les jours libres ([chapitre 9](#9-vacances-jours-libres-et-exceptions)).

L'app est disponible en allemand, anglais, néerlandais, français, italien, espagnol, suédois, norvégien et danois. Elle utilise la langue de votre Homey, et l'anglais pour les autres langues.

[↑ Sommaire](#sommaire)

## 3. Ajouter un événement

1. Dans l'app Homey, ouvrez **Plus → Apps → Rythme quotidien → Réglages** et touchez **Ajouter un événement**.
2. Choisissez un **modèle** (voir ci-dessous).
3. Saisissez un **nom**, p. ex. « Arrivée » ou « Arrivée Alex », et touchez **Créer**.

Vous pouvez ajouter autant d'événements que vous voulez, p. ex. un par personne.

| Modèle | Préréglage |
|---|---|
| **Arrivée** | État : marche = présent, arrêt = absent. Un long « arrêt » compte comme vacances. |
| **Lever** | Moment : premier signalement entre 4:00 et 12:00 |
| **Coucher** | Moment : dernier signalement entre 19:00 et 4:00 |
| **Événement personnel comme moment** | premier signalement de la journée |
| **Événement personnel avec état marche/arrêt** | comme Arrivée, mais sans vacances |

La différence entre état et moment est expliquée au [chapitre 4](#4-signaler-des-événements).

[↑ Sommaire](#sommaire)

## 4. Signaler des événements

L'app ne sait que ce que vous lui signalez. Il existe une action Flow pour chaque type d'événement :

### État marche/arrêt

L'action s'appelle **Signaler l'état de … : marche / arrêt**. Exemple Arrivée :

| Quand … | Alors … |
|---|---|
| La porte d'entrée a été déverrouillée | Signaler l'état de Arrivée : **marche** |
| La porte d'entrée a été verrouillée | Signaler l'état de Arrivée : **arrêt** |

L'événement se produit quand l'état passe à « marche » après une durée d'arrêt minimale (2 heures d'« arrêt » par défaut) et y reste au moins pendant la durée de confirmation (5 minutes par défaut). Déverrouiller brièvement la porte en partant et les courts trajets ne comptent donc pas.

### Moment

L'action s'appelle **Signaler …**. Exemple Lever :

| Quand … | Alors … |
|---|---|
| La lampe de la chambre a été allumée | Signaler Lever |

Chaque jour, c'est le **premier** ou le **dernier** signalement dans la plage horaire qui compte. Des signalements à moins de 10 minutes d'intervalle comptent pour un seul. Un détecteur de mouvement qui signale sans arrêt n'est donc pas un problème.

> 💡 Plus le signalement est fiable, meilleure est la prévision. Une serrure, un interrupteur ou un détecteur de mouvement conviennent bien.

[↑ Sommaire](#sommaire)

## 5. Comment l'app apprend

- **Prévision :** L'app prend les 4 derniers jours identiques, p. ex. les 4 derniers lundis, et calcule la médiane. Une seule valeur aberrante la décale à peine.
- **Jours similaires :** Si l'heure habituelle d'autres jours se trouve dans la même tolérance, ces jours comptent pour moitié, p. ex. mar à ven pour le lundi. Une journée atypique pèse alors moins. Le tableau de la semaine indique alors p. ex. « avec mar, mer ». Les jours ayant leur propre heure, comme le week-end, restent à part. Vous pouvez désactiver cela sous « Avancé » ([chapitre 6](#6-réglages-dun-événement)).
- **Fiabilité :** la part de ces jours où l'événement s'est produit à ±30 minutes de l'heure prévue. Les jours sans l'événement (p. ex. télétravail pour « Arrivée ») comptent contre.
- **Phase d'apprentissage :** Un jour de la semaine a besoin de 3 occurrences pour avoir sa propre prévision. En attendant, l'app utilise tous les jours ouvrés (lun–ven) ou le week-end ensemble et affiche « Provisoire », avec une fiabilité réduite de moitié. Après environ 3 semaines, chaque jour a sa propre prévision.
- **Pas de schéma régulier :** Si un événement ne se produit jamais ou rarement un jour donné, l'app ne prévoit rien pour ce jour.
- **Limite du jour :** Pour les statistiques, une journée commence à 4:00. 0:30 appartient donc encore à la veille.
- **Prochaine occurrence :** Les déclencheurs regardent toujours la prochaine occurrence prévue. Si l'événement est fait aujourd'hui ou ne s'est pas produit, la prévision pour demain s'applique aussitôt. Une avance fonctionne donc aussi au-delà de minuit et de 4:00.

### Période calme (seulement pour un état)

Si vous verrouillez aussi la porte de l'intérieur la nuit, activez pour l'événement « Arrivée » **« Arrêt » pendant la période calme n'est pas une pause** et réglez la période calme (22:00–06:00 par défaut).

- Verrouiller pendant la période calme compte alors comme repos nocturne. Déverrouiller le matin n'est pas une arrivée.
- Si vous rentrez pendant la période calme et verrouillez aussitôt de l'intérieur, cela compte comme une arrivée.
- Si vous partez tôt, p. ex. à 5:30, l'app affiche d'abord « repos nocturne ». Si « arrêt » dure jusqu'à 3 heures après la fin de la période calme, cela compte rétroactivement comme un départ.

[↑ Sommaire](#sommaire)

## 6. Réglages d'un événement

Sur la page des réglages de l'app, touchez un événement, descendez jusqu'à **Réglages**, modifiez les valeurs et touchez **Enregistrer**. Les modifications agissent aussi rétroactivement : l'app réévalue tous les signalements enregistrés.

**Pour tous les événements**

- **Prévision ces jours-là** (par défaut : tous les jours) : boutons lun à dim. Les jours désélectionnés n'ont ni prévision ni déclencheurs, mais l'app continue d'apprendre. Au moins un jour doit être sélectionné.
- **Fiabilité minimale pour les déclencheurs** (50 %) : en dessous, le déclencheur « avant / après l'heure prévue » ne se déclenche pas.

**Seulement pour un état marche/arrêt**

- **Durée de confirmation** (5 min) : « marche » doit durer au moins ce temps.
- **Durée d'arrêt minimale** (2 h) : l'état doit avoir été « arrêt » au moins ce temps avant.

**Seulement pour un moment**

- **Plage horaire de / jusqu'à** (selon le modèle) : seuls les signalements dans cette plage comptent. 4:00 à 4:00 signifie toute la journée.
- **Quel signalement compte** (premier ou dernier) : le premier p. ex. pour le lever, le dernier pour le coucher.

### Avancé

Les champs moins utilisés sont repliés. À côté de « Avancé », vous voyez « par défaut » ou « modifié (n) », et un bouton rétablit les valeurs du modèle.

- **Jours identiques utilisés** (4) : 3 à 8, voir [chapitre 5](#5-comment-lapp-apprend).
- **Nombre minimum d'occurrences** (3) : à partir de quand un jour a sa propre prévision.
- **Tolérance** (30 min) : ± autour de l'heure prévue. Un déclencheur « avant » est considéré comme à l'heure pendant ce temps.
- **Inclure les jours similaires** (marche) : voir [chapitre 5](#5-comment-lapp-apprend).

Seulement pour un état :

- **« Arrêt » pendant la période calme n'est pas une pause** (arrêt) et **Période calme de / jusqu'à** (22:00 / 06:00) : voir [chapitre 5](#5-comment-lapp-apprend).
- **Un long « arrêt » compte comme vacances pour tous les événements** (activé pour Arrivée) et **Vacances après** (36 h) : voir [chapitre 9](#9-vacances-jours-libres-et-exceptions).

[↑ Sommaire](#sommaire)

## 7. Cartes Flow

Pour toutes les cartes avec « … », vous choisissez l'événement dans la liste.

### Quand …

- **… : … minutes avant / après l'heure prévue, seulement si pas encore produit / toujours :**
  - Se déclenche une fois par occurrence à cette distance de l'heure prévue, 0 à 1440 minutes, aussi au-delà de minuit et de 4:00.
  - **avant + seulement si pas encore produit :** l'avance, p. ex. pour préchauffer. Pour les événements avec état, seulement tant que l'état est « arrêt ». Si vous étiez encore à la maison à ce moment et partez plus tard, la carte se déclenche à votre départ.
  - **après + seulement si pas encore produit :** « ne s'est pas produit jusque-là », p. ex. pour arrêter le préchauffage si vous n'êtes toujours pas rentré 45 minutes après l'heure habituelle.
  - **après + toujours :** X minutes après l'heure prévue, que l'événement se soit produit ou non.
  - Elle ne se déclenche pas sous la fiabilité minimale de l'événement, en cas de pause, de vacances, de prévision suspendue aujourd'hui ou un jour exceptionnel sans déclencheurs.
  - Elle rattrape les moments manqués (p. ex. après un redémarrage) : « avant » jusqu'à la fin de la tolérance, « après » avec 60 minutes de retard au maximum.
  - Tags : heure prévue, fiabilité, écart typique, déjà produit (oui/non).
- **… détecté :** L'app a compté l'événement. Tags : heure, écart par rapport à la prévision en minutes.
- **État de … signalé :** se déclenche à chaque signalement « marche » ou « arrêt », immédiatement et même si l'état n'a pas changé. Contrairement à « … détecté », donc aussi quand vous partez. Tags : état (marche/arrêt), « État est marche » (oui/non), heure. Seulement pour les événements avec état.
- **Nouvelle prévision pour … :** quand la prévision de la prochaine occurrence change : à 4:00, avec de nouvelles données et juste après que l'événement du jour est fait ou ne s'est pas produit (alors pour demain).
- **Vacances détectées automatiquement** (à partir de la version 2.1.0) : quand une arrivée est à « arrêt » depuis plus longtemps que réglé sous « Vacances après » et que toutes les prévisions sont donc au repos. Ne se déclenche pas pour une pause par Flow ou interrupteur. Tag : « Depuis », le début de l'absence.
- **Vacances terminées** (à partir de la version 2.1.0) : quand les vacances détectées sont finies après l'arrivée confirmée. Tag : « Depuis ».

### Et …

- **… est / n'est pas prévu dans les … minutes :** vrai tant que la prochaine occurrence ne s'est pas encore produite et se trouve à ce nombre de minutes au maximum, aussi au-delà de 4:00.
- **… s'est / ne s'est pas produit aujourd'hui**
- **La fiabilité pour … est d'au moins / est inférieure à … % :** fiabilité de la prochaine occurrence, la même valeur que dans le tag « Fiabilité ».
- **Les prévisions sont / ne sont pas en pause :** en pause par un Flow ou à cause de vacances.
- **Aujourd'hui est / n'est pas un jour exceptionnel**
- **Les jours sont / ne sont pas traités comme …** (à partir de la version 2.1.0) : vrai tant que « À partir d'aujourd'hui, traiter les jours comme … » est actif avec ce jour. « Traiter aujourd'hui comme … » pour un seul jour ne compte pas.

### Alors …

- **Signaler …** (pour les moments)
- **Signaler l'état de … : marche / arrêt** (pour les états)
- **Suspendre la prévision pour … aujourd'hui :** aucun déclencheur pour la prochaine occurrence, le jour n'est pas appris. Si l'événement s'est déjà produit aujourd'hui, cela vaut pour demain.
- **Traiter aujourd'hui comme … :** pour les jours fériés, vaut pour tous les événements. Entre 0:00 et 4:00, cela vaut pour le nouveau jour calendaire. Pour l'annuler, choisissez le vrai jour de la semaine.
- **Marquer aujourd'hui comme … :** jour exceptionnel avec déclencheurs qui continuent, jour exceptionnel sans autres déclencheurs ou jour normal ([chapitre 9](#9-vacances-jours-libres-et-exceptions)). Entre 0:00 et 4:00, cela vaut pour le nouveau jour calendaire.
- **Mettre toutes les prévisions en pause pendant … jours :** à partir d'aujourd'hui, p. ex. avant des vacances. Après plus de 90 jours de pause, l'apprentissage recommence à zéro, car l'app ne garde les signalements que 90 jours.
- **Mettre toutes les prévisions en pause jusqu'à la reprise** (à partir de la version 2.1.0) : à partir d'aujourd'hui, sans date de fin, jusqu'à « Terminer la pause ».
- **À partir d'aujourd'hui, traiter les jours comme …** (à partir de la version 2.1.0) : chaque jour compte pour tous les événements comme le jour choisi, p. ex. pour des jours libres à la maison ([chapitre 9](#9-vacances-jours-libres-et-exceptions)).
- **Rétablir les jours de semaine normaux** (à partir de la version 2.1.0) : met fin à « À partir d'aujourd'hui, traiter les jours comme … » et annule aussi « Traiter aujourd'hui comme … ».
- **Terminer la pause :** met fin à la pause et annule la suspension du jour pour tous les événements.

### Tags pour tous les Flows

Pour chaque événement, il existe trois tags globaux : « Arrivée : heure prévue », « Arrivée : fiabilité » et « Arrivée : jour suivant » (jour de la semaine), chacun avec le nom de l'événement. Ils concernent la **prochaine** occurrence, donc déjà demain une fois que vous êtes levé. Vous pouvez les utiliser dans tous vos Flows, p. ex. dans une notification.

[↑ Sommaire](#sommaire)

## 8. Exemples

### Préchauffer avant votre arrivée

Créez une variable Logique **Préchauffer** (oui/non) et ces Flows :

| Quand … | Alors … |
|---|---|
| Arrivée : **120** minutes **avant** l'heure prévue, seulement si pas encore produit | Préchauffer = oui |
| Arrivée : **45** minutes **après** l'heure prévue, seulement si pas encore produit | Préchauffer = non |
| La porte d'entrée a été déverrouillée | Préchauffer = non |

Dans vos Flows de chauffage, traitez « Préchauffer = oui » comme « quelqu'un est là ». Quand vous rentrez, la présence normale prend le relais.

### Autres idées

- *Lever : 120 minutes avant l'heure prévue* → allumer le chauffage au sol de la salle de bains (donc à 3:00 pour un lever à 5:00).
- *Lever : 60 minutes après l'heure prévue, toujours* → baisser à nouveau le chauffage de la salle de bains.
- *Coucher : 15 minutes avant l'heure prévue* → tamiser la lumière du salon.
- *Arrivée : 30 minutes après l'heure prévue, seulement si pas encore produit* → notification « Plus tard aujourd'hui ? ».

> 💡 Les premières semaines, contentez-vous d'observer l'app. La page des réglages vous montre à quel point la prévision correspond à vos habitudes.

[↑ Sommaire](#sommaire)

## 9. Vacances, jours libres et exceptions

**Qu'est-ce qui convient à votre situation ?**

| Situation | Ce que vous utilisez |
|---|---|
| Vous êtes en voyage | rien, avec un événement « Arrivée » l'app le détecte elle-même, ou l'interrupteur **Vacances** |
| Vous êtes en congé à la maison | l'interrupteur **Jours libres à la maison** |
| Aujourd'hui est un jour férié | **Traiter aujourd'hui comme dimanche** |
| Un événement ne convient pas aujourd'hui, p. ex. télétravail | **Suspendre la prévision pour … aujourd'hui** |
| Toute la journée est différente, p. ex. quelqu'un est malade | **Jour exceptionnel** |
| Un événement n'a lieu que certains jours | **Prévision ces jours-là** |

### Vacances

**Automatique :** Pour les événements avec « Un long « arrêt » compte comme vacances pour tous les événements » (modèle Arrivée), l'app détecte elle-même les vacances dès que l'état est à « arrêt » depuis plus de 36 heures. Toutes les prévisions sont alors au repos et ces jours ne sont appris pour aucun événement. Les vacances se terminent à la prochaine arrivée.

**Mettre en pause soi-même :** Si vous voulez du calme dès votre départ, il y a trois possibilités. Les jours en pause ne déclenchent rien et ne sont normalement pas appris.

- Activer l'interrupteur **Vacances** (à partir de la version 2.1.0, voir ci-dessous)
- Carte **Mettre toutes les prévisions en pause jusqu'à la reprise** (à partir de la version 2.1.0), terminée avec **Terminer la pause**
- Carte **Mettre toutes les prévisions en pause pendant … jours**, se termine d'elle-même

### Jours libres à la maison

À partir de la version 2.1.0, **À partir d'aujourd'hui, traiter les jours comme samedi** transforme chaque jour en samedi, sans Flow quotidien. Cela vaut pour tous les événements, et les déclencheurs continuent avec les heures du samedi. **Rétablir les jours de semaine normaux** y met fin. C'est encore plus simple avec l'interrupteur **Jours libres à la maison**.

Si vous avez désélectionné le samedi pour un événement sous « Prévision ces jours-là », il ne déclenche rien pendant cette période.

### Deux interrupteurs : « Vacances » et « Jours libres à la maison » (à partir de la version 2.1.0)

<img src="bilder/device-vacation.png" alt="Appareil Vacances : interrupteur avec une valise" width="110"> <img src="bilder/device-home.png" alt="Appareil Jours libres à la maison : interrupteur avec une maison et une tasse" width="110">

L'app propose deux appareils que vous touchez comme n'importe quel interrupteur, placez sur le tableau de bord ou commandez dans des Flows. Pour les ajouter : **Appareils → + → Rythme quotidien**, puis **Interrupteur Vacances** ou **Interrupteur Jours libres à la maison**.

- **Vacances :** marche = pause sans date de fin, arrêt = terminer la pause.
- **Jours libres à la maison :** marche = chaque jour comme samedi, arrêt = jours de semaine normaux. Vous choisissez un autre jour dans les réglages de l'appareil sous **Traiter les jours comme**.

Les interrupteurs affichent toujours l'état réel, même si un Flow l'a changé. L'interrupteur « Vacances » n'affiche pas les vacances détectées automatiquement, car ce n'est pas une pause.

### Mode : qu'est-ce qui s'applique en ce moment ? (à partir de la version 2.1.0)

<img src="bilder/fr/mode.png" alt="Section Mode : chaque jour comme samedi, avec les deux options d'apprentissage" width="320">

La section **Mode** dans les réglages de l'app et le widget « Routines du jour » montrent ce qui s'applique et depuis quand, p. ex. « Chaque jour comme samedi depuis le 12/10 ».

<img src="bilder/fr/widget-mode.png" alt="Widget Routines du jour avec la ligne Chaque jour comme samedi depuis le 12/10" width="320">

Vous y décidez aussi si l'app continue d'apprendre pendant cette période. Les deux options sont d'abord désactivées :

- **Apprendre les jours « traités comme … » :** activé signifie que les jours libres comptent pour le jour choisi.
- **Apprendre les jours en pause :** activé signifie que rien ne se déclenche, mais que les signalements continuent de compter. Laissez désactivé si vous êtes en voyage pendant la pause.

> ⚠️ **Plus de 90 jours :** L'app conserve les signalements 90 jours. Si une pause dure plus longtemps, l'apprentissage recommence ensuite à zéro. Il en va de même pour « À partir d'aujourd'hui, traiter les jours comme … » sans apprentissage. À partir du 30e jour, la section « Mode » vous indique la date.

### Jours fériés

Un jour férié, lancez **Traiter aujourd'hui comme dimanche**, p. ex. avec une app de calendrier. Cela vaut pour tous les événements et seulement pour aujourd'hui.

### Un événement ne convient pas

- **Seulement aujourd'hui :** **Suspendre la prévision pour … aujourd'hui**, p. ex. l'arrivée en cas de télétravail. Le jour ne fausse alors pas les statistiques de cet événement.
- **Jours libres fixes :** Si vous n'avez besoin de l'arrivée qu'en semaine, par exemple, sélectionnez pour l'événement sous **Prévision ces jours-là** seulement lun à ven. Rien ne se déclenche alors le week-end, et le vendredi soir, la prochaine occurrence est lundi. Un jour férié avec « Traiter aujourd'hui comme dimanche » compte alors aussi comme jour libre.

### Jours exceptionnels

<img src="bilder/fr/exceptions.png" alt="Section Jours exceptionnels avec un jour proposé" width="320">

- **Jour exceptionnel :** Si toute la journée est différente, p. ex. parce que quelqu'un est malade, marquez-la comme jour exceptionnel. Elle n'est alors apprise pour **aucun** événement. C'est possible dans les réglages de l'app, dans le widget « Jour exceptionnel » ou par un Flow. Vous choisissez si les déclencheurs continuent aujourd'hui ou non.
- **Jours inhabituels :** Si au moins deux événements s'écartent un même jour, l'app le propose. **Ne pas compter** en fait après coup un jour exceptionnel, **C'était normal** masque la proposition. Rien ne se passe sans vous.
- **Après coup pour un événement :** Sous « Historique des 8 dernières semaines », vous retirez un jour avec **ne pas compter** et le remettez avec **compter à nouveau** ([chapitre 10](#10-page-des-réglages-de-lapp)).

[↑ Sommaire](#sommaire)

## 10. Page des réglages de l'app

Vous l'ouvrez sous **Plus → Apps → Rythme quotidien → Réglages**. Elle a trois niveaux : aperçu, événement et sous-pages. Les images montrent des données d'exemple.

### Aperçu

<img src="bilder/fr/settings-overview.png" alt="Aperçu avec événements, mode, jours exceptionnels et journal" width="320">

- **Événements :** une carte par événement avec l'heure prévue, le compte à rebours et la fiabilité, « fait » ou la progression de l'apprentissage. Touchez-la pour ouvrir la page de l'événement.
- **Mode** et **Jours exceptionnels :** voir [chapitre 9](#9-vacances-jours-libres-et-exceptions).
- **Journal :** écrit des détails dans le journal de l'app, uniquement pour le diagnostic. Désactivé par défaut.
- **« ? »** en haut à droite ouvre l'**Aide** avec onze chapitres à déplier.

### Page d'un événement

<img src="bilder/fr/settings-event.png" alt="Page de l'événement Arrivée avec la prochaine occurrence, la semaine et l'historique pour lundi" width="320">

- **Prochaine occurrence :** heure, aujourd'hui ou demain, compte à rebours, fiabilité et statut
- **Prévision par jour de la semaine :** une barre par jour. La hauteur montre la fiabilité, l'heure prévue est au-dessus. Les petites barres grises signifient : pas de prévision (« ··· » apprend encore, « – » pas de schéma, « libre » pour les jours désélectionnés).
- **Historique pour [jour] :** les derniers jours identiques sous forme de points. La ligne est l'heure prévue, la bande la tolérance, un cercle une valeur aberrante.
- **Réglages :** voir [chapitre 6](#6-réglages-dun-événement)
- **Effacer les données apprises :** efface les signalements et ce qui a été appris, l'événement reste.
- **Supprimer l'événement :** supprime l'événement avec toutes ses données. Les Flows avec cet événement indiquent ensuite « Événement introuvable ».

### Sous-pages

<img src="bilder/fr/settings-history.png" alt="Historique des 8 dernières semaines en mode sombre, avec l'évaluation de chaque jour" width="320">

- **Prévision par jour de la semaine :** heure, fiabilité, occurrences et remarque pour chaque jour
- **Historique des 8 dernières semaines :** une ligne par jour avec l'heure réelle, la prévision de l'époque, l'écart et l'évaluation
- **Derniers signalements :** les 30 derniers signalements avec l'heure

Les modes clair et sombre suivent votre téléphone. Sur l'iPhone, une bande blanche reste en bas en mode sombre. Elle fait partie de l'app Homey.

### Évaluation dans l'historique

Pour chaque jour, vous voyez son rôle dans la prévision actuelle pour son jour de la semaine :

| Évaluation | Signification |
|---|---|
| ✓ compté | est pris en compte et se trouve dans la tolérance autour de la prévision |
| ⚠ valeur aberrante (jaune) | est pris en compte mais s'en écarte davantage. Elle décale à peine la médiane, mais baisse la fiabilité. |
| ✗ aucune occurrence | est pris en compte, l'événement ne s'est pas produit ce jour-là. Baisse la fiabilité. |
| · trop ancien | ne fait plus partie des derniers jours identiques |
| ⊘ non compté (gris) | suspendu, en pause, vacances, jour exceptionnel, « comme un autre jour » ou retiré par vous |
| · aujourd'hui | la journée n'est pas finie |

Sur la sous-page « Historique des 8 dernières semaines », chaque jour a l'option **ne pas compter**. Elle le retire complètement des statistiques, p. ex. un jour avec un rendez-vous chez le médecin. Le jour identique précédent prend alors sa place. **compter à nouveau** le remet ; cela marche aussi pour les jours où vous avez suspendu la prévision. Pause et vacances ne se terminent que par la pause ou par l'arrivée, un jour exceptionnel s'annule dans l'aperçu avec **compter à nouveau**.

### Statut d'un événement

- *En attente du premier signalement*
- *Apprentissage (2 sur 3)*
- *Provisoire : jours ouvrés regroupés* ou *week-end regroupé*
- *Prévision active*
- *Trop incertain pour les déclencheurs*
- *Pas de schéma régulier*
- *Pas de prévision aujourd'hui (jour libre)*
- *Suspendu aujourd'hui*, *En pause jusqu'au …*, *En pause jusqu'à la reprise*, *Vacances détectées*, *Jour exceptionnel, aucun déclencheur aujourd'hui*, *Ne s'est pas produit aujourd'hui*

Si un autre jour s'applique aujourd'hui, il est indiqué derrière, p. ex. « · comme dimanche ».

[↑ Sommaire](#sommaire)

## 11. Widgets pour le tableau de bord

Il y a quatre widgets. Trois d'entre eux affichent seulement, le widget « Jour exceptionnel » a des boutons.

1. Ajoutez un widget au tableau de bord de l'app Homey et choisissez **Rythme quotidien** parmi les apps.
2. Choisissez l'un des widgets. Pour « Événement » et « Tuile d'événement », choisissez l'événement dans les réglages du widget. Sans choix, ils affichent le premier événement des réglages de l'app.

Les images montrent des données d'exemple.

### Routines du jour

Tous les événements avec l'heure prévue, le compte à rebours et la fiabilité. Vous réglez l'ordre : par heure prévue ou comme dans les réglages de l'app.

<img src="bilder/fr/widget-overview.png" alt="Widget Routines du jour avec quatre événements" width="320">

### Événement

Un événement en grand, avec la fiabilité en % et la prévision pour chaque jour de la semaine. Pendant l'apprentissage, il montre la progression.

<img src="bilder/fr/widget-event.png" alt="Widget Événement : Arrivée à 17:20 avec la prévision de la semaine" width="320">

<img src="bilder/fr/widget-event-learning.png" alt="Widget Événement en phase d'apprentissage : 0 sur 3 jours" width="320">

### Tuile d'événement

Un événement en petit.

<img src="bilder/fr/widget-tile.png" alt="Deux tuiles d'événement : Arrivée et Lever" width="320">

### Jour exceptionnel

Montre si aujourd'hui est un jour normal ou exceptionnel, avec les jours inhabituels proposés. Les boutons permettent de marquer un jour et de l'annuler. Dans les réglages du widget, vous choisissez si les déclencheurs continuent un jour exceptionnel ou s'arrêtent pour le reste de la journée.

<img src="bilder/fr/widget-exception.png" alt="Widget Jour exceptionnel avec un jour proposé" width="320">

### Signification des affichages

| Affichage | Signification |
|---|---|
| **17:20**, « dans 2 h 42 min » | heure prévue aujourd'hui et temps restant. Une fois l'heure atteinte, il est indiqué « maintenant ». |
| Barre | Fiabilité. Jaune signifie : sous la fiabilité minimale, les déclencheurs ne se déclenchent alors pas. |
| coche verte avec une heure | déjà produit aujourd'hui, en dessous l'heure prévue et « demain … » |
| heure barrée | ne s'est pas produit aujourd'hui |
| ● **apprentissage**, « lundi : 1 sur 3 jours » | phase d'apprentissage : nombre d'occurrences nécessaires déjà atteint pour le jour actuel |
| « Première prévision au plus tôt le jeu 1/10 » | le premier jour possible avec une prévision si l'événement se produit chaque jour dès aujourd'hui |
| gris, « au repos aujourd'hui » | pause ou vacances, la raison figure en haut du widget. Pour « suspendu aujourd'hui », c'est indiqué directement à côté de l'événement. |
| « Chaque jour comme samedi depuis le 12/10 » ou « En pause depuis le … » | le mode en cours, en haut de « Routines du jour » (à partir de la version 2.1.0, [chapitre 9](#9-vacances-jours-libres-et-exceptions)) |
| « provisoire » | la prévision vient des jours ouvrés ou du week-end regroupés |
| gris, « Pas de prévision aujourd'hui (jour libre) · lun 17:00 » | le jour est désélectionné pour l'événement, suivi de la prochaine occurrence. Dans la semaine, il est indiqué « libre ». |
| « En attente du premier signalement » | aucun signalement n'est encore arrivé pour l'événement |

**Icônes :** porte pour l'arrivée, soleil pour le lever, lune pour le coucher, horloge pour vos propres événements. L'icône dépend du modèle avec lequel l'événement a été créé.

Les widgets se mettent à jour à chaque signalement et chaque minute. Les modes clair et sombre suivent le tableau de bord.

[↑ Sommaire](#sommaire)

## 12. Déménagement depuis l'ancienne app

Depuis la version 2.0, Rythme quotidien est une nouvelle app dans l'App Store. L'ancienne app s'appelle maintenant **« Rythme quotidien Legacy »** et a une icône grise. Elle continue de fonctionner jusqu'à ce que vous ayez basculé, mais n'est plus développée. L'ancienne et la nouvelle peuvent fonctionner en même temps.

**Ce que la nouvelle app reprend d'elle-même :** les événements avec tous leurs réglages, tout ce qui a été appris, les jours exceptionnels, les jours fériés et les pauses.

**Ce qui ne se fait pas automatiquement :** vous basculez les Flows et les widgets à la main, car Homey ne permet pas aux apps de les modifier.

### Comment déménager

1. **Mettre à jour l'ancienne app.** Il lui faut au moins la version 1.2.2, sinon elle ne peut pas transmettre ses données.
2. **Installer la nouvelle app** et ouvrir ses réglages. Si elle n'a pas encore d'événements, elle récupère tout de l'ancienne app au premier démarrage. La section **« Déménagement depuis l'ancienne app »** apparaît en haut avec la date de reprise.
3. **Basculer les Flows :** dans chaque Flow, remplacez les cartes de l'ancienne app par les cartes du même nom de la nouvelle, y compris les tags. Pour les anciennes cartes « … prévu dans … minutes » et « … ne s'est pas produit », utilisez la carte « … minutes avant / après l'heure prévue, seulement si pas encore produit ».
4. **Remplacer les widgets :** ajoutez les widgets de la nouvelle app au tableau de bord et supprimez les anciens.
5. **Récupérer le dernier état :** tant que vos Flows signalent encore à l'ancienne app, elle seule continue d'apprendre. Après avoir basculé, touchez une fois **Reprendre à nouveau**. Cela remplace tous les événements de la nouvelle app par ceux de l'ancienne. La nouvelle app garde un mode « À partir d'aujourd'hui, traiter les jours comme … » en cours, une pause sans fin et vos choix d'apprentissage (à partir de la version 2.1.0).
6. **Supprimer l'ancienne app.**

<img src="bilder/fr/move.png" alt="Section Déménagement depuis l'ancienne app dans les réglages de l'app" width="320">

> ⚠️ Si vous avez déjà créé vos propres événements dans la nouvelle app, elle ne reprend rien d'elle-même. Touchez alors **Reprendre les données**. Vos nouveaux événements sont remplacés.

### Si vous gardez l'ancienne app

L'ancienne app (version 1.2.3) apprend et calcule de la même façon, la plus grande partie de ce guide est donc aussi valable pour elle. Ceci n'existe que dans la nouvelle app :

- tout ce qui porte la mention « à partir de la version 2.1.0 » : les interrupteurs « Vacances » et « Jours libres à la maison », la pause sans fin, « À partir d'aujourd'hui, traiter les jours comme … » et les déclencheurs pour les vacances
- **Corrections de la 2.0.3 :** dans l'ancienne app, « Suspendre la prévision pour … aujourd'hui » peut aussi toucher le jour suivant pendant l'apprentissage ou lors d'un deuxième appel. Après une arrivée tardive, elle continue aussi d'afficher « Ne s'est pas produit aujourd'hui ».

[↑ Sommaire](#sommaire)

## 13. Questions fréquentes

Touchez une question pour voir la réponse.

<details>
<summary><b>Après quelques jours, il n'y a pas encore de prévision</b></summary>

Il faut 3 occurrences à l'app pour les jours ouvrés regroupés et environ 3 semaines pour chaque jour de la semaine. Vérifiez sous « Derniers signalements » si les signalements arrivent.

</details>

<details>
<summary><b>La carte indique « Aucun événement pour l'instant »</b></summary>

Ajoutez d'abord un événement dans les réglages de l'app.

</details>

<details>
<summary><b>Mon événement manque dans « Signaler l'état »</b></summary>

Il a été créé comme moment. Utilisez « Signaler … » ou créez un événement avec état marche/arrêt.

</details>

<details>
<summary><b>Une arrivée est détectée le matin alors que j'ai seulement déverrouillé la porte</b></summary>

La porte est verrouillée la nuit. Activez la période calme pour l'événement ([chapitre 5](#5-comment-lapp-apprend)).

</details>

<details>
<summary><b>Après le lever, le tag « heure prévue » indique déjà l'heure de demain</b></summary>

C'est voulu : les tags concernent la prochaine occurrence. Pour savoir si l'événement s'est déjà produit aujourd'hui, utilisez « … s'est produit aujourd'hui ».

</details>

<details>
<summary><b>« … avant l'heure prévue » ne se déclenche pas</b></summary>

- L'événement s'est déjà produit aujourd'hui, ou l'état était « marche » à ce moment. La carte se déclenche alors dès qu'il passe à « arrêt ».
- La fiabilité est sous la fiabilité minimale (statut « Trop incertain pour les déclencheurs »).
- Il y a une pause, des vacances ou un jour exceptionnel sans déclencheurs, l'événement est suspendu aujourd'hui, ou le jour est désélectionné sous « Prévision ces jours-là ». La section « Mode » montre ce qui s'applique (à partir de la version 2.1.0).

</details>

<details>
<summary><b>L'interrupteur « Vacances » est à l'arrêt alors que l'app a détecté des vacances</b></summary>

C'est voulu. L'interrupteur montre seulement une pause que vous avez démarrée vous-même. Vous voyez les vacances détectées dans le widget et dans les réglages de l'app, et « Vacances détectées automatiquement » permet de démarrer un Flow (à partir de la version 2.1.0).

</details>

<details>
<summary><b>Le widget « Événement » montre un autre événement que celui voulu</b></summary>

Choisissez l'événement dans les réglages du widget. Sans choix, il montre le premier événement des réglages de l'app.

</details>

<details>
<summary><b>Le widget indique « Événement introuvable »</b></summary>

L'événement a été supprimé. Choisissez-en un autre dans les réglages du widget.

</details>

<details>
<summary><b>La première prévision arrive plus tard qu'indiqué dans le widget</b></summary>

Le widget donne le premier jour possible si l'événement se produit chaque jour dès aujourd'hui. Les jours sans signalement, les pauses ou les vacances le repoussent.

</details>

<details>
<summary><b>J'ai renommé un événement, la carte montre encore l'ancien nom</b></summary>

La carte continue de fonctionner. Sélectionnez à nouveau l'événement pour que le nouveau nom apparaisse.

</details>

<details>
<summary><b>Un jour ne correspond pas du tout (valeur aberrante)</b></summary>

Il est marqué en jaune dans l'historique. Il décale à peine la médiane, mais baisse la fiabilité. Si ce jour était une exception, retirez-le avec « ne pas compter ».

</details>

<details>
<summary><b>Je veux aussi démarrer un Flow quand je pars</b></summary>

Utilisez le déclencheur « État de … signalé » et vérifiez dans le Flow le tag « État est marche ». « … détecté » ne se déclenche qu'à l'arrivée.

</details>

<details>
<summary><b>« Mettez d'abord à jour l'ancienne app vers la version 1.2.2 ou plus récente. »</b></summary>

L'ancienne app est trop ancienne pour le déménagement. Mettez-la à jour dans l'app Homey et rouvrez les réglages de la nouvelle app.

</details>

<details>
<summary><b>« L'ancienne app ne répond pas. Est-elle en marche ? »</b></summary>

L'ancienne app est installée, mais arrêtée ou en cours de démarrage. Démarrez-la et touchez « Reprendre les données ».

</details>

<details>
<summary><b>« L'ancienne app n'a aucun événement, il n'y a rien à reprendre. »</b></summary>

Aucun événement n'a été créé dans l'ancienne app. Ajoutez vos événements directement dans la nouvelle app ([chapitre 3](#3-ajouter-un-événement)).

</details>

<details>
<summary><b>Que se passe-t-il au changement d'heure ?</b></summary>

Rien de particulier. L'app calcule en heure locale, 17:00 reste 17:00.

</details>

<details>
<summary><b>Quelles données l'app enregistre-t-elle ?</b></summary>

Les heures de vos signalements des 90 derniers jours et vos exceptions, localement sur Homey. L'app n'envoie rien dans un cloud.

</details>

### Obtenir de l'aide

Posez votre question sur le forum Homey : [allemand](https://community.homey.app/t/161783) ou [anglais](https://community.homey.app/t/161782).

En cas d'erreur, un rapport de diagnostic est utile :

1. Tout en bas des réglages de l'app, activez **Activer le journal** et attendez que l'erreur se reproduise.
2. Dans l'app Homey, ouvrez **Plus → Apps → Rythme quotidien** et envoyez un **rapport de diagnostic**.
3. Publiez sur le forum l'identifiant de journal affiché.

[↑ Sommaire](#sommaire)

## 14. Nouveautés des dernières versions

- **2.1.0** (version de test) : vacances et jours libres sans Flow quotidien, avec une pause sans fin, « À partir d'aujourd'hui, traiter les jours comme … » et les interrupteurs « Vacances » et « Jours libres à la maison ». Nouveaux déclencheurs « Vacances détectées automatiquement » et « Vacances terminées ». Les réglages et le widget montrent le mode et depuis quand il s'applique ([chapitre 9](#9-vacances-jours-libres-et-exceptions)).
- **2.0.3 :** « Suspendre la prévision pour … aujourd'hui » touche toujours le bon jour. « Reprendre les données » n'efface plus vos événements si l'ancienne app n'en a pas. Après une arrivée tardive, le statut est à nouveau correct.
- **2.0.1 :** « Mettre toutes les prévisions en pause pendant … jours » accepte plus de 60 jours.
- **2.0.0 :** Nouvelle app dans l'App Store avec déménagement depuis l'ancienne ([chapitre 12](#12-déménagement-depuis-lancienne-app)).

[↑ Sommaire](#sommaire)

[‹ Tous les guides](../README.fr.md)
