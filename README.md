# Guide : Héberger DawnCraft sur ton PC avec Playit.gg

---

## Prérequis

| | Toi (hébergeur + joueur) | Ton pote (joueur uniquement) |
|---|---|---|
| **RAM PC** | 16 Go minimum (32 Go recommandé) | 8 Go minimum |
| **Java** | Java 17 ou 18 | Pas besoin (CurseForge gère) |
| **Internet** | Fibre recommandée (upload compte) | Connexion correcte |
| **Minecraft** | Java Edition (compte Microsoft) | Java Edition (compte Microsoft) |

---

## PARTIE 1 — Ce que TOI (l'hébergeur) tu dois faire

### Étape 1 : Installer Java 17

DawnCraft tourne sur Minecraft 1.18.2, il faut Java 17.

1. Va sur https://adoptium.net/
2. Télécharge **Temurin 17** (LTS) pour Windows x64
3. Installe-le
4. Vérifie en ouvrant un terminal (`cmd`) :
   ```
   java -version
   ```
   Tu dois voir quelque chose avec `17.x.x`

---

### Étape 2 : Télécharger le Server Pack DawnCraft

1. Va sur : https://www.curseforge.com/minecraft/modpacks/dawn-craft/files
2. Cherche le fichier **"DawnCraft 2.0.16_hf Serverpack"** (c'est la dernière version)
3. Télécharge le `.zip` (~720 Mo)
4. Crée un dossier, par exemple : `C:\DawnCraft-Server`
5. Extrais tout le contenu du ZIP dans ce dossier

---

### Étape 3 : Créer le script de lancement

Dans le dossier `C:\DawnCraft-Server`, crée un fichier `start.bat` avec ce contenu :

```bat
@echo off
title DawnCraft Server

:: Flags Aikar optimisés pour serveur Minecraft moddé
:: Ajuste -Xmx selon ta RAM dispo (8G = 8 Go alloués au serveur)
:: Si tu as 16 Go de RAM total, mets 6G. Si tu as 32 Go, mets 8G-10G.

java -Xmx8G -Xms4G ^
  -XX:+UseG1GC ^
  -XX:+ParallelRefProcEnabled ^
  -XX:MaxGCPauseMillis=200 ^
  -XX:+UnlockExperimentalVMOptions ^
  -XX:+DisableExplicitGC ^
  -XX:+AlwaysPreTouch ^
  -XX:G1NewSizePercent=30 ^
  -XX:G1MaxNewSizePercent=40 ^
  -XX:G1HeapRegionSize=8M ^
  -XX:G1ReservePercent=20 ^
  -XX:G1HeapWastePercent=5 ^
  -XX:G1MixedGCCountTarget=4 ^
  -XX:InitiatingHeapOccupancyPercent=15 ^
  -XX:G1MixedGCLiveThresholdPercent=90 ^
  -XX:G1RSetUpdatingPauseTimePercent=5 ^
  -XX:SurvivorRatio=32 ^
  -XX:+PerfDisableSharedMem ^
  -XX:MaxTenuringThreshold=1 ^
  -Dusing.aikars.flags=https://mcflags.emc.gs ^
  -Daikars.new.flags=true ^
  -jar forge-1.18.2-40.2.9.jar nogui

pause
```

> **Important :** Le nom du fichier `.jar` peut varier. Regarde dans ton dossier quel fichier `forge-*.jar` est présent et adapte la dernière ligne si besoin.

> **Ajuster la RAM :**
> - Tu as **16 Go** de RAM total → mets `-Xmx6G`
> - Tu as **32 Go** de RAM total → mets `-Xmx8G` ou `-Xmx10G`
> - Garde toujours de la marge pour Windows + ton client Minecraft

---

### Étape 4 : Premier lancement du serveur

1. Double-clique sur `start.bat`
2. Le serveur va démarrer puis s'arrêter avec un message sur l'EULA
3. Ouvre le fichier `eula.txt` qui vient d'apparaître
4. Change `eula=false` en `eula=true`
5. Sauvegarde et ferme le fichier
6. Relance `start.bat`
7. Le premier vrai lancement prend **plusieurs minutes** (génération du monde, chargement des mods). Sois patient !
8. Quand tu vois `Done! For help, type "help"` dans la console, le serveur est prêt

---

### Étape 5 : Tester en local

1. Lance ton client Minecraft via CurseForge (voir Partie 2 ci-dessous)
2. Va dans **Multijoueur** → **Ajouter un serveur**
3. Adresse : `localhost`
4. Si tu arrives à te connecter, tout roule côté serveur !

---

### Étape 6 : Installer Playit.gg (pour que ton pote se connecte)

1. Va sur https://playit.gg/
2. Crée un compte gratuit
3. Télécharge l'agent Playit pour Windows et installe-le
4. Lance l'application Playit
5. Elle va te donner un lien ou un code à entrer sur le site pour lier l'agent à ton compte — suis les instructions
6. Une fois connecté, va dans **Tunnels** → **Create Tunnel**
7. Sélectionne **Minecraft Java**
8. Laisse le port local sur `25565` (le port par défaut)
9. Clique sur **Add Tunnel**
10. Playit te donne une adresse du style : `quelquechose.at.ply.gg:XXXXX`

**C'est cette adresse que tu donnes à ton pote.** Note-la bien !

> **Le tunnel ne fonctionne que quand l'agent Playit tourne sur ton PC.** Laisse-le ouvert quand vous jouez.

---

### Étape 7 : Configurer le serveur (optionnel mais recommandé)

Dans le fichier `server.properties` de ton dossier serveur, tu peux ajuster :

```properties
# Nombre max de joueurs
max-players=4

# Difficulté (peaceful, easy, normal, hard)
difficulty=normal

# Distance de rendu (baisser si lag, 10 est un bon compromis pour du moddé)
view-distance=10

# Activer le PvP entre joueurs (true/false)
pvp=false

# Message du jour
motd=DawnCraft - Serveur de Aymeric
```

Après modification, relance le serveur.

---

## PARTIE 2 — Ce que CHACUN doit faire (toi ET ton pote)

### Installer le modpack côté client

1. Télécharge **CurseForge App** : https://www.curseforge.com/download/app
2. Installe et lance l'application
3. Sélectionne **Minecraft** dans la liste des jeux
4. Clique sur **Parcourir les modpacks** (Browse Modpacks)
5. Cherche **"DawnCraft - Echoes of Legends"**
6. Clique sur **Installer**
7. Attends que tout se télécharge (~1-2 Go)
8. Dans **Mes modpacks**, clique sur **Jouer**
9. Minecraft se lance avec le modpack chargé

### Allouer plus de RAM au client

C'est important sinon ça va ramer :

1. Dans CurseForge, va sur le profil DawnCraft
2. Clique sur les **3 points** → **Paramètres du profil** (ou Profile Options)
3. Active la mémoire personnalisée
4. Mets **6 Go minimum** (8 Go si ton PC le permet)
5. Valide

---

## PARTIE 3 — Se connecter au serveur

### Pour toi (l'hébergeur) :

1. Assure-toi que le serveur tourne (`start.bat` + console ouverte)
2. Assure-toi que Playit.gg tourne
3. Lance Minecraft via CurseForge
4. **Multijoueur** → **Ajouter un serveur**
5. Adresse : `localhost`
6. Connecte-toi

### Pour ton pote :

1. Lance Minecraft via CurseForge (avec le même modpack installé)
2. **Multijoueur** → **Ajouter un serveur**
3. Adresse : l'adresse Playit que tu lui as donnée (ex: `abc123.at.ply.gg:12345`)
4. Connecte-toi

---

## Checklist avant chaque session

Pour toi :
- [ ] Lancer `start.bat` → attendre "Done!"
- [ ] Lancer l'agent Playit.gg
- [ ] Lancer Minecraft via CurseForge
- [ ] Se connecter en `localhost`

Pour ton pote :
- [ ] Lancer Minecraft via CurseForge
- [ ] Se connecter à l'adresse Playit.gg

---

## Dépannage

| Problème | Solution |
|----------|----------|
| Le serveur crash au démarrage | Vérifie que tu as bien Java 17 (`java -version`). Vérifie que tu as assez de RAM libre. |
| "Could not connect to server" | Vérifie que `start.bat` est bien lancé et que la console affiche "Done!". Vérifie l'adresse. |
| Ton pote ne peut pas se connecter | Vérifie que l'agent Playit tourne. Vérifie que l'adresse Playit est correcte (avec le port). |
| Lag / TPS bas | Baisse `view-distance` dans `server.properties` (essaie 8). Réduis `-Xmx` si ton PC rame. |
| Versions différentes | Assurez-vous d'avoir **exactement la même version** du modpack sur CurseForge. |
| Le monde se réinitialise | Ne supprime jamais le dossier `world` dans le dossier serveur, c'est ta sauvegarde ! |

---

## Arrêter proprement le serveur

**Ne ferme JAMAIS la fenêtre directement !** Tape `stop` dans la console du serveur et appuie sur Entrée. Ça sauvegarde le monde avant de couper.

---

*Bon jeu ! ⚔️*
