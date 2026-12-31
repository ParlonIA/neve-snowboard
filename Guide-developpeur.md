# Névé · guide développeur

**Cible** — Jeu de snowboard WebGL local pour Windows, en JavaScript. Le téléphone 3D est un rendu du jeu. L’introduction est fournie sous forme de MP4. Le chapitre 22 embarque le jeu dans un projet SwiftUI séparé. La compilation et la signature iOS nécessitent un Mac avec Xcode. Le contrôle Windows examine les fichiers du projet, sans valider le rendu sur iPhone.

**Démarrage** — Extrais l’archive dans un dossier modifiable. Ouvre PowerShell dans le dossier contenant Neve-Windows et Neve-3D. Suis le chapitre 2 pour installer les paquets. Les autres blocs PowerShell commencent dans Neve-Windows, sauf mention contraire. Les commandes Blender utilisent la variable $bl définie au chapitre 2. Adapte uniquement le chemin de l’exécutable si nécessaire. Les extraits Python et JavaScript commentent les fichiers existants. Ne les concatène pas en un fichier unique.

**Version de référence** — Windows x64, Blender 5.3.1, Python 3.15.2 pour les scripts externes, FFmpeg 8.1.1, Node.js 26.13.0 et npm. Tableau des paquets dans Neve-Windows/package.json. Le Python de Blender comprend bpy et mathutils. Le moteur ne nécessite aucun compte Sound. Le kit inclut les données de départ, le panorama, la musique et les sons existants. Les prompts sont des recettes de reproduction et d’évolution rédigées pour le cours.

**Outils de l’environnement Codex** — Les noms suivants appartiennent à cette session. Utilise PowerShell et les scripts du kit si tu n’as pas ces connecteurs.

| Appel | Entrées | Sortie |
|---|---|---|
| tools.exec_command | cmd, workdir, yield_time_ms | Sortie standard et code de sortie, ou session_id |
| tools.write_stdin | session_id, chars vide | Suite du journal de la commande |
| tools.apply_patch | correctif textuel | Fichier créé ou mis à jour |
| tools.image_gen__imagegen | prompt, transparent_background, referenced_image_paths si référence | PNG d’écusson |
| tools.mcp__codex_apps__sound_generate_audio | caption.description, seconds, sections en option | Prise audio ou reçu de tâche |
| tools.mcp__codex_apps__sound_get_audio_result | task_id du reçu | État et fichier si terminé |

**Exemple Codex côté hôte** — Dans une session outillée, avec dossierJeu égal au chemin absolu de Neve-Windows, l’appel JavaScript est `await tools.exec_command({cmd:"node diagnostic.mjs",workdir:dossierJeu})`. Dans un terminal, exécute simplement `node diagnostic.mjs`.

**Exercice de modification** — Dans une copie, change la phrase du menu dans index.html. Lance npm.cmd run build, puis npm.cmd test. Ouvre Jouer.html et vérifie que la phrase a changé dans l’interface et que les trois modes se lancent toujours. Pour une évolution de la modélisation, change plutôt la rugosité du textile dans atelier.py puis suis les chapitres 6, 11 et 15.


## 01 · Découper le jeu en composants (00:00.0)

Objectif du premier essai : faire partir une descente, laisser l’IA prendre la main et revenir au joueur sans effacer le score. Travaille dans une copie décompressée de l’atelier. Les exemples ciblent le jeu WebGL de Névé sous Windows. Le téléphone est une scène 3D du jeu.

- **Code** — JavaScript ES modules + HTML + CSS
- **Dépendances** — DOM, WebGL 2, Three.js
- **Appels** — `id('play').onclick → fullRun(false,true) → new Tour(data.scene,demo,sound,seed)`
- **Flux** — Boutons HTML et données de scène → état d’un Tour partagé
- **Sources** — `Neve-Windows/jeu.js#L12`, `Neve-Windows/jeu.js#L129`, `Neve-Windows/jeu.js#L125`, `Neve-Windows/freestyle.mjs#L7`

1. Ouvre les dossiers frères Neve-Windows et Neve-3D. Le premier contient le moteur interactif, le second les sources Blender et l’introduction. Pour suivre ce cours, pars des ressources fournies, notamment le panorama, la vidéo de 14,5 s et les poses de référence base.gz.
2. Repère les boutons play, auto et james dans index.html. Leurs écussons proviennent de Logos/. Conserve leurs identifiants quand tu modifies le visuel. Le bouton HTML donne le focus clavier et son libellé décrit le mode.
3. Dans jeu.js, fullRun crée un Tour. Le premier argument confie les commandes à l’IA et le deuxième lance l’introduction. mission ajoute la poursuite et démarre directement sur la piste. Le module freestyle.mjs possède le temps et le score, montagne.js affiche la scène, jeu.js relie les entrées et le son.


**JavaScript · branchements de jeu.js**

```js
id('play').onclick = () => fullRun(false, true)
id('auto').onclick = () => fullRun(true, true)
id('james').onclick = () => mission()
```


**Architecture · chemin d’une donnée**

```text
parcours.json → course.py → atelier.py → export-pro.py
freestyle.gz → data/scene.gz → jeu.js → Tour
Tour → montagne.js → téléphone ou vue large
Tour → emit → sound → sortie audio
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Select-String -Path jeu.js -Pattern "function fullRun|function mission|new Tour"
```

Localise la création de la partie et les fonctions d’entrée avant de modifier les boutons.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/jeu.js, Neve-Windows/freestyle.mjs.
Dans ce projet Névé, relève les entrées de index.html, jeu.js et freestyle.mjs. Décris les trois parcours du menu et montre comment ils utilisent Tour. Conserve les identifiants et les contrôles clavier. Propose un test qui bascule de l’IA au joueur sans recréer la partie.
Environnement — DOM, WebGL 2, Three.js.
Livrable attendu — Boutons HTML et données de scène → état d’un Tour partagé.
Contrôle — Dessine ce trajet pour chaque action : bouton → état du Tour → image et son. Vérifie que le rendu ne modifie jamais le score.
```

**Résultat à contrôler** — Dessine ce trajet pour chaque action : bouton → état du Tour → image et son. Vérifie que le rendu ne modifie jamais le score.


## 02 · Installer les dépendances (00:16.8)

Décompresse Atelier-Neve.zip dans un dossier de travail. Ouvre PowerShell à la racine qui contient Neve-Windows et Neve-3D. La première installation utilise le registre npm. Ensuite, le HTML compilé s’ouvre hors ligne.

- **Code** — CommonJS + PowerShell
- **Dépendances** — Node 26.13.0, npm, esbuild 0.28.1, three 0.187.0
- **Appels** — `npm.cmd ci → node build.cjs . → esbuild.buildSync({bundle:true,format:'iife'})`
- **Flux** — package-lock.json + index.html + jeu.js + data + Logos → Jouer.html et Autopilote.html
- **Sources** — `Neve-Windows/build.cjs#L4`, `Neve-Windows/build.cjs#L10`, `Neve-Windows/build.cjs#L13`

1. Pour le jeu, utilise Node.js avec npm et un navigateur compatible WebGL 2, Web Audio et DecompressionStream. Environnement testé : Node 26.13.0, Three.js 0.187.0 et esbuild 0.28.1. Le fichier package-lock.json fixe les versions. Exécute npm ci dans une copie de travail, car cette commande réinstalle node_modules.
2. Lance le bloc ci-dessous. build.cjs transforme le contenu de data en URL de données, intègre les trois WebP, regroupe les modules avec esbuild et incorpore Neve-3D/Neve-Alpine.mp4. N’ouvre pas le gabarit index.html, il contient encore les marqueurs de compilation.
3. Pour modifier la 3D, ajoute Blender 5.3.1 avec son Python intégré. Les utilitaires utilisent Python 3.15.2 et FFmpeg 8.1.1 avec ffprobe et libass. Pour les commandes des chapitres suivants, vérifie que python, ffmpeg et ffprobe sont accessibles depuis PowerShell. Le fichier .blend et les données de départ sont fournis pour éviter un rendu complet.


**PowerShell · depuis la racine de l’atelier**

```powershell
Set-Location .\Neve-Windows
node --version
npm.cmd ci
npm.cmd run build
npm.cmd test
node diagnostic.mjs
Start-Process .\Jouer.html
```


**PowerShell · outils de production, depuis Neve-Windows**

```powershell
$bl = "C:\Program Files\Blender Foundation\Blender 5.3\blender.exe"
& $bl --version
python --version
ffmpeg -version
ffprobe -version
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
npm.cmd ls --depth=0
```

Affiche les deux dépendances effectivement installées après npm ci. Le point dans node build.cjs . fixe la racine de résolution.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/build.cjs.
À partir du package-lock.json fourni, compile les deux pages autonomes, exécute les tests Node et donne les erreurs exactes. Conserve les chemins relatifs et vérifie que le jeu peut s’ouvrir sans serveur.
Environnement — Node 26.13.0, npm, esbuild 0.28.1, three 0.187.0.
Livrable attendu — package-lock.json + index.html + jeu.js + data + Logos → Jouer.html et Autopilote.html.
Contrôle — Dans Jouer.html, les trois écussons s’affichent. Si npm signale un fichier introuvable, vérifie le dossier courant, l’introduction et la casse des chemins avant de changer une version.
```

**Résultat à contrôler** — Dans Jouer.html, les trois écussons s’affichent. Si npm signale un fichier introuvable, vérifie le dossier courant, l’introduction et la casse des chemins avant de changer une version.


## 03 · Construire la planche et le corps (00:33.6)

Ouvre Neve-3D/Freestyle/Neve-Piste.blend dans Blender. La vue caméra se commande avec le zéro du pavé numérique. Utilise la vue Solid pour examiner les formes et la vue Rendered pour les matériaux. Les changements durables se font dans atelier.py, car le script reconstruit sa propre scène.

- **Code** — Python embarqué dans Blender
- **Dépendances** — Blender 5.3.1, bpy, mathutils, Cycles
- **Appels** — `bpy.data.meshes.new(name) → Mesh.from_pydata(verts,[],faces) → Mesh.update()`
- **Flux** — Anneaux, faces et matériaux → objets parentés à Board anchor
- **Sources** — `Neve-3D/Freestyle/atelier.py#L106`, `Neve-3D/Freestyle/atelier.py#L62`, `Neve-3D/Freestyle/atelier.py#L27`, `Neve-3D/Freestyle/atelier.py#L102`

1. Dans deck(), parcours 85 sections de −0,825 à +0,825 m. Pour chaque abscisse, génère quatre sommets pour les deux carres et l’épaisseur. Relie chaque anneau au précédent avec quatre faces. La variable f relève la spatule sur les derniers 23 % de chaque demi-planche.
2. Dans l’Outliner, développe Path → Slope → Flip → Board anchor. Le premier objet suit la trajectoire, le deuxième suit la pente, le troisième porte la rotation. Sous la planche, Pelvis porte Chest puis Mask. Les volumes des vêtements viennent de rings(), les membres de along(). La flexion rapproche le bassin des bottes.
3. Dans mat(), relie les coordonnées objet à une texture de bruit, puis sa sortie Fac à la hauteur du nœud Bump. Branche la normale sur Principled BSDF. Compare le textile orange, rugosité 0,63, à la visière cuivrée, rugosité 0,115. Les nœuds de tissu restent dans Blender. Le jeu réutilise la couleur de base, la rugosité et le métal.


**Python Blender · extrait de la hiérarchie dans atelier.py**

```python
root = obj('Path')
tilt = obj('Slope', None, root)
acro = obj('Flip', None, tilt)
board = obj('Board anchor', None, acro)
hip = obj('Pelvis', None, board)
body = obj('Chest', None, hip)
```


**Python · extrait du calcul dans deck()**

```python
u = (j - 42) / 42
x = .825 * u
f = clamp((abs(u) - .77) / .23)
z = .007 + .112 * f * f
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Select-String -Path ..\Neve-3D\Freestyle\atelier.py -Pattern "def deck|def rings|from_pydata|Board anchor"
```

Retrouve les générateurs de géométrie. bpy est fourni par Blender. Exécute ce fichier avec blender -P.


**Prompt de développement**

```text
Projet Névé. Lis Neve-3D/Freestyle/atelier.py.
Dans atelier.py, conserve le parentage et les noms de l’export. Modifie seulement les paramètres du tissu pour accentuer légèrement les plis de la veste. Rends la même pose avant et après. Vérifie que les fixations restent sur la planche.
Environnement — Blender 5.3.1, bpy, mathutils, Cycles.
Livrable attendu — Anneaux, faces et matériaux → objets parentés à Board anchor.
Contrôle — Sélectionne Flip et tourne-le provisoirement autour de Y. La planche et les membres doivent suivre ensemble. Annule la rotation avant de poursuivre. Ne renomme pas les parents utilisés par l’export.
```

**Résultat à contrôler** — Sélectionne Flip et tourne-le provisoirement autour de Y. La planche et les membres doivent suivre ensemble. Annule la rotation avant de poursuivre. Ne renomme pas les parents utilisés par l’export.


## 04 · Caler les tremplins et les arbres (00:50.4)

Dans Neve-3D/Freestyle, course.py définit le sol et la progression. Utilise une seule fonction pour les coordonnées de la neige et la position du personnage. Sinon, une rampe déplacée peut traverser la planche.

- **Code** — Python standard + JavaScript
- **Dépendances** — math, pathlib, json, module fete.mjs
- **Appels** — `dist(t) → snowline(x) → terrain(x,y) puis firs(data)`
- **Flux** — Temps de piste et parcours.json → relief en mètres et position des sapins
- **Sources** — `Neve-3D/Freestyle/course.py#L15`, `Neve-3D/Freestyle/course.py#L19`, `Neve-3D/Freestyle/course.py#L25`, `Neve-Windows/fete.mjs#L11`

1. Observe dist(t) et speed(t). L’abscisse augmente pendant la descente et ralentit aux arrêts. Convertis l’heure de décollage en mètres avec dist(). Ne déduis pas la position à partir d’une vitesse moyenne.
2. Dans terrain(), le terme −0,13 × x incline le sol. snowline ajoute une rampe en fonction de la distance à sa lèvre. Deux petites ondulations donnent du relief. Le panorama glacier.png habille l’arrière-plan du rendu et data/alpes.jpg celui du navigateur.
3. Dans fete.mjs, les intervalles woods délimitent quatre passages boisés. firs(data) place les arbres autour du tracé exporté. Rapproche un groupe de 0,5 m à la fois, puis déclenche le panorama avec V pour vérifier la largeur du passage. La trajectoire reste guidée.


**PowerShell · contrôler le profil**

```powershell
Push-Location ..\Neve-3D\Freestyle
python -c "import runpy; c=runpy.run_path('course.py'); x=c['dist'](58.5); print(round(x,2),c['snowline'](x))"
Pop-Location
```


**Python · relief de course.py**

```python
def terrain(x, y=0):
    return (-.13*x + snowline(x)
            + .009*sin(y*13 + x*.43)
            + .004*sin(x*5 + y*2))
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Select-String -Path fete.mjs -Pattern "woods|function firs"
```

Repère les quatre intervalles en mètres. Le contrôle Python de ce chapitre renvoie 528.0 et 2.3 pour la dernière rampe.


**Prompt de développement**

```text
Projet Névé. Lis Neve-3D/Freestyle/course.py, Neve-Windows/fete.mjs.
Trace la rampe de Big air à partir de course.py et de parcours.json. Affiche la position du bord et sa hauteur. Si je change la pente, indique tous les fichiers à réexporter pour garder le jeu et Blender alignés.
Environnement — math, pathlib, json, module fete.mjs.
Livrable attendu — Temps de piste et parcours.json → relief en mètres et position des sapins.
Contrôle — À l’instant 58,5 s, le dernier tremplin doit apporter 2,3 m au profil de la piste. La commande affiche l’abscisse et la hauteur ajoutée. Utilise toujours Neve-Windows comme dossier de départ pour les blocs PowerShell suivants.
```

**Résultat à contrôler** — À l’instant 58,5 s, le dernier tremplin doit apporter 2,3 m au profil de la piste. La commande affiche l’abscisse et la hauteur ajoutée. Utilise toujours Neve-Windows comme dossier de départ pour les blocs PowerShell suivants.


## 05 · Programmer et vérifier le backflip (01:07.2)

Les temps ci-dessous partent du début de la descente. Dans le film original à vitesse normale, ajoute les 14,5 secondes d’introduction. En jeu, un freinage ou un ralenti peut décaler l’instant réel.

- **Code** — JSON + Python Blender
- **Dépendances** — course.py, bpy, math
- **Appels** — `state(t) → freestyle(t) → Object.keyframe_insert(data_path, frame=…) `
- **Flux** — Ligne JSON et secondes → angles en radians et images Blender
- **Sources** — `Neve-3D/Freestyle/course.py#L30`, `Neve-3D/Freestyle/atelier.py#L368`, `Neve-3D/Freestyle/atelier.py#L453`, `Neve-3D/Freestyle/rig-final.py#L17`

1. Dans parcours.json, lis les neuf champs dans cet ordre : annonce, nom, sous-titre, décollage, durée en vol, hauteur de rampe, rotation horizontale, salto, points. Le −360 du huitième champ donne un tour arrière. La réception vaut 650 points si la figure a été préparée.
2. Dans state(t), calcule u entre 0 et 1 pendant le vol. La hauteur h additionne la sortie du tremplin et une parabole. À mi-vol, u vaut 0,5 et h vaut environ 3,86 m au-dessus de la pente moyenne, avant les corrections du corps. Tour peut encore ajouter un bonus de saut en jeu.
3. À 60 images par seconde, la première image porte le numéro 1. Le décollage est à l’image 2 482, le sommet à 2 530 et le contact à 2 578. Le pivot Flip utilise les radians. rig-final.py assure la continuité des tours complets pour éviter une rotation parasite au retour au sol.


**JSON · ligne existante de parcours.json**

```json
[39.2,"Backflip","Salto arrière",41.35,1.6,1.45,0,-360,650]
```


**Python · principe de state(t) pendant le saut**

```python
u = (t - a) / d
spin = ease((u - .03) / .92)
flip = f * pi / 180 * spin
h = r * (1-u) + .5 * 9.81 * d*d * u * (1-u)
z = -.13 * x + h
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/freestyle.test.mjs
```

Lance la suite de simulation du parcours pour les poses déjà exportées. Refaire le chapitre 6 après une modification du JSON.


**Prompt de développement**

```text
Projet Névé. Lis Neve-3D/Freestyle/course.py, Neve-3D/Freestyle/atelier.py, Neve-3D/Freestyle/rig-final.py.
Explique le backflip de la ligne à 39,2 s. Calcule le départ, le sommet et la réception à 60 i/s. Donne un test qui détecte un changement brutal de rotation près du contact, puis vérifie que le score ne tombe jamais avant la réception.
Environnement — course.py, bpy, math.
Livrable attendu — Ligne JSON et secondes → angles en radians et images Blender.
Contrôle — Dans le chapitre vidéo, regarde la reprise au ralenti. Dans le jeu, lance S’entraîner sur Backflip et presse Espace à l’annonce. Recommence sans appuyer pour comparer le score.
```

**Résultat à contrôler** — Dans le chapitre vidéo, regarde la reprise au ralenti. Dans le jeu, lance S’entraîner sur Backflip et presse Espace à l’annonce. Recommence sans appuyer pour comparer le score.


## 06 · Reconstruire la scène et l’export (01:24.0)

Depuis Neve-Windows, lance les commandes ci-dessous dans une copie modifiable. Elles régénèrent les scènes et des fichiers homonymes. Le kit conserve base.gz pour les anciennes poses et Freestyle.wav pour la bande de synchronisation. Ne lance pas export-pro.py seul, il utilise les variables C, freestyle et rows du processus Blender.

- **Code** — Python + JSON compressé
- **Dépendances** — Blender, Python standard, gzip, FFmpeg 8 avec libass
- **Appels** — `blender -b --factory-startup --python-exit-code 1 -P atelier.py -- save`
- **Flux** — base.gz + parcours.json + Freestyle.wav + glacier.png → Neve-Freestyle.blend et freestyle.gz
- **Sources** — `Neve-3D/Freestyle/atelier.py#L461`, `Neve-3D/Freestyle/export-pro.py#L13`, `Neve-3D/Freestyle/export-pro.py#L54`, `Neve-3D/Freestyle/rig-final.py#L35`

1. mixage.py lit les cinq WAV de Neve-3D/assets et appelle FFmpeg pour écrire Freestyle.wav. atelier.py -- save crée Neve-Freestyle.blend et appelle export-pro.py. Le script extrait le maillage évalué, recalcule les indices par matériau et enregistre la pose locale de chaque nœud. Les 11 nœuds animés reçoivent des actions. Le temps global avance à 30 échantillons par seconde sur 67,2 secondes, dernier instant inclus.
2. cache.py écrit Poudreuse.pc2 pour les particules. rig-final.py charge Neve-Freestyle.blend, corrige les rotations du pivot et associe le cache avant d’écrire Neve-Piste.blend. Conserve le cache à côté de la scène. Dans le kit, recrée-le avant d’examiner la neige animée. WebGL utilise son propre système de particules.
3. Copie freestyle.gz vers data/scene.gz. Un changement de couleur suffit à tester cette chaîne. Si tu déplaces un parent ou modifies le nombre de pièces, examine aussi les indices dans James/duo.py et reconstruis le duo au chapitre 11. Le rendu CPU est le réglage de l’atelier. L’option NEVE_OPTIX=1 est réservée à une configuration OptiX disponible.


**PowerShell · depuis Neve-Windows, même session que le chapitre 2**

```powershell
Push-Location ..\Neve-3D\Freestyle
try {
  New-Item -ItemType Directory -Force tests,frames | Out-Null
  python mixage.py
  if ($LASTEXITCODE) { throw "Échec du mix" }
  & $bl -b --factory-startup --python-exit-code 1 -P atelier.py -- save
  if ($LASTEXITCODE) { throw "Échec de l’export" }
  python cache.py
  if ($LASTEXITCODE) { throw "Échec du cache" }
  & $bl -b Neve-Freestyle.blend --python-exit-code 1 -P rig-final.py
  if ($LASTEXITCODE) { throw "Échec de la scène" }
  Copy-Item freestyle.gz ..\..\Neve-Windows\data\scene.gz -Force
} finally { Pop-Location }
npm.cmd run build
if ($LASTEXITCODE) { throw "Échec de compilation" }
node verifier.mjs
node diagnostic.mjs
```


**Structure · JSON décompressé, unités en mètres et secondes**

```text
nodes[i].pose = [x, y, z, qx, qy, qz, qw, sx, sy, sz]
nodes[i].geo[matériau] = [positionsXYZ, indices]
nodes[i].actions[k] = [x, y, z, qx, qy, qz, qw]
run[k] = [x,y,z,v,brake,press,yaw,lean,pitch,turn,roll,
          flip,air,mid,land,u,camX,camY,camZ,rx,ry,rz,lens]
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node diagnostic.mjs
```

Lit scene.gz avec zlib.gunzipSync après copie. -b exécute sans fenêtre, -P charge le script et -- sépare ses arguments de ceux de Blender.


**Prompt de développement**

```text
Projet Névé. Lis Neve-3D/Freestyle/atelier.py, Neve-3D/Freestyle/export-pro.py, Neve-3D/Freestyle/rig-final.py.
Reconstruis l’export dans une copie. Conserve le contrat des clés nodes, materials, run, schedule et lips. Vérifie que les parents précèdent leurs enfants, que chaque index de triangle est valide et que les actions animées ont la longueur de run. Rapporte les comptes avant de remplacer data/scene.gz.
Environnement — Blender, Python standard, gzip, FFmpeg 8 avec libass.
Livrable attendu — base.gz + parcours.json + Freestyle.wav + glacier.png → Neve-Freestyle.blend et freestyle.gz.
Contrôle — Sur la scène fournie, le journal doit indiquer 200 nœuds, 11 nœuds animés et 159 640 triangles. L’outil diagnostic.mjs doit trouver 2 017 poses. Un KeyError dans lookup indique souvent un nom absent de base.gz.
```

**Résultat à contrôler** — Sur la scène fournie, le journal doit indiquer 200 nœuds, 11 nœuds animés et 159 640 triangles. L’outil diagnostic.mjs doit trouver 2 017 poses. Un KeyError dans lookup indique souvent un nom absent de base.gz.


## 07 · Afficher le modèle dans Three.js (01:40.8)

Le navigateur reçoit des URL de données produites par build.cjs. Les noms de fichiers avant le point sont des clés. Garde des noms uniques et place uniquement les ressources d’exécution dans data.

- **Code** — JavaScript ES modules
- **Dépendances** — Three.js, WebGL 2, Fetch, DecompressionStream
- **Appels** — `makeView(data) → T.Group.add() → T.BufferGeometry.setAttribute() → setIndex()`
- **Flux** — Positions, indices, matériaux et poses → maillages Three.js
- **Sources** — `Neve-Windows/jeu.js#L14`, `Neve-Windows/montagne.js#L14`, `Neve-Windows/montagne.js#L73`, `Neve-Windows/montagne.js#L107`

1. Dans init(), décompresse scene.gz et duo.gz séparément. Crée la vue après résolution des promesses. Le filtre startsWith('data:audio/') réserve decodeAudioData aux sons. Déclare tout nouveau format dans build.cjs.
2. Dans makeView(), crée un T.Group par nœud dans l’ordre du tableau. Un parent négatif indique une racine. Reconstruis chaque matériau à partir de RGB, rugosité et métal. Les tissus sont reconnaissables par leur nom, puis reçoivent une texture et un relief dans montagne.js.
3. Associe chaque triplet de coordonnées à un sommet et chaque triplet d’indices à une face. Interpole les positions avec lerp et les quaternions avec slerp. Borne le temps pour que k+1 reste valide à l’arrivée.


**JavaScript · décodage dans init(), version commentée**

```js
const blob = await (await fetch(data.scene)).blob()
const stream = blob.stream().pipeThrough(new DecompressionStream('gzip'))
data.scene = await new Response(stream).json()
```


**JavaScript · corps de la boucle sur les matériaux, montagne.js**

```js
const b = new T.BufferGeometry()
b.setAttribute('position', new T.Float32BufferAttribute(v, 3))
b.setIndex(ix)
b.computeVertexNormals()
g.add(new T.Mesh(b, materials[k]))
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node verifier.mjs
```

Contrôle dimensions, indices, parents et inclusion des données dans les deux pages. Recompile si les fichiers ont changé.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/jeu.js, Neve-Windows/montagne.js.
Dans montagne.js, suis le chemin de Board anchor jusqu’à la création du Mesh. Ajoute dans un test Node une vérification des indices et de la pose à dix composantes. Ne recalcule pas les géométries dans la boucle de rendu. Fournis le test et son résultat.
Environnement — Three.js, WebGL 2, Fetch, DecompressionStream.
Livrable attendu — Positions, indices, matériaux et poses → maillages Three.js.
Contrôle — Dans le navigateur, le rider doit glisser sans dédoublement. Si une manche est inversée, inspecte le parent, l’ordre XYZW et l’orientation des triangles avant de corriger la caméra.
```

**Résultat à contrôler** — Dans le navigateur, le rider doit glisser sans dédoublement. Si une manche est inversée, inspecte le parent, l’ordre XYZW et l’orientation des triangles avant de corriger la caméra.


## 08 · Distinguer action, simulation et rendu (01:57.6)

Dans jeu.js, le navigateur appelle frame(ms). Le temps est converti en secondes. Les mises à jour de la simulation sont fractionnées, puis une seule image est dessinée. Cette séparation permet de tester les scores dans Node sans charger WebGL.

- **Code** — JavaScript événementiel
- **Dépendances** — DOM, requestAnimationFrame, node:test
- **Appels** — `frame(ms) → Tour.step(dt, dir) → partyStep() → view.draw()`
- **Flux** — Clavier ou toucher + temps écoulé → score, pose et événements
- **Sources** — `Neve-Windows/jeu.js#L407`, `Neve-Windows/freestyle.mjs#L60`, `Neve-Windows/freestyle.mjs#L38`, `Neve-Windows/fete.mjs#L52`

1. Sur appui, ajoute la direction à moving. Au relâchement, retire-la. Le bouton Figure ou Espace appelle Tour.action(). Dans le Grand Tour, arm() mémorise le geste au plus tôt 2,4 secondes avant la figure. Refuse une deuxième préparation.
2. Dans step(), compare le temps à begin et end avec un seuil supérieur ou égal. Le premier passage fixe did et joue le saut. Le second déclenche impact pour une réception aérienne et ajoute les points si did est vrai. Avance idx exactement une fois.
3. Après read(), partyStep met les particules à jour. celebrate ajoute des confettis et parfois bravo. Dans fete.mjs, les clés de boosts sont des indices de figures. Si tu réordonnes le parcours, réévalue ces indices, sinon un autre saut reçoit le bonus.


**JavaScript · extrait simplifié de frame(ms)**

```js
const dt = Math.max(0, Math.min(.2, (ms - last) / 1000))
last = ms
const dir = Number(moving.has('left')) - Number(moving.has('right'))
for (let d = dt; d > 0; d -= 1/120) {
  game.step(Math.min(d, 1/120), dir)
}
view.draw(game, false, ms/1000)
```


**PowerShell · tester les transitions**

```powershell
node --test Tests/freestyle.test.mjs Tests/fete.test.mjs
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/fete.test.mjs Tests/freestyle.test.mjs
```

Vérifie les points, le déclenchement des effets et l’unicité des réceptions.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/jeu.js, Neve-Windows/freestyle.mjs, Neve-Windows/fete.mjs.
Dans freestyle.mjs, isole la frontière begin et end du Backflip. Écris un test qui avance avec un pas irrégulier, franchit end en une mise à jour et compte impact et point. Vérifie qu’une deuxième mise à jour ne rajoute ni événement ni point. Conserve l’interface de Tour.
Environnement — DOM, requestAnimationFrame, node:test.
Livrable attendu — Clavier ou toucher + temps écoulé → score, pose et événements.
Contrôle — Le Nose press rapporte des points en restant au sol. C’est pourquoi il y a onze impacts pour douze figures. Lance le test à quatre cadences et cherche une double réception éventuelle.
```

**Résultat à contrôler** — Le Nose press rapporte des points en restant au sol. C’est pourquoi il y a onze impacts pour douze figures. Lance le test à quatre cadences et cherche une double réception éventuelle.


## 09 · Construire la caméra et le téléphone (02:14.4)

Le jeu utilise une caméra de piste et une scène distincte pour la coque. Le choix L modifie la destination du rendu, tout en conservant le même objet Tour.

- **Code** — JavaScript + GLSL
- **Dépendances** — Three.js, WebGLRenderTarget, ShaderMaterial
- **Appels** — `direction(events,seed) → renderer.setRenderTarget(target) → renderer.render(world,cam)`
- **Flux** — État du jeu et vue → texture de l’écran du téléphone ou dessin direct
- **Sources** — `Neve-Windows/camera.mjs#L8`, `Neve-Windows/telephone.js#L9`, `Neve-Windows/telephone.js#L81`, `Neve-Windows/paysage.mjs#L15`

1. Dans camera.mjs, direction(events, seed) choisit une famille de plans, le côté de l’orbite et le zoom pour chaque événement. Conserve une graine fixe en développement. Un nouveau tirage à chaque image ferait trembler le cadrage.
2. Le module calcule une correspondance entre temps réel et temps animé. timeAt ralentit l’action en vol puis rattrape le temps sans changer les 67,2 secondes de référence. Les commandes et les impacts utilisent le temps de simulation. V permet de comparer avec le panorama.
3. Dans telephone.js, rends le monde vers une texture hors écran. Rétablis ensuite la cible par défaut. Le shader GLSL oriente les coordonnées de texture et mélange le jeu avec l’interface. paysage.mjs calcule les dimensions du téléphone horizontal et le libellé de la bascule 16/9.


**JavaScript · deux cibles dans telephone.js**

```js
const target = new T.WebGLRenderTarget(1, 1, {
  samples: 2, depthBuffer: true
})
// Après dimensionnement de la cible dans le module
renderer.setRenderTarget(target)
renderer.render(world, cam)
renderer.setRenderTarget(null)
```


**GLSL · orientation dans le fragment shader**

```glsl
vec2 screenUV = vec2(1. - v.y, v.x);
vec4 img = texture2D(world, st);
```


**PowerShell · vérifier les changements de vue**

```powershell
node --test Tests/camera.test.mjs Tests/paysage.test.mjs
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/camera.test.mjs Tests/paysage.test.mjs
```

Contrôle la cadence de la caméra, le ratio et les commandes de la vue horizontale.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/camera.mjs, Neve-Windows/telephone.js, Neve-Windows/paysage.mjs.
Teste direction(events, 423) avec deux exécutions. Les paramètres de caméra doivent être reproductibles pour la même graine. Vérifie que timeAt reste croissant et que le passage téléphone vers 16/9 ne recrée pas Tour. Exécute les tests caméra et paysage.
Environnement — Three.js, WebGLRenderTarget, ShaderMaterial.
Livrable attendu — État du jeu et vue → texture de l’écran du téléphone ou dessin direct.
Contrôle — Pendant un saut, presse L deux fois. Vérifie que la partie continue, que le score est identique avant la réception et que l’écran ne s’étire pas. Le film du cours illustre les plans de la piste. Le téléphone interactif se teste dans Jouer.html.
```

**Résultat à contrôler** — Pendant un saut, presse L deux fois. Vérifie que la partie continue, que le score est identique avant la réception et que l’écran ne s’étire pas. Le film du cours illustre les plans de la piste. Le téléphone interactif se teste dans Jouer.html.


## 10 · Écrire le pilote local (02:31.2)

Le Grand Tour utilise un contrôleur déterministe dans pilote-ia.mjs. Il n’y a ni appel à un modèle distant ni clé API pendant la partie. Le module autopilote.mjs gère aussi une démonstration courte distincte.

- **Code** — JavaScript déterministe
- **Dépendances** — Tour, Math, node:test, aucune inférence externe
- **Appels** — `control(r) → {steer,press} → Tour.arm() → Tour.step()`
- **Flux** — Trajectoire et figure suivante → direction bornée et demande de préparation
- **Sources** — `Neve-Windows/pilote-ia.mjs#L5`, `Neve-Windows/freestyle.mjs#L63`, `Neve-Windows/freestyle.mjs#L103`

1. Lis r.next et calcule le temps restant avant le décollage. Projette l’index dans run de 0,46 seconde, à 30 échantillons par seconde. La colonne 7 contient l’inclinaison. L’IA réduit l’écart latéral en forêt.
2. Estime la dérive future à partir de r.drift et de la vitesse latérale r.vy. Borne steer entre −1 et +1. En vol, impose zéro pour éviter de commander un virage irréalisable.
3. Ajuste le délai de préparation selon les degrés de rotation. Le pilote retourne steer et press, puis Tour décide de l’armement et du score. Les méthodes manual() et drive() changent seulement la conduite. La touche I permet la reprise en cours de partie.


**JavaScript · lecture anticipée dans control(r)**

```js
const f = Math.min(2016, Math.round((r.t + .46) * 30))
const bend = r.data.run[f][7]
const drift = r.drift + r.vy * .14
const steer = r.air ? 0 : clamp((aim - drift) * 1.75, -1, 1)
```


**PowerShell · simulation sans GPU**

```powershell
node diagnostic.mjs
node --test Tests/ia.test.mjs
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/ia.test.mjs
```

Simule la reprise de conduite et la correction de trajectoire. Les scores restent la propriété de Tour.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/pilote-ia.mjs, Neve-Windows/freestyle.mjs.
Dans pilote-ia.mjs, compare deux anticipations, 0,35 et 0,46 seconde. Pour chaque valeur, simule la même piste avec les mêmes graines. Mesure les figures validées, la dérive et le score. Ne touche jamais à score dans le pilote. Rétablis la valeur initiale si les résultats régressent.
Environnement — Tour, Math, node:test, aucune inférence externe.
Livrable attendu — Trajectoire et figure suivante → direction bornée et demande de préparation.
Contrôle — Le programme diagnostic.mjs exécute deux courses sans navigateur. Sur l’export fourni, le Grand Tour rapporte 6 350 points et la poursuite conserve cinq protections. La trace contient le moment du contact du backflip.
```

**Résultat à contrôler** — Le programme diagnostic.mjs exécute deux courses sans navigateur. Sur l’export fourni, le Grand Tour rapporte 6 350 points et la poursuite conserve cinq protections. La trace contient le moment du contact du backflip.


## 11 · Ajouter le mode James Bombe (02:48.0)

Le modèle de poursuite a deux sorties. Le fichier .blend permet d’inspecter les objets et data/duo.gz contient les données compactes consommées par mission.js. L’atelier garde ce mode indépendant des parties classiques.

- **Code** — Python Blender + JavaScript
- **Dépendances** — bpy, mathutils, gzip, Three.js
- **Appels** — `Tour.mission() → new Chase() → Chase.step(r) → Chase.contact(r,shot)`
- **Flux** — scene.gz → duo.gz, puis trajectoire et alerte → collision, son, confettis
- **Sources** — `Neve-Windows/James/duo.py#L108`, `Neve-Windows/mission.js#L9`, `Neve-Windows/poursuite.mjs#L58`, `Neve-Windows/poursuite.mjs#L81`

1. Dans James/duo.py, le snowboardeur réutilise les premiers nœuds de scene.gz. Le sac Pack est attaché à bones[34]. Le skieur rouge dispose des pivots Skier, Torso et Aim. Si tu modifies l’ordre des nœuds du rider, vérifie cet indice et la limite de 190 éléments.
2. Dans poursuite.mjs, Chase.step(r) alterne pistolet, rafale, roquette et grenade. L’alerte fige la position visée. L’affichage suit la phase d’attaque. Une seule rafale partage le drapeau group.hurt pour éviter cinq pénalités simultanées.
3. B et N ajoutent une riposte à returns. Son arrivée interrompt une alerte en cours, mais conserve les projectiles déjà partis. contact() diminue hp, déclenche l’effet sonore et appelle throwFX pour les confettis. L’autopilote complète les commandes renvoyées par control().


**PowerShell · reconstruire les personnages dans la copie**

```powershell
& $bl -b --factory-startup --python-exit-code 1 -P James/duo.py
if ($LASTEXITCODE) { throw "Échec de duo.py" }
& $bl -b James/James-Bombe.blend --python-exit-code 1 -P James/studio.py
if ($LASTEXITCODE) { throw "Échec du rendu studio" }
npm.cmd run build
node --test Tests/james.test.mjs
```


**JavaScript · principe de la collision, Chase.contact**

```js
if (hit) {
  shot.group.hurt = true
  this.hp--
  this.hitAt = r.fxTime
  throwFX(r, 'confetti', true)
}
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/james.test.mjs
```

Contrôle les quatre équipements, la riposte, le transfert et la poursuite. studio.py ajoute l’éclairage et rend Duo.png après l’export des objets.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/James/duo.py, Neve-Windows/mission.js, Neve-Windows/poursuite.mjs.
Dans les fichiers James/duo.py, mission.js et poursuite.mjs, vérifie la correspondance entre les quatre noms d’accessoires et les événements sonores. Conserve les cinq protections. Teste une rafale qui touche plusieurs fois et une riposte tardive. Contrôle que le mode classique ne construit pas Chase.
Environnement — bpy, mathutils, gzip, Three.js.
Livrable attendu — scene.gz → duo.gz, puis trajectoire et alerte → collision, son, confettis.
Contrôle — Lance le test James puis ouvre Jouer.html#james-ia. Active le son avec M. Attends l’alerte, reprends la main avec I et compare la riposte avant et après le premier tir.
```

**Résultat à contrôler** — Lance le test James puis ouvre Jouer.html#james-ia. Active le son avec M. Attends l’alerte, reprends la main avec I et compare la riposte avant et après le premier tir.


## 12 · Générer la musique avec Sound (03:04.8)

Le connecteur Sound (AudioGen) intervient à la création. Le jeu lit ensuite des fichiers locaux. Les noms mcp__… et l’objet tools sont propres à l’environnement d’orchestration Codex de cet atelier. Un navigateur et Node seuls ne les exposent pas. Le film réemploie le morceau original Altitude. Les appels ci-dessous sont des exemples de production pour une nouvelle variante.

- **Code** — JSON du connecteur + JavaScript hôte
- **Dépendances** — Sound activé dans Codex, FFmpeg avec libmp3lame
- **Appels** — `mcp__codex_apps__sound_generate_audio → mcp__codex_apps__sound_get_audio_result`
- **Flux** — caption, seconds, sections → WAV de production → data/altitude.mp3
- **Sources** — `Neve-Windows/jeu.js#L32`, `Neve-Windows/build.cjs#L6`

1. Dans Codex avec Sound activé, colle le prompt. L’outil generate_audio prend un objet JSON. seconds est la durée en secondes, de 0,1 à 180 par incréments de 0,1. caption.description décrit le son. sections indique les repères souhaités avec start et end. Omettre transcript pour l’instrumental.
2. Si le résultat est en attente, respecte le délai fourni et consulte get_audio_result avec le task_id reçu. Récupère le WAV et conserve le fichier de continuation .dat en privé à côté du master. N’intègre au jeu ni identifiant ni donnée de continuation. Pour une extension, l’outil distinct mcp__codex_apps__sound_extend_audio prend source_state et la durée supplémentaire, avec 180 s maximum en comptant la référence.
3. Écoute les raccords à 14,5 et 81,7 s. Depuis Neve-Windows, place une copie validée sous nouvelle-musique.wav. ffprobe lit sa durée. FFmpeg crée un MP3 stéréo à 48 kHz. Remplace les deux MP3 dans ta copie de l’atelier uniquement. Altitude.mp3 sert de référence aux tests et data/altitude.mp3 est embarqué par le compilateur.


**JSON · arguments de mcp__codex_apps__sound_generate_audio**

```json
{
  "seconds": 81.7,
  "caption": {
    "description": "Électro alpine instrumentale originale, 124 BPM, sans voix ni bruitage.",
    "instruments": ["synthétiseur", "basse", "batterie"]
  },
  "sections": [
    {"start": 0, "end": 14.5, "description": "Motif léger et montée progressive."},
    {"start": 14.5, "end": 73, "description": "Batterie précise et basse régulière."},
    {"start": 73, "end": 81.7, "description": "Ouverture puis raccord au premier motif."}
  ]
}
```


**JavaScript · environnement Codex, hors Node et navigateur**

```js
// args contient l’objet JSON précédent.
const resultat = await tools.mcp__codex_apps__sound_generate_audio(args)
// Uniquement en cas de réponse pending, après le délai indiqué.
// taskId désigne le champ task_id reçu.
const suivi = await tools.mcp__codex_apps__sound_get_audio_result({
  task_id: taskId
})
```


**PowerShell · après validation du nouveau WAV**

```powershell
ffprobe -v error -show_entries stream=codec_name,sample_rate,channels,duration -of json nouvelle-musique.wav
ffmpeg -n -i nouvelle-musique.wav -ar 48000 -ac 2 -c:a libmp3lame -b:a 224k nouvelle-musique.mp3
if ($LASTEXITCODE) { throw "Encodage incomplet" }
Copy-Item nouvelle-musique.mp3 data/altitude.mp3 -Force
Copy-Item nouvelle-musique.mp3 Altitude.mp3 -Force
npm.cmd run build
npm.cmd test
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
ffprobe -v error -show_entries stream=codec_name,sample_rate,channels,duration -of json data/altitude.mp3
```

Mesure le MP3 fourni avant génération. La sortie de référence est stéréo, 48 000 Hz, 81,7 s.


**Prompt de développement**

```text
Utilise Sound avec mcp__codex_apps__sound_generate_audio. Génère une seule musique instrumentale originale de 81,7 secondes pour une descente de snowboard. Synthétiseur clair et basse ronde à 124 BPM. Introduction légère jusqu’à 14,5 s. Ajoute une batterie précise au départ, ouvre le timbre vers 73 s pour le saut final et reviens au motif initial à 81,7 s. Sans chant ni bruitages. Contrôle le WAV avec ffprobe et signale tout écart de durée avant de remplacer les ressources.
Garde les données de continuation en privé. Retourne la durée mesurée, le format et les éventuels défauts audibles.
```

**Résultat à contrôler** — Écoute la piste déjà intégrée avant toute substitution. Le modèle ne garantit ni une transition à l’image près ni deux prises identiques. Vérifie la durée décodée et écoute la boucle sur deux lectures.


## 13 · Construire la banque de bruitages (03:21.6)

Même connecteur, autre type de contenu. Demande une ambiance ou un geste par prise. Garde les essais hors de data. Le film fait entendre douze extraits successifs. Les lecteurs du guide donnent accès aux sons du jeu.

- **Code** — JSON du connecteur + PowerShell
- **Dépendances** — Sound, ffmpeg, ffprobe, PCM 16 bits pour l’essai
- **Appels** — `mcp__codex_apps__sound_generate_audio → ffmpeg -af → ffprobe`
- **Flux** — Un geste par description → un WAV par clé du moteur
- **Sources** — `Neve-Windows/jeu.js#L257`, `Neve-Windows/poursuite.mjs#L114`, `Neve-Windows/fete.mjs#L55`

1. Génère vent, glisse et carre séparément avec un niveau constant aux deux extrémités. Pour un effet court, précise l’attaque et la décroissance. Un seul choc doit produire un seul transitoire au début du WAV.
2. Les autres clés sont saut, salto, impact, bravo, clic, point et vol. Pour la poursuite, distingue pistolet, rafale, roquette, grenade et explosion. La rafale est un seul enregistrement de cinq impulsions. grenade correspond au lancer et explosion au contact. Les cinq sons de riposte sont détaillés au chapitre 18.
3. Dans silencedetect, n fixe le seuil et d la durée minimale du silence. atrim coupe le préambule puis asetpts remet le temps à zéro. Adapte les bornes après mesure. Le bloc travaille sur le WAV inclus et produit un essai à côté du jeu, sans modifier la ressource active. L’option -n protège un éventuel essai existant.


**JSON · appel indépendant pour un impact**

```json
{
  "seconds": 1.1,
  "caption": {
    "description": "Une réception de snowboard sur neige compacte, au premier plan. Choc bref dès le début, petits grains feutrés puis silence. Sans musique ni voix."
  }
}
```


**JSON · deuxième appel pour une boucle**

```json
{
  "seconds": 6.0,
  "caption": {
    "description": "Glissement continu de semelle sur neige fraîche, proche de la planche. Intensité et texture constantes aux extrémités. Boucle sans virage, choc, musique ni voix."
  }
}
```


**PowerShell · analyse et coupe d’essai**

```powershell
ffmpeg -hide_banner -i data/impact.wav -af "silencedetect=n=-45dB:d=0.03" -f null NUL
ffmpeg -n -i data/impact.wav -af "atrim=start=0:end=0.95,asetpts=PTS-STARTPTS,afade=t=out:st=0.87:d=0.08" -ar 48000 -ac 2 -c:a pcm_s16le impact-essai.wav
ffprobe -v error -show_entries stream=sample_rate,channels,duration -of json impact-essai.wav
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Get-ChildItem data -Filter *.wav
```

Inventorie les prises disponibles. Vérifie le nom de base et conserve l’extension .wav en minuscules.


**Prompt de développement**

```text
Dans Sound, appelle mcp__codex_apps__sound_generate_audio pour une réception de snowboard de 1,1 seconde. Caméra à 80 cm des fixations, neige tassée, attaque immédiate et grave, petite gerbe granuleuse qui retombe avant la fin. Aucun autre choc, pas de vent, pas de musique ni de public. Vérifie le début du WAV avec silencedetect. Montre les bornes de coupe et conserve l’original.
Garde les données de continuation en privé. Retourne la durée mesurée, le format et les éventuels défauts audibles.
```

**Résultat à contrôler** — Après écoute, remplace le WAV de même nom dans data puis recompile. Le fichier impact-essai.wav doit durer 0,95 s. L’ajout d’un fichier JSON ou .dat dans data introduirait un format non géré dans la compilation.


## 14 · Synchroniser le moteur Web Audio (03:38.4)

Distingue la position dans le morceau, le temps de simulation et l’horloge de sortie audio. Le navigateur peut lancer le jeu en sourdine sans interaction préalable.

- **Code** — JavaScript Web Audio
- **Dépendances** — AudioContext, OfflineAudioContext, GainNode, AudioBufferSourceNode
- **Appels** — `decodeAudioData() → createBufferSource() → connect() → start(when,offset)`
- **Flux** — Buffer décodé et horloge → gain individuel → gain général → limiteur → destination
- **Sources** — `Neve-Windows/jeu.js#L274`, `Neve-Windows/jeu.js#L147`, `Neve-Windows/jeu.js#L32`, `Neve-Windows/jeu.js#L257`

1. Dans init(), un OfflineAudioContext décode les WAV et le MP3 avec decodeAudioData. Au clic sur un écusson, unlock() crée ou réactive l’AudioContext. Le gain général alimente un limiteur puis la sortie. runSounds() évite de dupliquer les trois boucles de fond.
2. Pendant l’intro, film.onplaying transmet film.currentTime à playMusic(). À la fin, beginSlope() reprend au décalage 14.5 + game.elapsed. Le premier paramètre de start est l’instant de lecture dans le contexte, le second est la position dans le morceau. Le modulo conserve le décalage dans les bornes du buffer.
3. fullRun passe sound au constructeur de Tour. À la réception, step émet impact une fois. Crée une nouvelle source pour chaque écoute, réutilise le buffer décodé et déconnecte le nœud terminé. En pause, suspends le contexte.


**JavaScript · lecture ponctuelle, extrait pédagogique**

```js
const src = audio.createBufferSource()
const gain = audio.createGain()
src.buffer = buffers.impact
src.connect(gain)
gain.connect(master)
src.onended = () => { src.disconnect(); gain.disconnect() }
src.start()
```


**JavaScript · source musicale distincte dans playMusic(offset)**

```js
const src = audio.createBufferSource()
src.buffer = buffers.altitude
src.loop = true
src.connect(mix)
mix.connect(master)
src.start(0, offset % src.buffer.duration)
```


**PowerShell · comparer les temps**

```powershell
node diagnostic.mjs
node --test Tests/freestyle.test.mjs Tests/camera.test.mjs
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node diagnostic.mjs
```

Teste les événements du moteur en mémoire. La sortie de la carte audio doit être écoutée indépendamment.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/jeu.js.
Trace film.onplaying, beginSlope, playMusic, Tour.step et sound. Compare le temps du backflip et l’émission de impact avec un pas de 1/120 s. Ignore les impacts de riposte en choisissant le Grand Tour sans poursuite. Teste ensuite pause, reprise et bascule en mode téléphone. Rapporte séparément l’écart simulé et la latence audio mesurable.
Environnement — AudioContext, OfflineAudioContext, GainNode, AudioBufferSourceNode.
Livrable attendu — Buffer décodé et horloge → gain individuel → gain général → limiteur → destination.
Contrôle — node diagnostic.mjs observe le contact à 42,958 s pour 42,950 s visées, soit moins de 8,34 ms dans la simulation. La latence de la carte son et du navigateur s’ajoute à cette mesure. Vérifie à l’écoute en coupant la musique avec ♫.
```

**Résultat à contrôler** — node diagnostic.mjs observe le contact à 42,958 s pour 42,950 s visées, soit moins de 8,34 ms dans la simulation. La latence de la carte son et du navigateur s’ajoute à cette mesure. Vérifie à l’écoute en coupant la musique avec ♫.


## 15 · Recompiler et contrôler la livraison (03:55.2)

Pour changer le jeu, reconstruis le HTML après toute modification de code, de scène ou de son. Pour produire une vidéo de la piste, recalcule également les images.

- **Code** — PowerShell + tests ES modules
- **Dépendances** — node:test, node:assert/strict, node:zlib, FFmpeg pour le film
- **Appels** — `npm.cmd run build → npm.cmd test → node verifier.mjs → node diagnostic.mjs`
- **Flux** — Export compilé → contrôles de structure et simulation avec journal
- **Sources** — `Neve-Windows/diagnostic.mjs#L10`, `Neve-Windows/verifier.mjs#L18`, `Neve-Windows/Tests/freestyle.test.mjs#L17`, `Neve-3D/Freestyle/assemblage.py#L2`

1. Depuis Neve-Windows, lance la compilation et les tests. Les 90 tests sont ceux du jeu. diagnostic.mjs et verifier.mjs sont deux contrôles complémentaires. Le premier fait jouer le moteur, le second vérifie l’export et les deux HTML.
2. Teste Classique, I, L, V, P et M, puis le lancement automatique et James Bombe. Sur la poursuite, vérifie B et N. Attends que la piste soit chargée. Si une ancienne version persiste, ouvre le fichier fraîchement compilé. Le serveur facultatif écoute uniquement sur la machine locale.
3. Pour le film Blender, commence par une pose. Le mode movie parcourt les indices 0 à 4 031 par pas de 1 avec 10 échantillons de rendu. Travaille avec un dossier frames neuf, car atelier.py réutilise les JPEG existants. titres.py génère les sous-titres ASS puis assemblage.py assemble les images et le son avec FFmpeg.


**PowerShell · validation depuis Neve-Windows**

```powershell
npm.cmd run build
if ($LASTEXITCODE) { throw "Compilation interrompue" }
npm.cmd test
if ($LASTEXITCODE) { throw "Tests en échec" }
node verifier.mjs
node diagnostic.mjs
```


**PowerShell · serveur facultatif, arrêt par Ctrl+C**

```powershell
python Tests/serveur.py 48279
# Ouvrir http://127.0.0.1:48279/Jouer.html
```


**PowerShell · rendu de contrôle**

```powershell
Push-Location ..\Neve-3D\Freestyle
New-Item -ItemType Directory -Force tests | Out-Null
& $bl -b --factory-startup --python-exit-code 1 -P atelier.py -- small 42.15
Pop-Location
```


**PowerShell · film complet facultatif après le chapitre 6**

```powershell
Push-Location ..\Neve-3D\Freestyle
try {
  New-Item -ItemType Directory -Force frames,tests | Out-Null
  python titres.py
  if ($LASTEXITCODE) { throw "Erreur de titrage" }
  & $bl -b --factory-startup --python-exit-code 1 -P atelier.py -- movie 0 4032 1 10
  if ($LASTEXITCODE) { throw "Erreur de rendu" }
  python assemblage.py
} finally { Pop-Location }
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
npm.cmd test
```

Le script de package.json lance node --test Tests/*.test.mjs. Conserve le code de sortie et le nombre de tests réussis.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/diagnostic.mjs, Neve-Windows/verifier.mjs, Neve-Windows/Tests/freestyle.test.mjs, Neve-3D/Freestyle/assemblage.py.
Dans une copie vierge du kit, exécute npm ci, npm run build, npm test, node verifier.mjs et node diagnostic.mjs. Distingue les résultats des contrôles de fichiers, les tests de simulation et les essais manuels. Si un résultat manque, donne sa commande exacte. Ne publie rien et ne modifie pas les originaux.
Environnement — node:test, node:assert/strict, node:zlib, FFmpeg pour le film.
Livrable attendu — Export compilé → contrôles de structure et simulation avec journal.
Contrôle — Les pages Jouer.html et Autopilote.html contiennent leurs ressources. Neve-Grand-Tour.mp4 est le film de piste. L’introduction est fournie déjà montée. Le rendu intégral est facultatif. L’atelier a été vérifié avec un rendu de contrôle, le nouvel export et les tests du moteur.
```

**Résultat à contrôler** — Les pages Jouer.html et Autopilote.html contiennent leurs ressources. Neve-Grand-Tour.mp4 est le film de piste. L’introduction est fournie déjà montée. Le rendu intégral est facultatif. L’atelier a été vérifié avec un rendu de contrôle, le nouvel export et les tests du moteur.


## 16 · Texturer la montagne (04:12.0)

Trois niveaux de détail permettent de conserver une piste lisible quand la caméra tourne.

- **Code** — JavaScript + GLSL
- **Dépendances** — Three.js, WebGL 2, JPEG, WebP avec alpha
- **Appels** — `alpes → nursery → plume → snowfall`
- **Flux** — Panoramas et branche → relief, sapins et neige
- **Sources** — `Neve-Windows/alpin.js#L8`, `Neve-Windows/relief.mjs#L7`, `Neve-Windows/rameaux.js#L23`, `Neve-Windows/flocons.js#L6`

1. Relie glacier.jpg et aiguilles.jpg au ciel orienté par la caméra. escarpment ajoute le relief proche et crystals la texture de la piste. Pour refaire un fond, donne à image_gen__imagegen le prompt « Panorama alpin enneigé, crêtes rocheuses détaillées, ciel bleu, lumière latérale, horizon dégagé, sans personnage, texte ni interface ».
2. Conserve la transparence de branche.webp. variety déduit hauteur, largeur et angle de la position. snowCover règle la charge des branches sans déplacer les troncs entre deux images.
3. Compare la vue téléphone et le 16/9 depuis la même descente. Observe les trois formes de flocons et vérifie que les sapins proches ne cachent pas le rider. Le test des fichiers complète cette inspection visuelle.


**PowerShell · inspecter les trois ressources**

```powershell
foreach ($f in 'glacier.jpg','aiguilles.jpg','branche.webp') {
  ffprobe -v error -show_entries stream=width,height,pix_fmt "data/$f"
}
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/alpes.test.mjs
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/alpin.js, Neve-Windows/relief.mjs, Neve-Windows/rameaux.js, Neve-Windows/flocons.js.
Crée des variantes de sapins à partir de la branche existante. Garde la largeur maximale de 0,83 dans le couloir, la position fixe en changeant de caméra et trois familles de flocons. Compare le coût du rendu à 30 et 60 i/s.
Environnement — Three.js, WebGL 2, JPEG, WebP avec alpha.
Livrable attendu — Panoramas et branche → relief, sapins et neige.
Contrôle — Vérifie les huit silhouettes, le profil des versants et les données embarquées dans les deux HTML.
```

**Résultat à contrôler** — Vérifie les huit silhouettes, le profil des versants et les données embarquées dans les deux HTML.


## 17 · Synchroniser tir et esquive (04:28.8)

Le moteur décide du contact. Le rendu peut changer de style sans modifier la règle de collision.

- **Code** — JavaScript + Three.js
- **Dépendances** — Three.js, Web Audio, node:test
- **Appels** — `Chase.step → contact → action → flyby`
- **Flux** — Alerte → projectile → impact ou esquive
- **Sources** — `Neve-Windows/distance.mjs#L20`, `Neve-Windows/distance.mjs#L8`, `Neve-Windows/James/duo.py#L116`, `Neve-Windows/accessoires.js#L6`, `Neve-Windows/action.js#L48`, `Neve-Windows/evasion.mjs#L11`, `Neve-Windows/poursuite.mjs#L58`

1. Dans James/duo.py, construis les quatre accessoires et conserve roughness et metallic dans finishes. mission.js lit ces coefficients et monte les objets sur Aim. Les modèles en vol restent dans accessoires.js. La visée fige la voie au début de l’alerte. L’objet p contient le départ et le temps de vol du projectile.
2. Lis fxTime au lieu de compter les images. Pour la grenade, la hauteur suit une parabole. La balle reste proche de sa ligne de visée. Le test vérifie les extrémités.
3. Garde les particules hors du calcul des dégâts. Vérifie le coup direct, la rafale, l’esquive latérale et le salto. Les traînées s’atténuent au freinage. Dans distance.mjs, pursue calcule la vitesse du skieur et son écart. blastResponse ralentit le rider touché ou le poursuivant lors d’une esquive.


**JavaScript · calcul de l’avancement dans action.js**

```js
const u = clamp((t - p.start) / p.weapon.flight)
const height = arc(p.weapon.key, u)
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/evasion.test.mjs Tests/james.test.mjs
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/distance.mjs, Neve-Windows/James/duo.py, Neve-Windows/accessoires.js, Neve-Windows/action.js, Neve-Windows/evasion.mjs, Neve-Windows/poursuite.mjs.
Modifie uniquement la traînée dans action.js. Vérifie que le groupe de cinq tirs ne coûte jamais plus d’une protection. Montre la différence entre les horloges de rendu et de simulation et donne les tests exécutés.
Environnement — Three.js, Web Audio, node:test.
Livrable attendu — Alerte → projectile → impact ou esquive.
Contrôle — Un seul dégât par rafale, un passage stéréo par esquive réussie et aucune réinitialisation en reprenant les commandes.
```

**Résultat à contrôler** — Un seul dégât par rafale, un passage stéréo par esquive réussie et aucune réinitialisation en reprenant les commandes.


## 18 · Faire chuter le skieur (04:45.6)

Écoute d’abord les sons isolés. Dans la vidéo, la boule de neige et la banane se déclenchent au début des deux premiers blocs.

- **Code** — JavaScript + Python
- **Dépendances** — FFmpeg, Python standard, Web Audio, Sound pour une nouvelle prise
- **Appels** — `Chase.toss → knockDown → stepFall → debris`
- **Flux** — Lancer → chute → écart en mètres → retour
- **Sources** — `Neve-Windows/poursuite.mjs#L40`, `Neve-Windows/chute.mjs#L7`, `Neve-Windows/chute.mjs#L28`, `Neve-Windows/gerbe.js#L7`, `Neve-Windows/cascade.mjs#L7`, `Neve-Windows/cascade.mjs#L29`, `Neve-Windows/projections.js#L73`, `Neve-Windows/James/riposte.py#L14`

1. N lance une boule. Le son jetNeige part immédiatement, pouf marque le choc et chute suit au contact du sol. Le skieur se relève en 2,35 s après le choc.
2. B lance la banane. La glissade précède la chute. Compte 3,22 s avant la reprise. La prise de neuf secondes se trouve dans Musique. Les coupes de riposte.py correspondent à cette prise précise.
3. À chaque saut réussi, shower crée les fruits. advanceFruit calcule leur trajectoire, puis compare leur position au casque et aux skis. projections.js dessine exactement ces coordonnées. Une salve donne au plus 100 points. Observe la caméra qui recule. stepFall conserve la position du skieur en retard. Elle avance moins vite pendant la chute. Les tirs reprennent une fois le retard rattrapé.


**PowerShell · redécouper la prise incluse puis réintégrer**

```powershell
python James/riposte.py
if ($LASTEXITCODE) { throw "Découpe audio" }
npm.cmd run build
node --test Tests/chute.test.mjs Tests/distance.test.mjs
```


**PowerShell · rendu de contrôle des accessoires depuis Neve-Windows**

```powershell
& $bl -b James/James-Bombe.blend --python-exit-code 1 -P James/collection.py
Start-Process James/Accessoires.png
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
node --test Tests/chute.test.mjs Tests/distance.test.mjs
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/poursuite.mjs, Neve-Windows/chute.mjs, Neve-Windows/gerbe.js, Neve-Windows/cascade.mjs, Neve-Windows/projections.js, Neve-Windows/James/riposte.py.
Fais jouer une poursuite, lance une boule puis une banane. Journalise fxTime, f.x et r.x. Vérifie la durée jusqu’au redressement et prouve que le joueur ne ralentit pas au contact.
Environnement — FFmpeg, Python standard, Web Audio, Sound pour une nouvelle prise.
Livrable attendu — Lancer → chute → écart en mètres → retour.
Contrôle — Contrôle l’interruption d’une rafale, les deux temps de récupération et le retour progressif. Les sons ne doivent pas doubler quand on martèle le bouton.
```

**Résultat à contrôler** — Contrôle l’interruption d’une rafale, les deux temps de récupération et le retour progressif. Les sons ne doivent pas doubler quand on martèle le bouton.


## 19 · Boucler sur les vérifications (05:02.4)

Repars de Neve-Windows. Quand un contrôle échoue, corrige sa cause et relance toute la boucle. Ne coche les observations manuelles qu’après les avoir vues.

- **Code** — JavaScript Node.js
- **Dépendances** — npm, node:test, assert, crypto, child_process
- **Appels** — `npm run controle → build → tests → vérification → diagnostic`
- **Flux** — Sources et 26 fiches → deux copies vérifiées et controle.json
- **Sources** — `Neve-Windows/livrer.mjs#L8`, `Neve-Windows/livrer.mjs#L16`, `Neve-Windows/verifier.mjs#L4`, `Neve-Windows/diagnostic.mjs#L10`

1. Installe le verrou npm au premier passage ou après un changement de dépendance. livrer.mjs interrompt la préparation sur erreur. L’ancien reçu reste historique en cas d’échec.
2. Utilise les 90 tests comme référence de cette édition. Vérifie aussi les deux simulations. Le Grand Tour doit atteindre 6 350 points et douze figures. Contrôle les repères de chaque fiche.
3. Lance chacun des trois modes. Vérifie la pause, la reprise, le son, le changement de vue et les deux ripostes. Note ce que tu observes, puis coche la fiche. Si tu as modifié une source citée, révise son repère dans interfaces.json.


**PowerShell · boucle locale reproductible**

```powershell
npm.cmd ci
if ($LASTEXITCODE) { throw "Installation incomplète" }
npm.cmd run controle
if ($LASTEXITCODE) { throw "Corriger puis relancer le contrôle" }
Get-Content ../controle.json
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
npm.cmd run controle
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/livrer.mjs, Neve-Windows/verifier.mjs, Neve-Windows/diagnostic.mjs.
Exécute le contrôle depuis un dossier extrait. Pour le premier échec, fournis fichier, cause, correctif minimal puis le journal du second passage. Liste les actions qui exigent un écran, un appareil ou un compte.
Environnement — npm, node:test, assert, crypto, child_process.
Livrable attendu — Sources et 26 fiches → deux copies vérifiées et controle.json.
Contrôle — Vérifie le code de sortie. Le reçu doit dater de cette exécution. Les contrôles de contenu ne prouvent ni la qualité visuelle ni la compilation iOS.
```

**Résultat à contrôler** — Vérifie le code de sortie. Le reçu doit dater de cette exécution. Les contrôles de contenu ne prouvent ni la qualité visuelle ni la compilation iOS.


## 20 · Préparer le site jouable (05:19.2)

La cible Web se limite à dist/index.html. Le même fichier contient les modèles, les sons et l’introduction. Vérifie son contenu avant tout envoi.

- **Code** — PowerShell + Node.js
- **Dépendances** — Node.js, Python 3, navigateur WebGL 2
- **Appels** — `copyFileSync → createHash → http.server`
- **Flux** — Jouer.html → dist/index.html
- **Sources** — `Neve-Windows/livrer.mjs#L35`, `Neve-Windows/livrer.mjs#L39`, `Neve-Windows/build.cjs#L11`

1. Après le chapitre 19, ouvre dist. Les scripts, les masters et les fichiers de travail doivent rester hors de ce dossier. Le code embarqué sera accessible au public. Aucun secret ne doit y figurer.
2. Lance le serveur dans une première fenêtre. Dans la seconde, demande la racine du site. La réponse doit être la page jouable et la comparaison doit renvoyer True.
3. Recharge sur la machine locale, contrôle les erreurs et lance James Bombe. Une fois la page chargée, coupe le réseau externe et teste la descente. Ce serveur ne publie rien sur Internet.


**PowerShell · première fenêtre puis seconde fenêtre**

```powershell
# Première fenêtre depuis Neve-Windows
python -m http.server 48290 --bind 127.0.0.1 --directory dist

# Deuxième fenêtre depuis Neve-Windows
Start-Process 'http://127.0.0.1:48290/'
Invoke-WebRequest http://127.0.0.1:48290/ -OutFile essai.html
(Get-FileHash essai.html).Hash -eq (Get-FileHash Jouer.html).Hash
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Get-ChildItem dist -File | Select-Object Name,Length
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/livrer.mjs, Neve-Windows/build.cjs.
Prépare le dossier statique, démarre le serveur sur la boucle locale et compare le SHA-256 servi avec celui du reçu. N’expose ni projet, ni sources de travail, ni prises privées. Donne l’URL locale.
Environnement — Node.js, Python 3, navigateur WebGL 2.
Livrable attendu — Jouer.html → dist/index.html.
Contrôle — Un seul fichier index.html doit apparaître. Arrête le serveur avec Ctrl+C.
```

**Résultat à contrôler** — Un seul fichier index.html doit apparaître. Arrête le serveur avec Ctrl+C.


## 21 · Déployer avec Netlify (05:36.0)

Exemple de publication volontaire. Les commandes de ce chapitre envoient le jeu sur Internet. Exécute-les seulement si les ressources peuvent être diffusées et si tu as choisi le bon site.

- **Code** — PowerShell + Netlify CLI
- **Dépendances** — Compte Netlify, droits sur le site, réseau, Node.js compatible avec la CLI
- **Appels** — `netlify status → deploy --dir=dist → deploy --prod`
- **Flux** — Dossier public → URL d’essai → site HTTPS
- **Sources** — `Neve-Windows/livrer.mjs#L38`, `Neve-Windows/livrer.mjs#L42`

1. Crée un site dans le tableau de bord si nécessaire. Authentifie la CLI puis relie le dossier au site souhaité. Vérifie son nom et son équipe avant tout transfert.
2. Vérifie le poids du fichier face aux limites du service et du forfait. Teste le chargement à froid sur mobile, les gestes et le son à la première interaction. Un échec de transfert bloque la mise en production.
3. Après accord explicite, ajoute --prod à la commande précédente. En cas de régression, dans Deploys sélectionne le dernier déploiement sain, choisis Publish Deploy et vérifie à nouveau l’URL publique.


**PowerShell · étapes distantes à déclencher séparément**

```powershell
# Ouvrir un compte ou projet de test choisi à l’avance
npm.cmd install --global netlify-cli
netlify.cmd login
netlify.cmd link
netlify.cmd status

# Envoie une préversion, qui peut être accessible par son URL
netlify.cmd deploy --dir=dist
# Après vérification du site, de la préversion et des droits
netlify.cmd deploy --dir=dist --prod
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Get-FileHash dist/index.html -Algorithm SHA256
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis Neve-Windows/livrer.mjs.
Décris le déploiement du dossier dist vers un site Netlify déjà choisi. Sépare la connexion, la prévisualisation, la publication après validation et le retour arrière. Ne lance aucune commande réseau.
Environnement — Compte Netlify, droits sur le site, réseau, Node.js compatible avec la CLI.
Livrable attendu — Dossier public → URL d’essai → site HTTPS.
Contrôle — Ce contrôle reste local. Pour la diffusion, compare la version jouée au reçu et garde l’identifiant du déploiement précédent.
```

**Résultat à contrôler** — Ce contrôle reste local. Pour la diffusion, compare la version jouée au reçu et garde l’identifiant du déploiement précédent.


## 22 · Embarquer le jeu dans iOS (05:52.8)

Cette variante de l’atelier utilise SwiftUI et WebKit. Elle ouvre la version WebGL hors ligne dans une vue native. Le projet SwiftUI historique reste séparé.

- **Code** — Swift + SwiftUI
- **Dépendances** — Xcode sur Mac, iOS 17 ou supérieur pour cette cible, WebKit, WebGL 2
- **Appels** — `Bundle.main.url → makeUIView → WKWebView.loadFileURL`
- **Flux** — Jouer.html → copie locale dans iOS/Neve → ressource de Neve.app
- **Sources** — `iOS/Neve/NeveApp.swift#L5`, `iOS/Neve/NeveApp.swift#L23`, `iOS/Neve/NeveApp.swift#L29`, `iOS/Neve.xcodeproj/project.pbxproj#L75`

1. Le contrôle local place la page dans iOS/Neve. Ouvre iOS/Neve.xcodeproj. Dans Build Phases, vérifie la présence de Jouer.html et du catalogue d’icônes dans Copy Bundle Resources.
2. NeveApp résout le chemin avec Bundle.main. makeUIView configure la vidéo intégrée et limite l’accès au fichier. updateUIView ne relance pas le jeu à chaque changement de vue.
3. Teste sur iPhone et iPad réels, particulièrement la mémoire du HTML autonome, la décompression gzip, le passage en arrière-plan et la reprise du son. Si le jeu reste noir, inspecte la console WebKit et vérifie WebGL 2 avant de soumettre.


**Swift · extrait de makeUIView dans NeveApp.swift**

```swift
let config = WKWebViewConfiguration()
config.allowsInlineMediaPlayback = true
let view = WKWebView(frame: .zero, configuration: config)
view.loadFileURL(url, allowingReadAccessTo: url)
return view
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Get-FileHash Jouer.html,../iOS/Neve/Jouer.html
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis iOS/Neve/NeveApp.swift, iOS/Neve.xcodeproj/project.pbxproj.
Inspecte le schéma Neve et sa phase Copy Bundle Resources. Vérifie que le jeu est chargé une fois depuis le bundle et que la navigation SwiftUI ne réinitialise pas le score. Liste les essais physiques manquants.
Environnement — Xcode sur Mac, iOS 17 ou supérieur pour cette cible, WebKit, WebGL 2.
Livrable attendu — Jouer.html → copie locale dans iOS/Neve → ressource de Neve.app.
Contrôle — Après le chapitre 19, les empreintes des pages doivent être identiques. Copie ensuite tout le dossier iOS sur le Mac. La compilation reste à réaliser.
```

**Résultat à contrôler** — Après le chapitre 19, les empreintes des pages doivent être identiques. Copie ensuite tout le dossier iOS sur le Mac. La compilation reste à réaliser.


## 23 · Compiler et lancer sur Mac (06:09.6)

Ouvre Terminal dans le dossier iOS qui contient Neve.xcodeproj. Le script s’arrête sur erreur. Sélectionne un appareil installé dans la liste renvoyée par simctl.

- **Code** — Shell macOS + Swift
- **Dépendances** — Mac, Xcode sélectionné dans les outils de ligne de commande, runtime iOS installé
- **Appels** — `xcodebuild → simctl install → simctl launch`
- **Flux** — Cible Debug → Neve.app → capture du simulateur
- **Sources** — `iOS/simuler.sh#L7`, `iOS/simuler.sh#L12`, `iOS/simuler.sh#L13`

1. Dans Xcode, installe un runtime compatible si la liste est vide. Recopie l’UDID du simulateur dans la variable. Un nom commercial seul peut désigner plusieurs appareils.
2. Le script choisit la destination, impose un dossier Derived Data local et vérifie que le binaire contient la page. Si la compilation échoue, traite la première erreur du journal puis relance.
3. Attends le menu, lance les trois modes et capture l’écran. Recommence sur iPad. Pour les performances, le son et les commandes simultanées, confirme ensuite sur matériel réel.


**Terminal macOS · depuis iOS**

```bash
xcodebuild -version
xcodebuild -list -project Neve.xcodeproj
xcrun simctl list devices available
# Remplace la valeur par l’identifiant d’un iPhone affiché
UDID="IDENTIFIANT_DU_SIMULATEUR"
bash simuler.sh "$UDID"
# Attends que la piste soit réellement visible
xcrun simctl io "$UDID" screenshot piste.png
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Get-Content ../iOS/simuler.sh
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis iOS/simuler.sh.
Depuis iOS sur Mac, liste les destinations disponibles. Utilise le simulateur choisi, construis en Debug, inspecte le bundle, lance le jeu, puis garde une capture du menu et relève les erreurs. Ne signe et ne publie rien.
Environnement — Mac, Xcode sélectionné dans les outils de ligne de commande, runtime iOS installé.
Livrable attendu — Cible Debug → Neve.app → capture du simulateur.
Contrôle — Windows peut lire le script. Sur Mac, vérifie BUILD SUCCEEDED, le lancement puis la capture réelle du menu.
```

**Résultat à contrôler** — Windows peut lire le script. Sur Mac, vérifie BUILD SUCCEEDED, le lancement puis la capture réelle du menu.


## 24 · Signer et archiver la version (06:26.4)

La signature de distribution repose sur l’équipe Apple Developer. Le nom dev.neve.atelier est un exemple. Utilise l’identifiant enregistré pour ton application.

- **Code** — Xcode + Terminal macOS
- **Dépendances** — Apple Developer Program, compte autorisé, identifiant d’app explicite, SDK accepté par Apple
- **Appels** — `Signing & Capabilities → xcodebuild archive → Organizer`
- **Flux** — Cible Release → archive signée locale → validation
- **Sources** — `iOS/Neve.xcodeproj/project.pbxproj#L114`, `iOS/Neve.xcodeproj/project.pbxproj#L117`, `iOS/Neve.xcodeproj/project.pbxproj#L125`

1. Sélectionne la cible Neve, renseigne Team et remplace l’identifiant exemple dans Debug et Release. Active la signature automatique et teste sur un appareil lié. Vérifie l’icône 1024 px du catalogue.
2. Dans General, fixe la version publique et un numéro de build inédit. Vérifie les exigences SDK en vigueur sur le site Apple. La cible minimale iOS 17 ne détermine pas le SDK de compilation.
3. Utilise une destination iOS générique, pas le simulateur. Dans Organizer, sélectionne l’archive et lance Validate App. Corrige les alertes de signature, d’icônes et de ressources avant tout envoi.


**Terminal macOS · après configuration de la cible dans Xcode**

```bash
xcodebuild -showsdks
open Neve.xcodeproj
# Après vérification de la signature et de la version
xcodebuild -project Neve.xcodeproj -scheme Neve -configuration Release \
  -destination 'generic/platform=iOS' \
  -archivePath "$PWD/build/Neve.xcarchive" archive
open build/Neve.xcarchive
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Select-String ../iOS/Neve.xcodeproj/project.pbxproj -Pattern 'VERSION|BUNDLE_IDENTIFIER|SIGN_STYLE'
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis iOS/Neve.xcodeproj/project.pbxproj.
Sur Mac, contrôle l’identifiant, l’équipe, les entitlements, la version, le numéro de build et l’icône. Prépare une archive locale uniquement. Si une permission manque, indique laquelle sans transmettre de clé.
Environnement — Apple Developer Program, compte autorisé, identifiant d’app explicite, SDK accepté par Apple.
Livrable attendu — Cible Release → archive signée locale → validation.
Contrôle — Lis version, build et identifiant dans les deux configurations. L’absence de compte configuré dans ce kit est volontaire.
```

**Résultat à contrôler** — Lis version, build et identifiant dans les deux configurations. L’absence de compte configuré dans ce kit est volontaire.


## 25 · Distribuer une bêta privée (06:43.2)

Les actions suivantes se font sur le compte Apple autorisé. Le film illustre les commandes et les états attendus. Aucun envoi n’est automatisé.

- **Code** — Xcode Organizer + App Store Connect
- **Dépendances** — Accès App Store Connect, fiche associée au bon identifiant, droits de téléversement et de test
- **Appels** — `Distribute App → App Store Connect → Upload → TestFlight`
- **Flux** — Archive validée → build traité → groupe de test
- **Sources** — `iOS/Neve.xcodeproj/project.pbxproj#L118`, `iOS/Neve.xcodeproj/project.pbxproj#L114`, `iOS/Recette.md#L9`

1. Crée la fiche avant le premier envoi avec la plateforme iOS, le nom, la langue, le Bundle ID correspondant et un SKU interne unique. Si la fiche existe, conserve-la pour les mises à jour.
2. Après accord, utilise la distribution App Store Connect et contrôle les options de signature. Attends la fin du traitement. Réponds aux questions de conformité d’après les fonctions réelles du jeu.
3. Ajoute le build à un groupe interne autorisé. Pour les externes, complète les informations de bêta et la revue demandée par Apple. Un build reste testable jusqu’à 90 jours. Garde les retours avec sa version.


**Fiche d’essai · à remplir**

```text
Modèle et version iOS =
Version publique et build =
Temps du premier chargement =
Trois modes, son, reprise et orientation =
Reproduction de l’incident =
Capture et décision =
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Get-Content ../iOS/Recette.md
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis iOS/Neve.xcodeproj/project.pbxproj, iOS/Recette.md.
Rédige un protocole TestFlight pour un iPhone et un iPad. Donne le canal, les critères de réussite, les anomalies bloquantes et les preuves à conserver. Ne téléverse rien et n’invite personne.
Environnement — Accès App Store Connect, fiche associée au bon identifiant, droits de téléversement et de test.
Livrable attendu — Archive validée → build traité → groupe de test.
Contrôle — Dans App Store Connect, vérifie l’application, la version, le numéro de build, son état de traitement et les droits du groupe.
```

**Résultat à contrôler** — Dans App Store Connect, vérifie l’application, la version, le numéro de build, son état de traitement et les droits du groupe.


## 26 · Publier et mettre à jour (07:00.0)

La mise en ligne intervient après examen et approbation par Apple. Vérifie la règle 4.2 sur la fonctionnalité minimale. Une enveloppe Web seule peut être refusée. Documente la valeur du jeu, ses contrôles tactiles et son fonctionnement hors ligne.

- **Code** — App Store Connect + Xcode
- **Dépendances** — Fiche complète, politique de confidentialité, captures iPhone et iPad, compte avec autorisation d’envoi
- **Appels** — `Add for Review → Submit for Review → publication → nouveau build`
- **Flux** — Bêta validée → fiche et soumission → suivi de version
- **Sources** — `iOS/Recette.md#L12`, `iOS/Recette.md#L16`, `Neve-Windows/livrer.mjs#L42`

1. Ajoute description, assistance, politique de confidentialité, réponses sur les données et classement d’âge en décrivant les tirs du jeu. Renseigne prix, territoires, droits des ressources, captures réelles par famille d’appareils et coordonnées de revue.
2. Sélectionne le build testé. Pour contrôler le jour de sortie, choisis la diffusion manuelle. L’ajout à la revue prépare le dossier. L’envoi pour examen est une action distincte. Après approbation, déclenche la sortie et vérifie la fiche réelle.
3. Pour corriger la version en vente, crée une version supérieure sur la même fiche et incrémente le build. Rejoue les chapitres 19 et 22 à 26. Une ancienne archive ne remplace pas automatiquement une version publiée.


**Exemple · notes à adapter après tests**

```text
Au menu, choisir James Bombe puis activer le son.
Tester N et B avec les boutons tactiles de gauche.
Vérifier la chute, l’écart affiché et la reprise du skieur.
Comparer avec la descente Classique sans poursuite.
Indiquer le build, le matériel et les limites observées.
```


**PowerShell · contrôle local dans Neve-Windows**

```powershell
Get-Content ../iOS/Recette.md -Tail 10
```

Lis le résultat de cette commande avant de passer au chapitre suivant.


**Prompt de développement**

```text
Projet Névé. Lis iOS/Recette.md, Neve-Windows/livrer.mjs.
Prépare les notes de revue et la liste des données restant à confirmer. Distingue captures réelles, droits, politique de confidentialité, classification d’âge, test hors ligne et plan de correction. N’invente aucun résultat Apple.
Environnement — Fiche complète, politique de confidentialité, captures iPhone et iPad, compte avec autorisation d’envoi.
Livrable attendu — Bêta validée → fiche et soumission → suivi de version.
Contrôle — Aucun compte Apple ni service de publication n’est sollicité par la boucle. Conserve une preuve distincte pour chaque étape distante.
```

**Résultat à contrôler** — Aucun compte Apple ni service de publication n’est sollicité par la boucle. Conserve une preuve distincte pour chaque étape distante.


## Références techniques

- [Blender · arguments de ligne de commande](https://docs.blender.org/manual/en/5.4/advanced/command_line/arguments.html)
- [Three.js · BufferGeometry](https://threejs.org/docs/pages/BufferGeometry.html)
- [esbuild · API](https://esbuild.github.io/api/)
- [Web Audio · start()](https://developer.mozilla.org/fr/docs/Web/API/AudioBufferSourceNode/start)
- [FFmpeg · filtres](https://ffmpeg.org/ffmpeg-filters.html)
- [Node.js · tests](https://nodejs.org/api/test.html)
- [Netlify · préversion et production](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
- [Netlify · rétablir un déploiement](https://docs.netlify.com/deploy/manage-deploys/manage-deploys-overview/)
- [Apple · exigences SDK en vigueur](https://developer.apple.com/support/upcoming-requirements/)
- [WebKit · chargement du fichier local](https://developer.apple.com/documentation/webkit/wkwebview/loadfileurl(_:allowingreadaccessto:))
- [Apple · créer une fiche](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app/)
- [Apple · téléverser une compilation](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/)
- [Apple · TestFlight](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/)
- [Apple · captures à préparer](https://developer.apple.com/help/app-store-connect/reference/screenshot-specifications/)
- [Apple · règles de revue, dont § 4.2](https://developer.apple.com/app-store/review/guidelines/)
- [Apple · soumettre la version](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/)
- [Apple · nouvelle version](https://developer.apple.com/help/app-store-connect/update-your-app/create-a-new-version/)

Les contrats Sound et imagegen sont ceux des outils disponibles dans Codex lors de la production. Les références Blender en ligne peuvent viser une version différente de celle validée localement.
