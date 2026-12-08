# Alt Nations 🐦‍🔥

> **Un modpack communautaire indépendant pour Minecraft 1.12.2 — actuellement en bêta (v0.2.4).**

Alt Nations propose une expérience moddée à explorer en solo ou à partager avec ses amis : construction, exploration spatiale, industrie, sécurité de base et affrontements armés, avec des outils de confort et de performance. Il s’inspire d’une envie de retrouver certains grands thèmes de jeu, mais reste un projet indépendant et ne cherche pas à recréer un serveur existant.

## ⚠️ Indépendance et marques

Ce projet **n’est affilié ni au serveur Nations Glory, ni à Mojang, ni à Minecraft**. Il n’est ni officiel, ni soutenu par ces entités. Il n’a pas pour objectif de copier ou de reproduire Nations Glory, son serveur, ses contenus ou son expérience : c’est une **alternative destinée à jouer en solo ou entre amis**, dans votre propre monde.

Minecraft est une marque de Mojang Synergies AB. Les noms et marques des mods cités appartiennent à leurs auteurs respectifs.

## 🌍 Jouer seul ou avec des amis

Le modpack peut être utilisé en solo. Pour inviter des amis dans votre partie, utilisez **e4mc Retro**, inclus dans le pack : il ouvre votre monde solo au réseau avec une adresse publique, sans configurer votre box ni rediriger de port.

1. Lancez votre monde solo.
2. Faites **Échap → Ouvrir au LAN**.
3. e4mc affiche l’adresse dans le chat : donnez-la à vos amis.

Chaque joueur doit avoir **le même pack, dans la même version**. Avec le backend par défaut (`QUICLIME`), vos amis n’ont pas besoin d’autre configuration. Le backend `CLOUDFLARED`, lui, exige que les joueurs aient aussi e4mc.

> **Essential n’est pas inclus.** Ce mod social entre en conflit avec MixinBooter 12.7, utilisé par plusieurs mods du pack, et fait planter le démarrage. N’ajoutez pas Essential au dossier `mods/`.

## ✨ Ce que contient le pack

Le profil cible **Minecraft 1.12.2** avec **Minecraft Forge 14.23.5.2859**. Le pack contient **58 mods actifs**, dont :

- **Armes et affrontements** : Modern Warfare Cubed, ICBM Classic et MrCrayfish's Vehicle Mod.
- **Territoires et administration** : FTB Utilities et FTB Lib (claims de chunks, équipes).
- **Industrie et énergie** : Mekanism (+ Tools, Ores), Immersive Engineering, Industrial Foregoing.
- **Exploration et espace** : Galacticraft et Space Ambient.
- **Construction et décoration** : Medieval Furnishings, Rechiseled, Elevator Mod et MCW Paintings.
- **Sécurité** : SecurityCraft.
- **Confort de jeu** : Just Enough Items (JEI), JourneyMap, Cooking for Blockheads, AppleSkin, Mouse Tweaks, Crafting Tweaks, Corpse, Hwyla/Jade et Neat.
- **Multijoueur** : Simple Voice Chat et e4mc Retro.
- **Performances et stabilité** : VanillaFix, FoamFix, Alfheim, Nothirium, Entity Culling, Particle Culling, Better Biome Blend, FPS Reducer et Spark.

La liste des mods est susceptible d’évoluer pendant la bêta. Voir [`modslist.json`](modslist.json) pour l’inventaire suivi par le projet. Les shaders et packs de ressources ne sont pas inclus actuellement.

### 🔫 Armes : Modern Warfare Cubed

Une arme doit être chargée avec un **chargeur compatible** présent dans votre inventaire. Par défaut :

- **R** : charger l’arme avec le bon chargeur de l’inventaire (double appui : changer de chargeur).
- **U** : décharger le chargeur de l’arme.
- Pour remplir un chargeur : tenez-le en main et appuyez sur **R** avec les munitions correspondantes dans l’inventaire.
- En créatif, **R** recharge sans munitions (accroupissez-vous pour utiliser le vrai système).

Vérifiez les touches dans *Options → Contrôles* si elles ne répondent pas.

## 🧰 Installation

Le dépôt contient les fichiers de suivi et de configuration du projet ; il ne contient pas les `.jar` des mods.

1. Téléchargez le paquet CurseForge de la dernière [release](../../releases) du projet.
2. Dans l’application CurseForge : **Créer un profil personnalisé → Importer**, puis sélectionnez le fichier `.zip`.
3. Lancez le jeu une première fois et vérifiez que le profil démarre avant d’ajouter d’autres mods ou de modifier la configuration.

Si vous installez le profil manuellement, utilisez **Minecraft 1.12.2** et **Forge 14.23.5.2859**, puis ajoutez les mods depuis leurs pages officielles, en respectant les versions et les dépendances indiquées dans [`modslist.json`](modslist.json).

**Prérequis recommandés**

- **Java 8** (celui proposé par défaut pour 1.12.2 dans CurseForge).
- **6 à 8 Go de RAM** alloués à Minecraft (8 Go recommandés avec Galacticraft et Mekanism).

Certains mods, comme e4mc Retro, ne peuvent pas être redistribués dans un pack : CurseForge peut vous demander de les télécharger manuellement lors de l’import.

N’utilisez pas les fichiers `.jar` du pack si vous ne disposez pas des droits nécessaires ; privilégiez les téléchargements proposés par les auteurs et plateformes officielles.

## 🖥️ Jouer à plusieurs

L’hôte lance un monde solo puis l’ouvre au LAN avec e4mc (voir plus haut). Pour une expérience stable, gardez les **mêmes versions** du pack, de Minecraft et de Forge chez tous les joueurs. Les problèmes liés au modpack peuvent être signalés dans les [issues GitHub](https://github.com/neophitt/alt-nations/issues).

## 🐛 Bêta et contributions

Le pack est en développement : des bugs, incompatibilités ou changements de mods sont possibles. Avant de signaler un problème, indiquez si possible :

- la version du modpack, de Minecraft et de Forge ;
- les étapes pour reproduire le problème ;
- le message d’erreur ou un extrait pertinent du journal de jeu (`logs/latest.log`) ;
- si le problème apparaît en solo ou en multijoueur.

Merci de ne pas joindre de fichiers de mods soumis à des restrictions de redistribution. Les contributions et suggestions sont les bienvenues via les issues ou les pull requests.

## 📄 Crédits et redistribution

Les mods sont créés et distribués par leurs auteurs respectifs. Ce projet ne revendique pas leur propriété. Respectez les licences, conditions d’utilisation et règles de redistribution de chaque mod ; demandez l’autorisation des auteurs lorsque nécessaire.