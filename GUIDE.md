# DataFlow : guide d'utilisation

Pour la version 1.1.2, sur Windows 10 et 11

DataFlow rassemble dans une seule fenêtre les sites, la presse, les publications officielles et les newsletters que vous suivez. Vous choisissez les sources, et les articles s'affichent du plus récent au plus ancien.

## Sommaire

- [Démarrer en 5 minutes](#démarrer-en-5-minutes)
- [Découvrir la fenêtre](#découvrir-la-fenêtre)
- [Ajouter et gérer vos sources](#ajouter-et-gérer-vos-sources)
- [Lire et trier vos articles](#lire-et-trier-vos-articles)
- [Créer des briefings](#créer-des-briefings)
- [Recevoir vos newsletters et lire vos abonnements](#recevoir-vos-newsletters-et-lire-vos-abonnements)
- [Partager et sauvegarder](#partager-et-sauvegarder)
- [Mettre à jour et entretenir DataFlow](#mettre-à-jour-et-entretenir-dataflow)
- [Vos données](#vos-données)
- [Résoudre les problèmes fréquents](#résoudre-les-problèmes-fréquents)
- [Donner votre avis](#donner-votre-avis)

## Démarrer en 5 minutes

1. Ouvrez la [page de téléchargement](https://github.com/Fabriiice/DataFlow-releases/releases/latest) et cliquez sur `Setup_DataFlow.exe`.
2. Lancez le fichier et suivez les étapes. Aucun compte n'est demandé.
3. Au premier lancement, cliquez sur **Choisir un profil de veille**.
4. Choisissez un thème, puis cliquez sur **Installer ce profil**.
5. Attendez la fin de la jauge en bas de la fenêtre. La première lecture peut prendre une à deux minutes.
6. Cliquez sur un article dans la liste du milieu pour le lire à droite.

![L'onglet Profils prêts à l'emploi, avec un bouton d'installation par thème](images/profils.png)

**Si Windows affiche un avertissement :** l'application n'est pas encore signée, donc Windows ne reconnaît pas son éditeur. Vérifiez que le fichier vient bien de la page ci-dessus, puis cliquez sur **Informations complémentaires** et **Exécuter quand même**.

## Découvrir la fenêtre

La fenêtre se lit de gauche à droite : vous choisissez une vue, puis un article, puis vous lisez.

![La fenêtre de DataFlow : navigation à gauche, liste des articles au milieu, lecture à droite](images/fenetre.png)

- **À gauche, la navigation :** les vues (Tous les flux, Non lus, Favoris, Newsletters, Corbeille), vos dossiers et vos sources. Les pastilles indiquent le nombre d'articles non lus.
- **Au milieu, la liste :** les articles de la vue choisie, avec la recherche et les boutons **Briefing** et **PDF** en haut. La liste affiche les 200 articles les plus récents de la vue.
- **À droite, la lecture :** l'article ouvert, ou les réglages.

### Actualiser les sources

Le bouton **Actualiser** relit toutes vos sources. DataFlow le fait aussi tout seul toutes les 30 minutes, tant que l'application est ouverte. La jauge du bas indique l'avancement, les nouveaux articles et les sources en erreur. Vous pouvez continuer à lire pendant ce temps.

### Adapter l'affichage

- **Thème :** le bouton à côté d'**Actualiser** passe du thème de Windows au thème clair, puis au thème sombre.
- **Taille du texte :** **A-**, **100%** et **A+** règlent toute l'application. Les boutons **A-** et **A+** au-dessus d'un article ne règlent que son texte.
- **Langue :** le menu 🌐, en bas de la colonne de gauche, propose 24 langues. Par défaut, DataFlow suit la langue de Windows. Les articles et les noms de sources restent dans leur langue d'origine.
- **Largeur des colonnes :** faites glisser la séparation entre deux colonnes. Un double-clic, ou le bouton **⇔**, rétablit la largeur d'origine.

## Ajouter et gérer vos sources

Tout se passe dans **Sources et paramètres**, en bas de la colonne de gauche.

### Installer un profil prêt à l'emploi

Un profil ajoute d'un coup une sélection de sources sur un thème, déjà rangées en dossiers. Il en existe six : Défense & armement, Cybersécurité, Jeux vidéo, Tech & IA, Actualité française et Finance. Vous pouvez en installer plusieurs, puis retirer les sources qui ne vous intéressent pas. Si vous en avez supprimé, le bouton **Compléter** les remet.

### Ajouter une source vous-même

1. Ouvrez l'onglet **Ajouter une source**.
2. Donnez un nom, choisissez le type et collez l'adresse.
3. Choisissez un dossier, ou créez-en un.
4. Cliquez sur **Vérifier et ajouter la source**. DataFlow teste l'adresse avant de l'ajouter.

| Type de source | Ce qu'il faut coller | À savoir |
| --- | --- | --- |
| Site web, RSS, YouTube, Bluesky, Reddit | L'adresse du site, de la chaîne ou du profil | DataFlow cherche le flux tout seul. Certains sites n'en ont pas ou bloquent la lecture automatique. |
| Presse | L'adresse du flux du journal | À choisir pour les journaux. Les articles réservés aux abonnés demandent votre abonnement (voir plus bas). |
| Compte X | `@pseudo` ou l'adresse du compte | Expérimental : X n'a pas de flux officiel, et la lecture peut s'interrompre. |
| Page entreprise LinkedIn | L'adresse de la page de l'entreprise | Expérimental. Les profils personnels ne sont pas lus. |
| Page web avec des PDF | L'adresse de la page qui liste les documents | DataFlow télécharge les PDF et les affiche dans la fenêtre. |

### Filtrer par mots-clés

Le champ **Mots-clés obligatoires** ne garde que les articles qui contiennent au moins un de vos mots, dans le titre ou le texte. Séparez-les par des virgules, par exemple `défense, armement, coopération`. Laissez le champ vide pour tout recevoir.

- Les majuscules ne comptent pas, mais les accents oui.
- Un mot court peut se trouver dans un mot plus long : `art` garde aussi « article ».
- Si vous changez les mots-clés, les articles écartés sont réexaminés. Ceux déjà reçus restent.

### Modifier ou supprimer une source

L'onglet **Mes sources et partage** liste vos sources et leur état. Laissez la souris sur **Erreur** pour en voir la raison. **Modifier** change le nom, le dossier ou les mots-clés.

**Attention :** **Supprimer** retire aussitôt la source et tous ses articles, y compris vos favoris et vos notes.

### Organiser vos dossiers

- **Créer :** bouton **+ Dossier** dans la colonne de gauche.
- **Déplacer :** faites glisser la poignée **⋮⋮**, ou utilisez les flèches **↑** et **↓**.
- **Renommer ou supprimer :** bouton **Gérer**. Les sources d'un dossier supprimé vont dans **Général**, et rien n'est perdu.

## Lire et trier vos articles

Ouvrir un article le marque comme lu. Au-dessus du texte, vous voyez sa source et son temps de lecture estimé.

- **Ouvrir l'original** affiche la page du site. C'est utile quand DataFlow n'a reçu qu'un extrait.
- **Marquer non lu** remet l'article dans **Non lus**.
- **Favori** garde l'article dans la vue **Favoris**. Le nettoyage automatique n'y touche pas.
- **Note personnelle**, sous l'article, enregistre votre analyse. Cliquez sur **Enregistrer**. Vos notes apparaissent dans la recherche et dans les briefings.
- **Corbeille** retire l'article de vos vues.

### Rechercher

Tapez dans le champ en haut de la liste. La recherche porte sur les titres, les textes et vos notes, dans la vue ouverte. Pour chercher partout, cliquez d'abord sur **Tous les flux**. Le mot trouvé est surligné dans l'article.

### Tout marquer comme lu

Ce bouton marque comme lus **tous** les articles de DataFlow, et pas seulement ceux de la vue ouverte.

### Utiliser la corbeille

Un article mis à la corbeille y reste jusqu'à ce que vous le restauriez ou le supprimiez. **Vider la corbeille** et la croix **✕** suppriment définitivement, sans demander de confirmation. Les articles supprimés ne reviennent pas à l'actualisation suivante.

### Raccourcis clavier

| Touche | Action |
| --- | --- |
| J | Article suivant |
| K | Article précédent |
| S | Ajouter aux favoris ou retirer |
| O | Ouvrir l'original |
| Échap | Fermer l'article |
| Ctrl et +, Ctrl et - | Agrandir ou réduire le texte |
| Ctrl et 0 | Revenir à la taille normale |

Les raccourcis ne fonctionnent pas pendant que vous écrivez dans un champ.

## Créer des briefings

Un briefing résume votre veille : pour chaque article, le titre, le lien, un court extrait et votre note. Il contient 50 articles au maximum, en commençant par les plus récents. Le texte complet des articles n'y figure jamais.

### À la demande

Ouvrez la vue, le dossier ou la recherche qui vous intéresse, puis choisissez :

- **Briefing** copie le résumé. Collez-le ensuite dans un e-mail ou un document.
- **PDF** enregistre un fichier prêt à lire, à imprimer ou à envoyer.

### Programmé

1. Cliquez sur **Briefing programmé**, en bas de la colonne de gauche.
2. Activez **Créer un briefing automatiquement**.
3. Choisissez la fréquence (tous les jours, du lundi au vendredi ou une fois par semaine), l'heure et le dossier.
4. Cliquez sur **Enregistrer**. La date du prochain briefing s'affiche.

![Le réglage du briefing programmé et la liste des briefings créés](images/briefing.png)

À l'heure prévue, DataFlow relit vos sources, puis crée un PDF avec les articles reçus depuis le briefing précédent. Un message vous propose de l'ouvrir. **L'application doit être ouverte.** Si elle est fermée, le briefing est créé au lancement suivant.

Le bouton **Créer maintenant** prépare tout de suite un briefing des dernières 24 heures, ou des 7 derniers jours si vous avez choisi la fréquence hebdomadaire. Vos anciens briefings restent dans la liste **Briefings créés**, où vous pouvez les ouvrir, les enregistrer ailleurs ou les supprimer.

## Recevoir vos newsletters et lire vos abonnements

Ces deux réglages sont facultatifs. Ils se trouvent dans l'onglet **Newsletters et abonnements**.

### Newsletters

DataFlow peut lire une boîte mail et afficher ses messages dans la vue **Newsletters**. **Utilisez une adresse réservée à vos newsletters** : DataFlow lit tous les messages non lus du dossier choisi, puis les marque comme lus dans votre boîte.

1. Créez une adresse dédiée et abonnez-la à vos newsletters.
2. Chez votre fournisseur de mail, créez un mot de passe d'application. C'est un mot de passe réservé à un seul logiciel, différent de votre mot de passe habituel.
3. Dans DataFlow, indiquez le serveur IMAP (par exemple `imap.gmail.com`), l'adresse et ce mot de passe.
4. Gardez `INBOX` pour lire la boîte de réception, ou indiquez un autre dossier.
5. Enregistrez, puis cliquez sur **Actualiser**. DataFlow relève 30 messages au maximum à chaque passage.

### Presse sur abonnement

Si vous êtes abonné à un journal, DataFlow peut afficher ses articles complets en utilisant votre session. Il lui faut le cookie de connexion du site, c'est-à-dire le texte qui prouve au site que vous êtes connecté.

1. Dans votre navigateur, connectez-vous au site du journal.
2. Appuyez sur F12, ouvrez l'onglet **Réseau**, puis rechargez la page.
3. Cliquez sur la première ligne et copiez la valeur de l'en-tête `Cookie`.
4. Dans DataFlow, indiquez le domaine, par exemple `lemonde.fr`, collez la valeur et enregistrez.

**Un cookie donne accès à votre compte, comme un mot de passe : ne le partagez jamais.** Il expire au bout d'un certain temps, et il faut alors en coller un nouveau. Cette fonction sert à votre lecture personnelle, avec votre propre abonnement et selon les conditions du journal.

## Partager et sauvegarder

Le partage envoie votre liste de sources, avec leurs dossiers et leurs mots-clés. Il ne contient ni vos articles, ni vos favoris, ni vos notes.

### Envoyer vos sources

1. Ouvrez l'onglet **Mes sources et partage**.
2. Cochez les sources à envoyer.
3. Cliquez sur **Copier le code de partage**, ou sur **Télécharger (.json)** pour obtenir un fichier.

La case **Inclure ma boîte mail (sans mot de passe)** ajoute votre adresse mail et votre serveur, sans le mot de passe. Laissez-la décochée si vous partagez avec quelqu'un d'autre.

### Recevoir des sources

Dans l'onglet **Ajouter une source**, collez un code qui commence par `DATAFLOW:` ou chargez le fichier `.json`. Les sources que vous avez déjà ne sont pas ajoutées deux fois.

### Venir d'un autre lecteur

Feedly, Inoreader et d'autres lecteurs exportent leurs flux au format OPML. Dans le même onglet, ouvrez **Format OPML standard** pour importer ce fichier, ou pour exporter vos sources vers un autre lecteur.

### Tout sauvegarder

Pour garder aussi vos articles, vos favoris et vos notes, fermez DataFlow, puis copiez le dossier `%LOCALAPPDATA%\AgregateurVeille` sur un autre disque. Pour l'ouvrir, collez cette adresse dans la barre de l'Explorateur de fichiers. Les mots de passe et les cookies n'y sont pas : il faudra les saisir à nouveau sur un autre ordinateur.

## Mettre à jour et entretenir DataFlow

### Mises à jour

DataFlow cherche une nouvelle version à chaque ouverture. S'il en trouve une, un message s'affiche en bas à droite. Cliquez sur **Mettre à jour** : l'application télécharge la version, se ferme, l'installe et se relance. Vos sources, vos articles et vos réglages sont conservés. Le bouton **Mettre à jour**, en bas de la colonne de gauche, lance la recherche à tout moment.

### Nettoyage automatique

Par défaut, DataFlow garde tous vos articles. Dans l'onglet **Entretien et historique**, vous pouvez supprimer les articles lus reçus il y a plus de 15, 30 ou 90 jours. Les articles non lus, les favoris et les articles avec une note sont toujours gardés. Le premier nettoyage a lieu dès que vous cliquez sur **Appliquer**.

### Passerelle pour les comptes X

Ce réglage s'adresse aux utilisateurs avancés qui ont leur propre serveur Nitter ou RSSHub. DataFlow l'essaiera avant les passerelles publiques. Sinon, laissez le champ vide.

## Vos données

Vos articles, vos notes et vos réglages restent sur votre ordinateur. DataFlow n'a ni compte, ni publicité, ni mesure d'audience, et son auteur ne reçoit aucune donnée sur vous ou vos lectures.

- **Emplacement :** tout est dans `%LOCALAPPDATA%\AgregateurVeille`, y compris les PDF et les briefings.
- **Mots de passe et cookies :** ils sont enregistrés dans le coffre de Windows (Gestionnaire d'identification).
- **Connexions à Internet :** DataFlow contacte les sites que vous suivez, votre boîte mail si vous l'avez configurée, et GitHub pour les mises à jour et la liste des passerelles X. Si vous suivez des comptes X, ces passerelles voient quels comptes sont demandés.
- **Désinstallation :** vos données restent sur l'ordinateur. Pour les effacer aussi, supprimez le dossier ci-dessus. Avant de désinstaller, retirez vos cookies dans l'onglet **Newsletters et abonnements**. Le mot de passe de la boîte mail se supprime dans le Gestionnaire d'identification de Windows, à l'entrée `AgregateurVeille_IMAP`.

## Résoudre les problèmes fréquents

| Problème | Que faire |
| --- | --- |
| Une source affiche 0 article | Attendez la fin de l'actualisation, puis vérifiez ses mots-clés : ils écartent peut-être tout. Regardez aussi son état dans **Mes sources et partage**. |
| Une source est en erreur | Laissez la souris sur **Erreur** pour lire la raison. Le site est souvent indisponible pour un moment : DataFlow réessaie à chaque actualisation. Si l'erreur dure, ajoutez la source avec sa nouvelle adresse, puis supprimez l'ancienne. Ses articles, favoris et notes seront effacés. |
| « Aucun flux RSS valide à cette adresse » | Le site ne propose pas de flux à cette adresse. Cherchez un lien « RSS » sur le site et collez-le. |
| « Le site bloque ou refuse la connexion » | Vérifiez l'adresse et votre connexion. Certains sites refusent la lecture automatique, et DataFlow ne peut pas les lire. |
| L'article est incomplet | Le site ne donne qu'un extrait, ou l'article est réservé aux abonnés. Cliquez sur **Ouvrir l'original**. |
| Un compte X ne se met plus à jour | Les passerelles publiques sont parfois en panne. Réessayez plus tard. |
| Les newsletters n'arrivent pas | L'onglet **Newsletters et abonnements** affiche la dernière erreur. Vérifiez le mot de passe d'application et que les messages sont bien non lus dans votre boîte. |
| Le briefing programmé n'est pas arrivé | L'application était fermée à l'heure prévue. Ouvrez-la : il se crée au lancement. |
| La mise à jour échoue | Téléchargez la [dernière version](https://github.com/Fabriiice/DataFlow-releases/releases/latest) et installez-la par-dessus l'ancienne. Vos données sont conservées. |

## Donner votre avis

Un bug, une idée, une remarque ? Cliquez sur **Donner mon avis**, en bas de la colonne de gauche.

1. Choisissez le type de message et écrivez votre texte.
2. Cliquez sur **Continuer sur GitHub**. Votre navigateur s'ouvre avec le message déjà rempli.
3. Connectez-vous avec un compte GitHub gratuit, relisez, puis validez.

Le message est public : n'y mettez rien de personnel. DataFlow y ajoute sa version, celle de Windows et la langue choisie, pour aider à comprendre le problème.
