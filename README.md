# 🔍 Rapport d'analyse statique — UnCrackable-Level1

---

## A) Informations générales

| Champ | Valeur |
|-------|--------|
| **Titre** | Analyse statique de UnCrackable-Level1 |
| **Date d'analyse** | 02/05/2026 |
| **Analyste** | zakaria aouinati |
| **APK analysé** | UnCrackable-Level1.apk |
| **Version** | 1.0 |
| **Provenance** | OWASP MAS — https://mas.owasp.org/crackmes/ |
| **Outils utilisés** | JADX GUI v1.5.5, dex2jar v2.4, JD-GUI v1.6.6 |

---

## B) Résumé exécutif

Cette analyse statique a révélé **3 vulnérabilités potentielles** dans l'application UnCrackable-Level1.

Les principales préoccupations concernent :
- La présence d'un **secret codé en dur** dans le code source
- Une **détection root insuffisante** contournable par un attaquant
- L'absence de **protection contre le reverse engineering**

Le niveau de risque global est évalué comme : 🔴 **Élevé**

**Actions prioritaires recommandées :**
1. Ne jamais stocker de secrets ou clés en dur dans le code source
2. Renforcer la détection root avec des mécanismes multi-couches
3. Activer l'obfuscation du code (ProGuard/R8) en production

---

## C) Constats détaillés

### Constat #1 : Secret codé en dur dans le code source

**Sévérité :** 🔴 Élevée

**Description :** Le code source décompilé avec JADX révèle une chaîne de caractères secrète stockée en clair directement dans une classe Java. Cette valeur est utilisée pour valider l'entrée utilisateur sans aucun chiffrement.

**Localisation :**
```
classes.dex → sg.vantagepoint.uncrackable1.MainActivity
Méthode : verify()
```

**Impact potentiel :** Un attaquant peut extraire le secret en quelques minutes via JADX ou dex2jar, sans même exécuter l'application. Cela permet de contourner toute logique d'authentification.

**Remédiation recommandée :** Stocker les secrets côté serveur et effectuer la validation via une API sécurisée. Ne jamais inclure de secrets dans le code embarqué.

---

### Constat #2 : Détection root contournable

**Sévérité :** 🟠 Moyenne

**Description :** L'application tente de détecter si l'appareil est rooté via des vérifications basiques (présence du binaire `su`, propriétés système). Ces vérifications sont facilement contournables avec des outils comme Magisk Hide ou Frida.

**Localisation :**
```
classes.dex → sg.vantagepoint.a.c
Méthode : a() — vérification root
```

**Impact potentiel :** Un attaquant sur appareil rooté peut contourner la détection et analyser ou modifier le comportement de l'application en temps réel.

**Remédiation recommandée :** Utiliser la **Play Integrity API** (anciennement SafetyNet) pour une attestation fiable de l'intégrité de l'appareil côté serveur.

---

### Constat #3 : Absence d'obfuscation du code

**Sévérité :** 🟠 Moyenne

**Description :** Le code décompilé est lisible et compréhensible sans effort particulier. Les noms de classes, méthodes et variables sont partiellement préservés, facilitant grandement l'analyse par un attaquant.

**Localisation :**
```
Ensemble du fichier classes.dex
Package : sg.vantagepoint.uncrackable1
```

**Impact potentiel :** Le reverse engineering est trivial — toute la logique applicative est exposée, réduisant le temps d'analyse de plusieurs jours à quelques minutes.

**Remédiation recommandée :** Activer **ProGuard** ou **R8** dans le build de production pour obfusquer les noms de classes et méthodes.

---

## D) Annexes

### Permissions demandées

```
(aucune permission dangereuse déclarée dans AndroidManifest.xml)
```

| Permission | Niveau | Usage |
|------------|--------|-------|
| Aucune permission sensible détectée | — | — |

---

### Composants exportés (AndroidManifest.xml)

| Composant | Type | Exporté |
|-----------|------|---------|
| `sg.vantagepoint.uncrackable1.MainActivity` | Activity | ✅ Oui (point d'entrée) |

---

### Commandes utilisées pendant l'analyse

```powershell
# 1. Vérification intégrité APK (magic bytes ZIP)
Get-Content -Path .\UnCrackable-Level1.apk -TotalCount 4 | Format-Hex

# 2. Extraction du contenu de l'APK
Copy-Item .\UnCrackable-Level1.apk .\dex_out\UnCrackable-Level1.zip
Expand-Archive .\dex_out\UnCrackable-Level1.zip -DestinationPath .\dex_out -Force

# 3. Conversion DEX → JAR
cd C:\dex2jar\dex-tools-v2.4
.\d2j-dex2jar.bat "C:\APK-Analysis\dex_out\classes.dex" -o "C:\APK-Analysis\app.jar"

# 4. Décompilation avec JADX
jadx "C:\APK-Analysis\UnCrackable-Level1.apk"

# 5. Analyse graphique
& "C:\jadx\bin\jadx-gui.bat"
```

---

## ✅ Checklist de validation

- [x] Toutes les sections du rapport complétées
- [x] Au moins 3 constats documentés
- [x] Remédiations proposées pour chaque constat
- [x] Format professionnel et clair

---

## ⚠️ Avertissement

Cette analyse a été réalisée dans un cadre **strictement éducatif** sur une application de challenge OWASP conçue pour être analysée.  
Ne jamais appliquer ces techniques sur des applications sans autorisation explicite du propriétaire.

---

## 📖 Références

- [OWASP UnCrackable Apps](https://mas.owasp.org/crackmes/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [JADX](https://github.com/skylot/jadx)
- [dex2jar](https://github.com/pxb1988/dex2jar)
- [Play Integrity API](https://developer.android.com/google/play/integrity)
