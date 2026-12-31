<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Tous les guides](../README.fr.md)

# Signe de vie pour Homey – Guide d'utilisation

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Des mains remplacent la batterie d'un contact de fenêtre" width="500">

**Version 0.6.2** · État décembre 2026 · [App dans le Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Questions sur le forum](https://community.homey.app/t/164267)

**Signe de vie** vous prévient quand un appareil devient silencieux, n'est plus joignable ou que sa batterie se vide. Un contact de fenêtre dont la batterie est vide ne dit pas au revoir, il se tait tout simplement. L'app apprend pour chaque appareil combien de temps il reste silencieux au quotidien et ne se manifeste que si cela dure inhabituellement longtemps.

L'app ne fait que lire. Elle ne commande rien, ne modifie aucun réglage de vos appareils et n'ajoute elle-même aucun appareil. Toutes les données restent sur votre Homey.

> ℹ️ La version de l'App Store est la 0.5.1. Le mode vacances et tout ce qui est indiqué à partir de la 0.5.2 au [chapitre 14](#14-nouveautés-des-dernières-versions) se trouvent déjà dans la [version de test](https://homey.app/a/com.andresensoft.signoflife/test/) et arriveront plus tard dans le store.

## Sommaire

1. [Conditions requises](#1-conditions-requises)
2. [Installation](#2-installation)
3. [Premiers pas](#3-premiers-pas)
4. [Ce qui est signalé](#4-ce-qui-est-signalé)
5. [Messages](#5-messages)
6. [Aperçu et appareils](#6-aperçu-et-appareils)
7. [Batteries](#7-batteries)
8. [Mode vacances](#8-mode-vacances)
9. [Journal](#9-journal)
10. [Cartes Flow](#10-cartes-flow)
11. [Widgets pour le tableau de bord](#11-widgets-pour-le-tableau-de-bord)
12. [Tous les réglages](#12-tous-les-réglages)
13. [Questions fréquentes et erreurs](#13-questions-fréquentes-et-erreurs)
14. [Nouveautés des dernières versions](#14-nouveautés-des-dernières-versions)

**Aide rapide :** [Aucun push n'arrive](#push-sur-le-téléphone) · [Fausse alerte pour un appareil](#13-questions-fréquentes-et-erreurs) · [Que faire avant les vacances ?](#8-mode-vacances) · [Indiquer le type de batterie](#7-batteries)

Touchez les images pour les agrandir.

## 1. Conditions requises

- **Homey Pro** avec la version 12.4.5 de Homey ou plus récente.
- Internet uniquement pour les propositions de types de batterie ([chapitre 7](#7-batteries)).

[↑ Sommaire](#sommaire)

## 2. Installation

1. Ouvrez la page dans le Homey App Store : https://homey.app/a/com.andresensoft.signoflife/
2. Touchez **Installer** et choisissez votre Homey.

Vous reconnaissez l'app à ce symbole :

<img src="bilder/icon-app.png" alt="Icône de l'app Signe de vie : une maison avec une ligne de pouls" width="72">

Homey demande l'autorisation d'accéder à tous les appareils. Sans elle, l'app ne peut pas voir quand un appareil s'est manifesté pour la dernière fois.

L'app existe en allemand, anglais, néerlandais, français, italien, espagnol, suédois, norvégien et danois. Elle utilise la langue de votre Homey.

[↑ Sommaire](#sommaire)

## 3. Premiers pas

Tout se règle sur la page des réglages : **Plus → Apps → Signe de vie → Réglages**.

1. **Choisir des appareils :** Dans l'aperçu, touchez **Choisir des appareils** et cochez les appareils. **Tous** prend une pièce entière. L'enregistrement est immédiat.
2. **Envoyer un message de test :** L'aperçu pose la question « Les messages arrivent-ils sur votre téléphone ? ». Touchez **Envoyer un message de test**, puis répondez par **L'un des deux**, **Les deux** ou **Aucun** ([chapitre 5](#5-messages)).
3. **Attendre deux semaines :** Pendant la phase d'apprentissage, « ne se manifeste plus » peut être une fausse alerte. L'app vous le signale par un cadre jaune.

<img src="bilder/fr/auswaehlen.png" alt="Choisir des appareils : liste par pièce avec cases à cocher" width="320">

> 💡 **Bien adaptés** sont les appareils à batterie et ceux qui deviennent parfois silencieux. Les appareils que vous ajoutez plus tard à Homey sont inclus automatiquement s'ils ont une batterie. Vous pouvez le modifier sous **Réglages → Choix des appareils**.

[↑ Sommaire](#sommaire)

## 4. Ce qui est signalé

| Cas | Signification |
|---|---|
| **Ne se manifeste plus** | L'appareil n'a rien envoyé depuis plus longtemps que d'habitude. |
| **Injoignable** | Homey ou l'app de l'appareil le signale comme injoignable, et ce depuis plus de 30 minutes. |
| **Batterie faible** | Le niveau est inférieur à 20 %. Le message ne se termine que 10 points au-dessus du seuil. |
| **Batterie probablement vide** | L'appareil ne se manifeste plus ou est injoignable, et la batterie était déjà faible (30 % ou moins). Remplacez donc d'abord la batterie. |
| **Problème résolu** | L'appareil fonctionne à nouveau. |
| **Batterie remplacée** | Le niveau a augmenté d'au moins 30 points et s'est maintenu 3 heures, ou vous avez enregistré le remplacement (compte tout de suite). Les deux ensemble ne donnent qu'un seul message. |

### Comment l'app apprend

- La limite est la **plus longue pause des 30 derniers jours multipliée par 2**. Exemple : si un capteur est resté silencieux 5 heures au plus, l'app le signale après 10 heures.
- **Une seule pause inhabituellement longue** compte au plus deux fois la deuxième plus longue. Elle ne compte entièrement que si elle se reproduit.
- **Les capteurs qui se manifestent régulièrement** apprennent pendant 7 jours. D'ici là, l'app les signale après 24 heures de silence. La limite apprise se situe entre 1 heure et 7 jours.
- **Les appareils qui ne se manifestent qu'à l'usage** (lampes, prises, boutons, stores, caméras, contacts de fenêtre et de porte, simples détecteurs de mouvement) apprennent pendant 14 jours. D'ici là, l'app les signale au plus tôt après 7 jours, comptés à partir du début de la surveillance. La limite apprise se situe entre 2 et 30 jours. Si un tel appareil se manifeste régulièrement, p. ex. une prise avec une mesure par minute, une limite à partir de 12 heures suffit.
- **Les détecteurs de fumée, d'eau et de gaz** et les autres détecteurs sans valeurs mesurées apprennent pendant 7 jours. D'ici là, 7 jours à partir du début de la surveillance s'appliquent aussi à eux. La limite apprise est de 30 jours au plus.
- **L'app n'apprend pas les pannes comme une pause normale :** une batterie vide, un appareil injoignable ou en pause, et le temps pendant lequel Homey ou l'app était arrêté. Si Homey a été arrêté plus longtemps, l'app ne signale donc pas aussitôt tous les appareils comme silencieux. À l'inverse, une brève coupure après un redémarrage ne compte pas comme signe de vie.
- Si l'historique de Homey (Insights) contient déjà des valeurs couvrant au moins 7 jours, l'app s'en sert comme repère jusqu'à la fin de la phase d'apprentissage, multiplié par 3 par prudence.
- **Appareils identiques :** Si vous avez déjà des appareils identiques appris, un nouveau reprend d'eux sa première limite.
- **Détecter les vacances :** Si personne n'est à la maison pendant plus de 24 heures, ce temps n'est pas compté pour les appareils qui ne se manifestent qu'à l'usage. Les messages à leur sujet attendent votre retour. Il faut pour cela que la présence des personnes soit configurée dans Homey. Sans présence, utilisez le **mode vacances** ([chapitre 8](#8-mode-vacances)).
- **Zigbee :** Ici, « vu pour la dernière fois » dans le réseau Zigbee compte aussi comme signe de vie.
- Certains appareils n'envoient jamais de valeurs à Homey, p. ex. certains détecteurs de fumée via un cloud. Ils affichent « sans valeurs », et l'app vérifie seulement s'ils sont joignables.

### Pannes communes

Quand un fusible, un routeur ou le cloud d'un fabricant tombe en panne, plusieurs appareils deviennent silencieux d'un coup. L'app le reconnaît d'elle-même, il n'y a rien à régler.

- **Signalé plus tôt :** Si au moins trois appareils qui se manifestent d'habitude régulièrement deviennent silencieux en même temps et appartiennent à la même app ou à la même pièce, le message arrive après environ 2 heures, et pas seulement à la limite de chaque appareil.
- **Un message au lieu de plusieurs,** avec tous les noms et la cause probable.
- **Non appris :** La durée de la panne ne compte pas comme une pause normale.
- **Regroupés aussi dans d'autres cas :** le même cas sur plusieurs appareils à peu près au même moment, les rappels, les messages après les heures de calme et « Problème résolu ». Pour « Problème résolu », l'app attend jusqu'à 10 minutes les autres appareils.

**Voici à quoi ressemble un message commun :**

> 🔕 4 appareils ne se manifestent plus  
> Prise établi, Prise chargeur, Prise lumière, Prise pompe  
> Probablement une cause commune : Garage · Shelly. Silencieux depuis 2 h.

[↑ Sommaire](#sommaire)

## 5. Messages

Dans l'onglet **Messages**, cochez pour chaque cas les voies à utiliser.

<img src="bilder/fr/meldungen.png" alt="Onglet Messages : tableau avec cases par cas et par voie" width="320">

- **Chronologie** : entrée dans la chronologie de Homey, avec push si vous le souhaitez. *Par défaut : activé, sauf pour « Problème résolu ».*
- **Flow** : démarre vos Flows avec les cartes de l'app. *Par défaut : activé.*
- **Synthèse** : le cas est compté dans la synthèse. *Par défaut : coché, la synthèse elle-même est désactivée.*
- **Rappel** : le cas est signalé à plusieurs reprises. *Par défaut : coché, le rappel lui-même est désactivé.*

### Push sur le téléphone

Homey ne permet pas aux apps d'envoyer elles-mêmes des notifications push. Il y a deux voies.

> ⚠️ **Important :** N'utilisez qu'**une** seule voie par cas, sinon le message arrive deux fois.

**Voie A : chronologie avec push (sans Flow)**

1. Dans le tableau, cochez la colonne **« Chron. »** pour les cas souhaités.
2. Dans l'app Homey, activez **Plus → Réglages → Chronologie → Signe de vie → Notification push**. Chaque utilisateur décide pour lui-même.

**Voie B : Flow (destinataires au choix)**

1. Dans le tableau, cochez la colonne **« Flow »** pour les cas souhaités.
2. Créez un Flow : **Quand** Signe de vie *Un message push est prêt*, **Alors** Homey *Envoyer une notification push*.
3. Choisissez les destinataires et insérez comme texte uniquement le tag **Texte**. Il indique déjà l'appareil, le type et la pièce.

Un seul Flow suffit pour tous les cas. Touchez ensuite **Envoyer un message de test**. L'app envoie un message par la chronologie et un par le Flow, puis demande ce qui est arrivé :

<p>
<img src="bilder/fr/test-1.png" alt="Avis avec le bouton Envoyer un message de test" width="320">
<img src="bilder/fr/test-2.png" alt="Question après le test : L'un des deux, Les deux ou Aucun" width="320">
</p>

### Synthèse, rappel et heures de calme

Les trois sont désactivés par défaut. Touchez la ligne pour les régler.

- **Synthèse :** chaque jour ou chaque semaine, un message avec tous les problèmes ouverts et une **liste de courses pour les batteries**. Elle n'arrive que s'il y a quelque chose à faire. **Créer maintenant** l'envoie tout de suite.
- **Rappel :** répète un message tant que le problème existe, p. ex. tous les 3 jours et 5 fois au plus. Les problèmes acquittés et les appareils en pause ne sont pas répétés.
- **Heures de calme :** Le push et la chronologie attendent la fin, p. ex. de 22:00 à 7:00. Ensuite arrive un message par cas avec tous les appareils. Si un problème a disparu entre-temps, rien n'est envoyé. Les messages comme « Problème résolu » sont supprimés pendant ce temps. Vos autres Flows démarrent toujours immédiatement.

Si le mode vacances est activé, la synthèse le mentionne aussi, avec les appareils dont le silence n'est pas vérifié.

[↑ Sommaire](#sommaire)

## 6. Aperçu et appareils

<p>
<img src="bilder/fr/uebersicht.png" alt="Onglet Aperçu : problèmes ouverts, statistiques et batteries" width="320">
<img src="bilder/fr/geraete.png" alt="Onglet Appareils : appareils surveillés par pièce" width="320">
</p>

L'**aperçu** montre en haut ce qui demande votre attention. En dessous se trouvent les statistiques et les batteries : problèmes, durée moyenne jusqu'à la résolution, « Fauteurs de troubles » et les batteries nécessaires pour les 30 prochains jours. **Vérifier maintenant** lance une vérification tout de suite.

Dans l'onglet **Appareils**, vous cherchez, filtrez, triez et groupez les appareils surveillés, p. ex. par pièce ou par niveau de batterie. Les indications à droite signifient : **Silencieux** (ne se manifeste plus), **Hors ligne** (injoignable), **Vide ?** (batterie probablement vide), un pourcentage (niveau de batterie).

### Page d'un appareil

<img src="bilder/fr/geraet.png" alt="Page d'un appareil avec signe de vie, batterie et commandes" width="320">

- **Signe de vie :** quand l'appareil s'est manifesté pour la dernière fois, quelle part du temps autorisé est écoulée, jusqu'à quand il doit se manifester et pourquoi.
- **Batterie :** niveau, historique, type et prévision de sa durée restante.
- **Commandes :**
    - **Acquitter :** Vous êtes au courant. Il n'y a plus de rappel pour ce problème et il n'apparaît plus dans la synthèse. Dans l'app, il reste visible jusqu'à sa résolution.
    - **Pause :** pour 1 jour, 1 semaine, 1 mois ou 3 mois, p. ex. si l'appareil est éteint volontairement.
    - **Batterie remplacée :** si l'app n'a pas remarqué elle-même le remplacement.
    - **Surveiller :** active ou désactive la surveillance.
- **Valeurs propres pour cet appareil :** limite propre pour « ne se manifeste plus », seuil de batterie propre, comportement en vacances et plus encore. Un champ vide reprend la valeur générale.

[↑ Sommaire](#sommaire)

## 7. Batteries

- **Niveau :** vient de l'appareil. Certains appareils n'envoient pas de pourcentage, mais seulement une alarme. Dans ce cas, c'est l'alarme qui compte.
- **Prévision :** Au début de la surveillance, l'app lit l'historique de la batterie dans Homey Insights (jusqu'à 6 mois). S'il manque, il lui faut environ deux semaines.
- **Remplacement :** Si le niveau remonte d'un coup, l'app attend 3 heures. La batterie n'est considérée comme remplacée que si le niveau reste élevé. Une brève baisse, p. ex. due au froid, n'est donc pas un remplacement.
- **Type :** Presque aucun appareil n'indique lui-même son type de batterie. L'app utilise dans cet ordre : votre valeur pour l'appareil, votre valeur pour le modèle, une correspondance dans la liste communautaire **Battery Notes** (chargée chaque semaine) et l'indication de l'app de l'appareil.
- **Définir le type :** **Réglages → Types de batterie**. Une entrée s'applique à tous les appareils identiques. Le type figure ensuite dans les messages et sur la liste de courses.
- **Apps qui regroupent beaucoup d'appareils différents** (p. ex. Zigbee2MQTT) : L'app les distingue par modèle. Si l'app de l'appareil n'indique pas de modèle, une entrée s'applique à tous les appareils du même genre, p. ex. à tous ses contacts de fenêtre. Sur la page d'un appareil, **Pour tous les appareils identiques** est alors d'abord désactivé.
- **Les batteries domestiques, voitures, aspirateurs robots et appareils similaires** sont rechargés en permanence. Pour eux, l'app ne signale ni « Batterie faible » ni « Batterie remplacée ». Si vous souhaitez quand même être averti, saisissez sur la page de l'appareil, sous **Valeurs propres**, une valeur pour « Batterie faible sous ».

[↑ Sommaire](#sommaire)

## 8. Mode vacances

Pendant vos vacances, les boutons, les contacts de fenêtre et de porte ou les détecteurs de mouvement restent souvent silencieux pendant des semaines, car personne ne les utilise. Le mode vacances évite les faux messages à leur sujet. Il existe à partir de la version 0.6.0.

<img src="bilder/fr/urlaub.png" alt="Mode vacances dans les réglages avec interrupteur et appareil de commande" width="360">

- **Appareils qui ne se manifestent qu'à l'usage** (p. ex. boutons, contacts de fenêtre et de porte, simples détecteurs de mouvement, lampes) : « Ne se manifeste plus » est suspendu.
- **Appareils qui se manifestent régulièrement** (p. ex. thermostats, capteurs de température) ainsi que les détecteurs de fumée, d'eau et de gaz : restent entièrement surveillés.
- **« Batterie faible » et « Injoignable »** : restent actifs pour tous les appareils.
- **« Batterie probablement vide »** : n'arrive pour les appareils exemptés que s'ils sont injoignables.

### Activer et désactiver

Il y a trois voies. C'est la dernière commande qui compte.

- **À la main :** **Réglages → Mode vacances**.
- **Avec un Flow :** carte Alors *Mode vacances : activer* ou *désactiver*.
- **Avec un appareil, sans Flow :** Sous **Appareil qui commande le mode vacances**, choisissez par exemple votre interrupteur virtuel de vacances. Quand vous l'allumez, le mode vacances démarre, quand vous l'éteignez, il se termine. L'app ne fait que lire l'interrupteur et ne le change jamais.

À l'activation et à la désactivation, l'app écrit une entrée dans la chronologie, même pendant les heures de calme. L'aperçu, la synthèse et le widget **État de Signe de vie** montrent depuis quand le mode est actif et quels appareils sont exemptés.

### Après les vacances

- Pour les appareils exemptés, le temps repart de zéro. Ils ne sont donc pas aussitôt considérés comme silencieux.
- L'app n'apprend rien à leur sujet pendant les vacances. Ce qu'elle a appris avant est conservé.
- Si un appareil était déjà signalé comme silencieux avant les vacances, le problème reste ouvert jusqu'à ce qu'il se manifeste à nouveau.

### Régler par appareil

Sur la page d'un appareil, sous **Valeurs propres**, se trouve **Continuer la surveillance en vacances** : *automatique*, *oui* ou *non*. Entre parenthèses, vous voyez ce que donne le mode automatique pour cet appareil. Choisissez *oui* par exemple pour un détecteur de mouvement devant lequel quelqu'un passe même pendant vos vacances. Ce choix vaut aussi pour « Détecter les vacances ».

> ℹ️ **Différence avec « Détecter les vacances » :** Cette fonction agit d'elle-même grâce à la présence dans Homey et n'intervient qu'après 24 heures. Vous activez vous-même le mode vacances et il s'applique tout de suite. Les deux fonctionnent ensemble.

[↑ Sommaire](#sommaire)

## 9. Journal

<img src="bilder/fr/verlauf.png" alt="Onglet Journal : liste de messages avec heure et lettres" width="320">

Le **journal** est une liste de messages comme dans une installation industrielle. Chaque entrée porte une lettre :

| Signe | Signification |
|---|---|
| **A** | arrive : un problème a été détecté. « actif » signifie qu'il existe encore. |
| **D** | disparaît : le problème n'est plus là, avec sa durée. |
| **Q** | acquitté |
| **M** | message envoyé, retenu (heures de calme) ou échoué |
| **O** | opération : mis en pause, repris, « Batterie remplacée » ou mode vacances activé et désactivé |
| **I** | info : brève coupure ou longue absence, non signalée. Les coupures de nombreux appareils, p. ex. après un redémarrage, figurent dans une seule entrée. |

Les entrées sont conservées 30 jours, 500 au plus.

[↑ Sommaire](#sommaire)

## 10. Cartes Flow

**Quand …**

- Problème détecté : [Cause] pour [Appareil]
- Problème résolu : [Cause] pour [Appareil]
- Batterie remplacée pour [Appareil]
- La batterie de [Appareil] sera vide dans [Nombre] jours ou moins
- La synthèse est prête
- Un message push est prêt

**Et …**

- [Appareil] a un problème : [Cause]
- Au moins [Nombre] appareils ont un problème : [Cause]
- La surveillance de [Appareil] est en pause
- Le mode vacances est activé

**Alors …**

- Acquitter le problème de [Appareil]
- Enregistrer le remplacement de batterie pour [Appareil]
- Créer la synthèse maintenant
- Mettre [Appareil] en pause pendant [Nombre] jours
- Reprendre la surveillance de [Appareil]
- Vérifier les appareils maintenant
- Mode vacances : [activer/désactiver]

Comme appareil, vous pouvez aussi choisir dans les cartes Quand **N'importe quel appareil surveillé**. Les cartes fournissent des tags comme l'appareil, la pièce, le problème, le niveau de batterie et le type de batterie.

« La batterie de [Appareil] sera vide dans [Nombre] jours ou moins » ne démarre qu'une fois par batterie, même si la prévision varie.

Si plusieurs appareils tombent en panne ensemble, « Problème détecté » et « Problème résolu » démarrent pour chaque appareil. « Un message push est prêt » démarre une fois par message. « Batterie remplacée » démarre dès que le remplacement est certain, donc après 3 heures ou tout de suite après votre saisie.

> ⚠️ **Important :** « Problème détecté », « Problème résolu », « Batterie remplacée » et « Un message push est prêt » ne démarrent que pour les cas où **Flow** est coché sous **Messages**. « La synthèse est prête » a besoin du réglage **Déclencher le Flow** dans la synthèse.

**Exemple « Capteur de fuite d'eau » :** Quand *Problème détecté : n'importe quel problème pour Capteur d'eau cave* → Alors haut-parleur : *« Le capteur d'eau de la cave a besoin d'aide »*.

**Exemple « Courses » :** Quand *La synthèse est prête* → Alors une note ou un e-mail avec le tag *Liste de courses*.

**Exemple « Travaux » :** Quand un interrupteur est allumé → Alors *Mettre Détecteur couloir en pause pendant 14 jours*.

**Exemple « Prévenir les voisins pendant les vacances » :** Quand *Problème détecté : n'importe quel problème pour Capteur d'eau cave*, Et *Le mode vacances est activé* → Alors un e-mail aux voisins.

[↑ Sommaire](#sommaire)

## 11. Widgets pour le tableau de bord

Il y a cinq widgets. Il n'y a rien à régler. Les images montrent des données d'exemple.

**Appareils avec un problème** : tous les problèmes ouverts avec leur cause et la pièce.

<img src="bilder/fr/widget-problems.png" alt="Widget Appareils avec un problème" width="320">

**État de Signe de vie** : nombre de problèmes, en ordre, en pause, acquittés, ainsi que le mode vacances tant qu'il est activé.

<img src="bilder/fr/widget-status.png" alt="Widget État de Signe de vie" width="320">

**Batteries bientôt vides** : appareils selon la prévision, les plus urgents d'abord.

<img src="bilder/fr/widget-forecast.png" alt="Widget Batteries bientôt vides" width="320">

**Dernier signal** : depuis combien de temps les appareils sont silencieux et quelle part de la limite est écoulée.

<img src="bilder/fr/widget-silence.png" alt="Widget Dernier signal" width="320">

**Pièces** : pour chaque pièce, si tout est en ordre.

<img src="bilder/fr/widget-rooms.png" alt="Widget Pièces" width="320">

[↑ Sommaire](#sommaire)

## 12. Tous les réglages

La valeur par défaut est indiquée après les deux-points.

### Nouveaux appareils

- **Surveiller automatiquement les nouveaux appareils :** activé. Appareils que vous ajoutez plus tard à Homey.
- **Uniquement les appareils à batterie :** activé. S'applique aux appareils inclus automatiquement.
- **Surveiller automatiquement les nouveaux appareils des pièces choisies :** désactivé. Seulement les pièces que vous avez activées en entier.

### Détection

- **Par défaut : silencieux après :** 24 heures. S'applique aux capteurs avec valeurs mesurées jusqu'à ce qu'ils soient appris.
- **Apprendre l'intervalle habituel :** activé. Limite propre à chaque appareil.
- **Batterie faible sous :** 20 %. Seuil d'avertissement.
- **Injoignable compte après :** 30 minutes. Évite les messages lors de brèves coupures.

### Vacances

- **Détecter les vacances :** activé. Voir [chapitre 4](#4-ce-qui-est-signalé).
- **Mode vacances :** désactivé. Voir [chapitre 8](#8-mode-vacances).
- **Appareil qui commande le mode vacances :** aucun. Un appareil avec marche/arrêt, p. ex. un interrupteur virtuel.

### Avancé

- **Facteur de la limite apprise :** 2. Plus grand = plus tard, mais moins de fausses alertes.
- **Limite apprise au moins / au plus :** 1 heure / 7 jours. Pour les capteurs. Le maximum s'applique aussi aux lampes, boutons et appareils similaires jusqu'à ce qu'ils soient appris.
- **Phase d'apprentissage des capteurs :** 7 jours. Les appareils qui ne se manifestent qu'à l'usage apprennent toujours pendant 14 jours.
- **Silencieux et batterie sous :** 30 %. À partir de là, l'app indique « Batterie probablement vide ».
- **Une absence est longue à partir de :** 24 heures. Pour « Détecter les vacances ».
- **Attente après le démarrage :** 5 minutes. Aucun message pendant le démarrage de Homey.
- **Écrire le journal :** désactivé. Uniquement pour le dépannage.

<details>
<summary>Afficher l'image de la page des réglages</summary>

<img src="bilder/fr/einstellungen.png" alt="Onglet Réglages avec choix des appareils, détection et mode vacances" width="320">

</details>

Le bouton rond **« ? »** en haut à droite ouvre l'**Aide** avec toutes les explications à déplier.

[↑ Sommaire](#sommaire)

## 13. Questions fréquentes et erreurs

Touchez une question pour voir la réponse.

<details>
<summary><b>Aucun push n'arrive</b></summary>

Sous **Messages → Push sur le téléphone**, configurez l'une des deux voies et envoyez un message de test ([chapitre 5](#5-messages)).

</details>

<details>
<summary><b>Les messages arrivent deux fois</b></summary>

Pour ce cas, la chronologie avec push et Flow sont tous deux cochés. Retirez l'une des deux coches.

</details>

<details>
<summary><b>« Signe de vie » manque dans les réglages de la chronologie de Homey</b></summary>

Il n'apparaît qu'après le premier message. Touchez une fois **Envoyer un message de test**.

</details>

<details>
<summary><b>Un appareil est indiqué « ne se manifeste plus » mais fonctionne</b></summary>

Il change rarement. Sur la page de l'appareil, sous **Valeurs propres**, saisissez une durée plus longue ou mettez-le en pause.

</details>

<details>
<summary><b>En vacances, les boutons ou contacts de fenêtre sont considérés comme silencieux</b></summary>

Activez le **mode vacances** ([chapitre 8](#8-mode-vacances)).

</details>

<details>
<summary><b>Un appareil est signalé comme silencieux malgré le mode vacances</b></summary>

Il se manifeste d'habitude régulièrement, il reste donc surveillé. Sur la page de l'appareil, sous **Valeurs propres**, choisissez *non* pour **Continuer la surveillance en vacances**.

</details>

<details>
<summary><b>Message avec « Apprentissage de cet appareil jusqu'au …, fausse alerte possible »</b></summary>

L'appareil est nouveau. La limite devient plus précise dans les prochains jours.

</details>

<details>
<summary><b>Un appareil n'affiche pas de pourcentage</b></summary>

Il n'envoie qu'une alarme de batterie. Dans ce cas, elle seule compte.

</details>

<details>
<summary><b>Une batterie domestique ou un aspirateur robot vide n'est pas signalé</b></summary>

C'est voulu, car ces appareils sont rechargés en permanence. Avec une valeur propre pour l'appareil, l'app les signale quand même ([chapitre 7](#7-batteries)).

</details>

<details>
<summary><b>« Batterie remplacée » n'arrive pas tout de suite</b></summary>

L'app attend 3 heures pour voir si le nouveau niveau se maintient. Sur la page de l'appareil, vous pouvez aussi enregistrer le remplacement tout de suite.

</details>

<details>
<summary><b>Aucune prévision</b></summary>

Il n'y a pas encore assez d'historique, ou l'appareil n'indique le niveau que par paliers grossiers.

</details>

<details>
<summary><b>La liste de courses affiche « type inconnu »</b></summary>

Sous **Réglages → Types de batterie**, définissez le type pour le modèle.

</details>

<details>
<summary><b>Rien n'arrive juste après un redémarrage</b></summary>

Pendant les 5 premières minutes, l'app ne signale aucun nouveau problème.

</details>

<details>
<summary><b>Un Flow avec « Problème détecté » ne démarre pas</b></summary>

Sous **Messages**, cochez **Flow** pour ce cas et vérifiez que l'appareil est surveillé.

</details>

<details>
<summary><b><i>Signe de vie démarre encore …</i></b></summary>

Attendez quelques minutes et réessayez.

</details>

**En cas de problème :** sous **Réglages → Avancé**, activez le journal (il contient des noms d'appareils), reproduisez le problème et envoyez un **rapport de diagnostic** depuis la page de l'app. Vos questions et retours sont les bienvenus sur le forum Homey : https://community.homey.app/t/164267

[↑ Sommaire](#sommaire)

## 14. Nouveautés des dernières versions

- **0.6.2 :** Le plantage de la 0.6.1 une dizaine de minutes après le démarrage est corrigé.
- **0.6.1 :** L'app utilise moins de mémoire. L'utilisation et les messages restent identiques.
- **0.6.0 :** Le [mode vacances](#8-mode-vacances) est nouveau. Les appareils d'apps comme Zigbee2MQTT sont distingués par modèle.
- **0.5.3 :** Si plusieurs appareils tombent en panne ensemble, un seul message arrive au lieu de plusieurs. Un redémarrage de Homey ne compte plus comme signe de vie.
- **0.5.2 :** Les pannes ne sont plus apprises comme une pause normale.

[↑ Sommaire](#sommaire)

[‹ Tous les guides](../README.fr.md)
