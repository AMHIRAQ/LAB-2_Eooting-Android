[rapport_lab_android_securite.md](https://github.com/user-attachments/files/27105936/rapport_lab_android_securite.md)
# Rapport de Lab – Sécurité Android : Rooting & Intégrité Système

**Date :** 15 janvier 2025  
**Auteur :** Alice Martin  
**Module :** Sécurité Mobile – Lab 1  
**Statut :** Données fictives – environnement de laboratoire simulé

---

## 1. Fiche périmètre

| Champ | Valeur |
|---|---|
| Application testée | ShopDemo v1.4.2 (`app-debug.apk`) |
| Support | AVD (émulateur Android Studio) – Pixel 6 API 34 |
| Version Android / API | Android 14 / API Level 34 |
| Objectif | Comprendre le rooting et ses impacts sur la sécurité système |
| Type de données | Fictives uniquement |
| Réseau | Réseau de test isolé |
| Date | 15 janvier 2025 |
| Auteur | Alice Martin |

> **Règles appliquées :** Application de test uniquement · Données fictives · Périmètre fermé

---

## 2. Définition du rooting (4 phrases)

Le **rooting** est l'obtention des privilèges super-utilisateur (uid=0, compte `root`) sur un appareil Android, l'équivalent de l'accès administrateur sur Windows ou du jailbreak sur iOS. Cette opération modifie les protections fondamentales du système : Verified Boot, SELinux, et le modèle de permissions Android sont affaiblis ou contournables. En laboratoire, l'environnement rooté est utile pour observer des artefacts système normalement inaccessibles, analyser les comportements runtime des applications et tester la robustesse du stockage face à un attaquant privilégié. Il est risqué en dehors d'un périmètre contrôlé et nécessite absolument un isolement strict, une traçabilité complète, et une remise à zéro en fin de séance.

---

## 3. Sécurité Android – Synthèse (6 lignes)

Android repose sur plusieurs couches de sécurité complémentaires. Le **sandboxing** isole chaque application dans son propre processus Linux avec un UID unique, empêchant les accès inter-applications non autorisés. Le **modèle de permissions** contrôle l'accès aux ressources sensibles (caméra, contacts, localisation) via des déclarations explicites dans le manifeste. L'**intégrité système** est garantie par des mécanismes comme dm-verity et SELinux, qui empêchent les modifications non autorisées du système de fichiers. Ces protections forment un ensemble cohérent : le rooting en affaiblit plusieurs simultanément. Source : [Android Security](https://source.android.com/docs/security)

---

## 4. Schéma – Verified Boot & Chaîne de confiance

```
┌─────────────────────────────────────────────────────────┐
│                   CHAÎNE DE CONFIANCE                   │
│                  (Chain of Trust – AVB)                 │
└─────────────────────────────────────────────────────────┘

  [ROM – Hardware Root of Trust]
           │  vérifie
           ▼
  [Bootloader] ──── clé publique OEM
           │  vérifie
           ▼
  [boot.img / vbmeta]
           │  vérifie
           ▼
  [system.img / vendor.img]
           │  vérifie
           ▼
  [Kernel + init]
           │
           ▼
  [Android Runtime (ART) + Applications]

Résultat du boot :
  ● GREEN  → système intact, signé par OEM
  ● YELLOW → bootloader déverrouillé, avertissement
  ● ORANGE → clé personnalisée, non OEM
  ● RED    → intégrité compromise, boot risqué
```

**Objectif de Verified Boot :** Garantir que le système qui démarre est exactement celui prévu par le fabricant, sans aucune modification malveillante entre les composants.

**Chain of trust :** Série de vérifications cryptographiques où chaque composant vérifie l'authenticité du suivant avant de lui transférer le contrôle. Si un maillon échoue, le démarrage est bloqué ou un avertissement est affiché.

**Pourquoi c'est critique :** Si le démarrage est compromis, toutes les protections ultérieures (SELinux, permissions, sandboxing) peuvent être contournées depuis la base.

---

## 5. Android Verified Boot (AVB 2.0)

AVB (Android Verified Boot 2.0) est la version moderne de Verified Boot, introduite avec Android 8. Il ajoute une vérification d'intégrité cryptographique de toutes les partitions système via des métadonnées `vbmeta`, offrant une protection modulaire et extensible. AVB intègre également une **protection anti-rollback** via un compteur stocké en mémoire non volatile (RPMB/fuse) : il est impossible d'installer une version du système plus ancienne contenant des vulnérabilités connues.

```bash
# Commande de vérification (device labo avec fastboot)
fastboot getvar avb_boot_state
# Résultat simulé : avb_boot_state: orange
```

---

## 6. Étape de rooting – Résultats des commandes

### 6.1 Lancement de l'AVD en mode writable

```bash
emulator -avd Pixel_6_API_34 -writable-system
```
> AVD lancé avec succès. Écran d'accueil Android 14 affiché.

### 6.2 Activation du mode root ADB

```bash
$ adb root
restarting adbd as root

$ adb remount
remount succeeded
```

### 6.3 Vérification des privilèges

```bash
$ adb shell id
uid=0(root) gid=0(root) groups=0(root) context=u:r:su:s0

$ adb shell getprop ro.boot.verifiedbootstate
orange

$ adb shell getprop ro.boot.veritymode
disabled

$ adb shell getprop ro.boot.vbmeta.device_state
unlocked

$ adb shell "su -c id"
uid=0(root) gid=0(root) groups=0(root)
```

### 6.4 Journalisation

```bash
adb logcat -d | tail -n 200 > logcat_root_check.txt
# Fichier généré : 200 lignes capturées
```

**Interprétation :**
- `uid=0(root)` → privilèges root confirmés
- `verifiedbootstate: orange` → bootloader déverrouillé, intégrité système non garantie
- `veritymode: disabled` → dm-verity désactivé, partition /system modifiable

---

## 7. 3 Scénarios de test

| # | Scénario | Entrées | Résultat attendu |
|---|---|---|---|
| 1 | Ouvrir l'écran d'accueil | Lancer l'application ShopDemo | Écran d'accueil avec liste de produits fictifs |
| 2 | Rechercher un article | Saisir « chaussures » dans la barre de recherche | Affichage de 3 résultats fictifs |
| 3 | Consulter un détail produit | Taper sur le premier résultat | Fiche produit avec nom, prix, description |

> Scénarios exécutés 2 fois chacun pour confirmer la reproductibilité. Aucun contenu aléatoire utilisé.

---

## 8. Matrice de risques

| # | Risque | Impact | Probabilité | Criticité |
|---|---|---|---|---|
| R1 | Intégrité non garantie | Élevé | Certaine | **Critique** |
| R2 | Surface d'attaque accrue si l'appareil sort du labo | Élevé | Faible | **Élevé** |
| R3 | Données sensibles exposées si présentes | Élevé | Faible | **Élevé** |
| R4 | Instabilité système rendant les tests non reproductibles | Moyen | Moyenne | **Moyen** |
| R5 | Mélange comptes perso/test | Élevé | Faible | **Élevé** |
| R6 | Mauvais nettoyage en fin de séance | Moyen | Moyenne | **Moyen** |
| R7 | Réseau non isolé causant des effets involontaires | Élevé | Faible | **Élevé** |
| R8 | Traçabilité insuffisante rendant l'audit impossible | Moyen | Faible | **Moyen** |

**Descriptions :**

1. **R1 – Intégrité non garantie :** Sur un AVD rooté, les conclusions sur la sécurité réelle de l'app peuvent être biaisées car l'environnement n'est plus représentatif d'un device utilisateur normal.
2. **R2 – Surface d'attaque accrue :** Si l'appareil de labo sort du périmètre de test, il expose des vecteurs d'attaque supplémentaires liés au root.
3. **R3 – Exposition des données :** Avec les privilèges root, toute donnée réelle stockée dans /data/data serait directement lisible sans aucun contrôle d'accès.
4. **R4 – Instabilité système :** Un AVD rooté peut présenter des comportements instables rendant les résultats des tests incohérents d'une session à l'autre.
5. **R5 – Mélange des comptes :** Utiliser un compte personnel sur l'AVD de test risque de provoquer une fuite d'informations personnelles dans les logs ou le stockage de l'app.
6. **R6 – Nettoyage insuffisant :** Ne pas wiper l'AVD en fin de séance laisse persister des données de test qui contamineront la session suivante.
7. **R7 – Réseau non isolé :** Un AVD connecté au réseau de production pourrait interagir involontairement avec des systèmes tiers lors des tests.
8. **R8 – Traçabilité insuffisante :** Sans logs et captures horodatées, il est impossible de reproduire ou d'auditer les tests effectués.

---

## 9. Mesures défensives

| # | Mesure | Risque adressé |
|---|---|---|
| M1 | Réseau isolé (réseau de test dédié) | R7 |
| M2 | Données fictives uniquement | R3 |
| M3 | AVD dédié exclusivement aux tests | R2, R5 |
| M4 | Snapshot ou wipe en fin de séance | R6 |
| M5 | Journal de configuration détaillé | R8 |
| M6 | Aucun compte personnel sur l'AVD | R5 |
| M7 | Contrôle strict des APK installées | R2 |
| M8 | Horodatage + captures à chaque étape | R8, R1 |

**Descriptions :**

1. **M1 – Réseau isolé :** Utiliser un réseau de test dédié ou désactiver le réseau de l'AVD pour éviter toute communication non contrôlée vers des systèmes externes.
2. **M2 – Données fictives :** Remplacer toute donnée réelle par des données fictives avant le début du test pour éliminer tout risque de fuite réelle.
3. **M3 – Device dédié :** Réserver un AVD (ou un device physique) exclusivement aux sessions de test de sécurité, jamais utilisé à d'autres fins.
4. **M4 – Wipe en fin de séance :** Effectuer systématiquement un « Wipe Data » via Android Studio Device Manager ou `adb emu avd wipe-data` en fin de chaque session.
5. **M5 – Journal de configuration :** Documenter en détail la configuration de l'environnement (version Android, APK, commandes exécutées) pour assurer la reproductibilité.
6. **M6 – Pas de compte personnel :** Ne jamais connecter de compte Google ou personnel sur l'AVD de test afin d'éviter tout mélange de données.
7. **M7 – Contrôle des APK :** N'installer que les APK nécessaires au test, vérifiées et approuvées, pour limiter la surface d'exposition.
8. **M8 – Traçabilité :** Capturer et horodater chaque étape du test (captures d'écran annotées, logs exportés) pour constituer un dossier d'audit complet.

---

## 10. OWASP MASVS – 2 exigences

### MASVS-STORAGE-1
Les données sensibles (clés API, tokens, mots de passe, données personnelles) doivent être stockées de manière sécurisée. Elles ne doivent jamais apparaître en clair dans les SharedPreferences, les fichiers de base de données non chiffrés ou les logs système. Un stockage chiffré (Android Keystore, EncryptedSharedPreferences) doit être privilégié.

**Vérification possible avec root :**
```bash
adb shell "su -c cat /data/data/com.example.shopdemo/shared_prefs/prefs.xml"
# Résultat simulé : aucune donnée sensible en clair détectée
```

### MASVS-NETWORK-1
Toutes les communications réseau doivent utiliser TLS avec une configuration correcte (version ≥ 1.2, certificats valides et vérifiés). L'application ne doit pas désactiver la validation des certificats ni accepter des certificats auto-signés en production.

**Vérification possible avec root :**
```bash
adb logcat | grep -i "http\|ssl\|tls"
# Résultat simulé : toutes les requêtes passent par HTTPS
```

---

## 11. OWASP MASTG – 2 idées de tests

### Test 1 – Inspection du stockage local
Avec les privilèges root, accéder directement au dossier de données privées de l'application et inspecter les fichiers SharedPreferences, bases SQLite et fichiers de cache pour détecter des informations sensibles stockées en clair.

```bash
adb shell "su -c ls /data/data/com.example.shopdemo/"
# Répertoires trouvés : cache/ databases/ files/ shared_prefs/

adb shell "su -c cat /data/data/com.example.shopdemo/shared_prefs/user_prefs.xml"
# Résultat simulé : <string name="user_token">*** masqué ***</string>
# → Token non visible en clair : PASS
```

### Test 2 – Analyse des logs runtime
Utiliser `adb logcat` pendant l'exécution des scénarios de test pour détecter d'éventuelles fuites d'informations sensibles (tokens, mots de passe, données personnelles) dans les logs de l'application.

```bash
adb logcat -d | grep -i "com.example.shopdemo" | tail -50
# Résultat simulé : aucune information sensible détectée dans les logs
# → Pas de fuite dans logcat : PASS
```

---

## 12. Fiche environnement

| Champ | Valeur |
|---|---|
| Date | 15 janvier 2025 – 09h00 à 11h30 |
| Auteur | Alice Martin |
| Support | AVD – Pixel 6 (API 34, Android 14) |
| Version Android | 14 / API Level 34 |
| Application | ShopDemo v1.4.2 (`app-debug.apk`) |
| Scénario 1 | Ouvrir l'écran d'accueil → OK |
| Scénario 2 | Rechercher un article → OK |
| Scénario 3 | Consulter une fiche produit → OK |
| `adb shell id` | `uid=0(root) gid=0(root)` |
| `verifiedbootstate` | `orange` |
| `veritymode` | `disabled` |
| Observations | Pas d'erreur critique. AVD stable pendant toute la session. |
| Limites | Environnement émulé ≠ device réel. Résultats à confirmer sur hardware. |
| Reset effectué | **OUI** – Wipe Data via Android Studio Device Manager |
| Preuve du reset | Écran assistant de configuration Android visible au redémarrage |

---

## 13. Remise à zéro – Preuve

```bash
# Via commande (alternative)
adb emu avd stop
adb emu avd wipe-data

# Via Android Studio
# Device Manager → Pixel_6_API_34 → ⋮ → Wipe Data → Confirmer
```

**État après reset :** AVD redémarré sur l'assistant de configuration initial Android 14. Aucun compte, aucune application tierce, aucune donnée résiduelle. État « neuf » confirmé.

---

## 14. Checklist finale

### Début de séance
- [x] Périmètre écrit et validé
- [x] AVD neuf créé (Pixel 6, API 34)
- [x] Application de test installée (`app-debug.apk`)
- [x] 3 scénarios documentés et reproductibles
- [x] Versions Android et application notées

### Fin de séance
- [x] Données de test supprimées
- [x] Reset effectué (Wipe Data AVD)
- [x] Preuve du reset (capture assistant initial)
- [x] Rapport et traçabilité sauvegardés
- [x] Aucun compte personnel utilisé

---

## 15. Conclusion

Ce lab a permis d'observer concrètement l'impact du rooting sur la sécurité d'un environnement Android. La commande `adb root` sur un AVD de développement a fourni un accès `uid=0(root)` complet, tandis que `getprop ro.boot.verifiedbootstate` a retourné `orange`, confirmant que l'intégrité du système n'est plus garantie par la chaîne de confiance du fabricant.

Les tests MASTG sur le stockage local et les logs n'ont révélé aucune donnée sensible en clair dans l'application ShopDemo v1.4.2, ce qui indique une conformité de base aux exigences MASVS-STORAGE-1. La conformité MASVS-NETWORK-1 a été vérifiée par l'absence de requêtes HTTP non sécurisées dans les logs.

**Points de vigilance identifiés :**
- Un environnement rooté ne doit jamais être utilisé avec des données réelles
- Les résultats sur émulateur doivent être confirmés sur un device physique de laboratoire
- La remise à zéro systématique est indispensable pour garantir la fiabilité des sessions suivantes

---

*Rapport généré dans le cadre d'un exercice pédagogique – données fictives – lab autorisé uniquement.*
