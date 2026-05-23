# android-root-bypass-objection

## LAB 13 — Bypass de la Détection de Root Android avec Objection

**Cours:** Sécurité des applications mobiles  
**Niveau:** Débutant  
**Plateforme:** Windows 10 + Android Emulator API 30  
**Outil principal:** Objection 1.11.0 + Frida 16.1.3

---

## Objectif

Neutraliser la détection de root d'une application Android en utilisant Objection,
un framework d'instrumentation mobile construit au-dessus de Frida. L'app cible est
OWASP UnCrackable Level 1, une application délibérément vulnérable conçue pour
l'apprentissage de la sécurité mobile.

L'objectif est atteint quand l'app s'ouvre sans afficher le popup "Root detected!
This is unacceptable. The app is now going to exit."

Usage éthique: ces techniques ne doivent être appliquées que sur des appareils et
applications que vous êtes autorisé à tester.

---

## Environnement utilisé

| Composant | Version |
|-----------|---------|
| OS | Windows 10 (10.0.19045) |
| Python | 3.12.10 |
| Frida PC | 16.1.3 |
| frida-server | 16.1.3 (android-x86_64) |
| Objection | 1.11.0 |
| ADB | 1.0.41 (37.0.0) |
| Emulateur Android | API 30 — x86_64 |
| App cible | OWASP UnCrackable Level 1 (owasp.mstg.uncrackable1) |

---

## Structure du dépôt

```
android-root-bypass-objection/
├── README.md
├── scripts/
│   └── bypass_root.js        # Script Frida utilisé en Plan B

---

## Ce qu'est Objection

Objection est une CLI Python qui automatise les tâches courantes de pentest mobile
sans avoir à écrire des scripts Frida manuellement. En une seule commande
`android root disable`, il installe tous les hooks Java nécessaires pour neutraliser
les vérifications de root les plus courantes. C'est une couche d'abstraction
au-dessus de Frida — là où le LAB 12 demandait d'écrire bypass_root.js à la main,
Objection fait tout ça en interne.

---

## Problèmes rencontrés et solutions

Ce lab a impliqué plusieurs obstacles réels documentés ici dans l'ordre où ils
se sont produits.

### Problème 1 — Incompatibilité Objection 1.12.4 avec Frida 17.x

La première installation donnait Objection 1.12.4 avec Frida 17.9.10. Chaque
tentative de `android root disable` retournait:

```
frida.InvalidOperationError: script has been destroyed
```

Cause: Objection 1.12.4 n'est pas compatible avec Frida 17.x. L'agent Objection
se détruit immédiatement après injection.

Solution: downgrader Frida et aligner les versions.

```powershell
pip uninstall frida frida-tools objection -y
pip install frida==16.1.3 frida-tools==12.3.0 objection==1.11.0
```

Télécharger ensuite le frida-server correspondant:
`frida-server-16.1.3-android-x86_64.xz` depuis
https://github.com/frida/frida/releases/tag/16.1.3

---

### Problème 2 — ModuleNotFoundError: No module named pkg_resources

Après downgrade, Objection refusait de démarrer:

```
ModuleNotFoundError: No module named 'pkg_resources'
```

Cause: Objection 1.11.0 utilise `pkg_resources` qui n'est plus inclus par défaut
dans Python 3.12.

Solution:

```powershell
pip install setuptools==69.5.1
```

---

### Problème 3 — objection.exe verrouillé par Windows

Lors de la réinstallation, Windows bloquait la mise à jour du fichier:

```
PermissionError: [WinError 32] Le processus ne peut pas accéder au fichier
car ce fichier est utilisé par un autre processus: objection.exe
```

Solution: supprimer manuellement le fichier puis réinstaller.

```powershell
Remove-Item "C:\Users\hp\AppData\Local\Programs\Python\Python312\Scripts\objection.exe" -Force
pip install --force-reinstall objection==1.11.0
pip install setuptools==69.5.1
```

---

### Problème 4 — Objection s'attache au process existant au lieu de spawner

Même avec `--startup-command "android root disable"`, l'app affichait toujours
le popup car Objection 1.11.0 s'attachait à l'app déjà lancée — trop tard pour
intercepter les checks de root qui s'exécutent au démarrage.

```
(agent) Registering job 195501. Type: root-detection-disable
# Mais l'app avait déjà détecté le root avant l'injection
```

Solution: utiliser Frida directement en mode spawn avec le script bypass_root.js
pour injecter avant le premier thread Java.

```powershell
adb shell am force-stop owasp.mstg.uncrackable1
frida -U -f owasp.mstg.uncrackable1 -l bypass_root.js
```

---

### Problème 5 — frida-server version 17.9.1 incompatible avec Frida PC 16.1.3

Le frida-server disponible localement était en 17.9.1 alors que Frida PC était
passé en 16.1.3. La connexion échouait silencieusement.

Solution: télécharger le frida-server exact correspondant à la version PC.

```powershell
adb push frida-server-16.1.3-android-x86_64 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb root
adb shell "/data/local/tmp/frida-server &"
```

---

## Implémentation finale

### Étape 1 — Vérifier les prérequis

```powershell
python --version    # 3.12.10
pip --version
adb version
adb devices         # emulator-5554 device
```

### Étape 2 — Installer les outils

```powershell
pip install frida==16.1.3 frida-tools==12.3.0 objection==1.11.0
pip install setuptools==69.5.1
frida --version     # 16.1.3
objection version   # 1.11.0
```

### Étape 3 — Déployer frida-server

```powershell
adb root
adb push frida-server-16.1.3-android-x86_64 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server &"
frida-ps -Uai
```

### Étape 4 — Installer l'app cible

```powershell
adb install UnCrackable-Level1.apk
```

### Étape 5 — Bypass avec Objection (attach)

Objection fonctionne en mode attach sur cette configuration. Il enregistre les
hooks mais l'app doit être lancée avant:

```powershell
objection --gadget owasp.mstg.uncrackable1 explore --startup-command "android root disable"
```

Log confirmant l'injection:
```
(agent) Registering job 195501. Type: root-detection-disable
```

### Étape 6 — Bypass complet avec Frida spawn (solution finale)

Pour intercepter les checks dès le premier thread Java, Frida en mode spawn
est utilisé avec un script ciblé:

```powershell
adb shell am force-stop owasp.mstg.uncrackable1
frida -U -f owasp.mstg.uncrackable1 -l bypass_root.js
```

Logs obtenus:
```
[+] Hook Build.TAGS -> release-keys
[+] Hooks Runtime.exec installés
[+] Hook System.exit installé
[+] Hook AlertDialog installé
[+] Java layer bypass installed
[+] File.exists bypass for /system/bin/su
[+] File.exists bypass for /system/xbin/su
[+] Blocked AlertDialog.show()
```

Résultat: l'app s'ouvre sans aucun popup "Root detected".
<img width="823" height="455" alt="image" src="https://github.com/user-attachments/assets/45314277-8796-48a1-a0fc-9240ae5ae485" />
<img width="492" height="787" alt="image" src="https://github.com/user-attachments/assets/576c0ec4-0057-47f8-a689-7d698b2534b7" />


---

## Ce que fait android root disable sous le capot

Quand Objection exécute `android root disable`, il installe via Frida les hooks
Java suivants:

| Vérification | Méthode hookée | Résultat renvoyé |
|-------------|---------------|-----------------|
| Tags du build | `android.os.Build.TAGS` | `release-keys` |
| Présence de su | `java.io.File.exists()` | `false` pour les chemins suspects |
| Exécution de su | `Runtime.getRuntime().exec()` | Commande neutralisée |
| Popup de blocage | `AlertDialog.show()` | Dialog bloqué avant affichage |
| Exit forcé | `System.exit()` | Appel ignoré |

Les vérifications purement natives en C/C++ (appels `open`, `access`, `stat`)
ne sont pas couvertes par Objection et nécessitent des hooks natifs Frida
supplémentaires.

---

## Différence entre Objection et Frida pur

Objection est plus rapide à utiliser pour les cas standards — une commande
suffit. Mais il s'attache à un process existant et ne supporte pas le spawn
natif dans la version 1.11.0, ce qui le rend inefficace contre les apps qui
lancent leurs checks au tout premier thread. Frida en mode spawn (`-f`) reste
la solution la plus fiable pour intercepter les vérifications précoces.

---

## Références

- Objection: https://github.com/sensepost/objection
- Frida: https://frida.re
- OWASP MASTG: https://mas.owasp.org/MASTG
- Android Platform Tools: https://developer.android.com/tools/releases/platform-tools
- Frida Releases: https://github.com/frida/frida/releases
