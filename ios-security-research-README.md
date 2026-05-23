# 📱 iOS Security Research — Jailbreak & Firmware Restoration

Documentations techniques de mes expériences pratiques sur la sécurité iOS :
analyse du modèle de sécurité Apple, jailbreak et restauration firmware sur appareils réels.

---

## 📋 Sommaire

1. [Jailbreak — iPhone 5S (iOS 16.x)](#1-jailbreak--iphone-5s)
2. [Restauration DFU — iPhone 7 (verrouillage système)](#2-restauration-dfu--iphone-7)
3. [Restauration Recovery — iPhone 8 (changement de carte mère)](#3-restauration-recovery--iphone-8)
4. [Concepts clés appris](#4-concepts-clés-appris)
5. [Outils utilisés](#5-outils-utilisés)

---

## 1. Jailbreak — iPhone 5S

### Contexte
Jailbreak d'un iPhone 5S sous la dernière version iOS compatible (iOS 16.7.x),
dans le but de comprendre les mécanismes de sécurité du système et d'accéder
aux couches basses normalement restreintes par Apple.

### Pourquoi le 5S est intéressant
L'iPhone 5S embarque le processeur **A7 (arm64)** — premier chip 64 bits d'Apple.
Il est vulnérable à l'exploit **checkm8**, une faille bootrom permanente
(non-patchable par mise à jour logicielle) découverte en 2019.

> Une faille bootrom signifie qu'elle existe au niveau du code gravé dans la puce
> au moment de la fabrication. Apple ne peut pas la corriger via une mise à jour iOS.

### Déroulement

**Étape 1 — Mise en mode DFU**
Le mode DFU (Device Firmware Upgrade) est l'état le plus bas accessible sur un iPhone :
le bootrom est actif mais iOS n'est pas chargé. C'est depuis cet état que checkm8 agit.

```
Séquence DFU (iPhone 5S) :
1. Éteindre l'appareil
2. Maintenir Power + Home (8 secondes)
3. Relâcher Power, maintenir Home (10 secondes)
→ Écran noir = mode DFU actif (non visible à l'œil, détecté par l'ordinateur)
```

**Étape 2 — Exploitation avec checkra1n**
checkra1n est un outil de jailbreak basé sur checkm8. Il injecte un payload
au moment du démarrage, avant que le kernel iOS ne soit chargé, pour désactiver
les vérifications de signature de code.

```
Outil    : checkra1n (macOS / Linux)
Exploit  : checkm8 (bootrom A7–A11)
Cible    : iPhone 5S — A7
Résultat : jailbreak semi-untethered (à relancer après redémarrage)
```

**Étape 3 — Post-jailbreak avec Cydia**
Cydia est le gestionnaire de paquets alternatif installé après jailbreak.
Il permet d'installer des tweaks système (modifications de l'interface et du comportement iOS)
et des outils d'analyse non disponibles sur l'App Store.

**Étape 4 — Analyse avec 3uTools**
3uTools a été utilisé pour :
- Vérifier l'état SHSH blobs (tickets de signature Apple)
- Lire les informations système bas niveau (baseband, bootloader version)
- Gérer les sauvegardes et le filesystem accessible post-jailbreak

### Ce que ça m'a appris
- Fonctionnement de la **chaîne de démarrage Apple** (Boot ROM → LLB → iBoot → Kernel)
- Concept de **Secure Boot** : chaque étape vérifie la signature de la suivante
- Différence entre faille **bootrom** (permanente) et faille **kernel** (patchable)
- Mécanisme de **signature de code** (codesigning) et comment checkm8 le contourne
- Fonctionnement du **mode DFU** vs mode Recovery

---

## 2. Restauration DFU — iPhone 7

### Contexte
iPhone 7 présentant un **verrouillage système** (Activation Lock / boucle de démarrage)
empêchant tout accès normal. Restauration complète via iTunes en mode DFU.

### Problème rencontré
L'appareil était bloqué — impossible d'accéder à l'interface iOS ni de le réinitialiser
depuis les paramètres. Le mode Recovery classique ne suffisait pas.

### Pourquoi le mode DFU et pas Recovery ?

| Mode | Ce qui est chargé | Usage |
|------|------------------|-------|
| **Recovery** | iBoot + image Recovery | Mise à jour, restauration standard |
| **DFU** | Bootrom uniquement | Restauration bas niveau, bypass iBoot corrompu |

Le mode DFU est nécessaire quand le Recovery lui-même est inaccessible ou corrompu.

### Déroulement

```
Séquence DFU (iPhone 7) :
1. Connecter au PC via câble Lightning
2. Maintenir Volume bas + Power (10 secondes)
3. Relâcher Power, maintenir Volume bas (5 secondes)
→ iTunes/Finder détecte "un iPhone en mode de récupération"
```

Depuis iTunes :
- Restauration complète avec téléchargement du firmware IPSW officiel
- Apple vérifie la signature du firmware via ses serveurs (SHSH)
- Installation propre d'iOS sur l'appareil

### Ce que ça m'a appris
- Architecture de la chaîne de démarrage et rôle de **iBoot**
- Fonctionnement du système de **vérification SHSH** par les serveurs Apple
- Différences pratiques DFU vs Recovery
- Gestion des erreurs iTunes (erreurs 4013, 4014 liées au hardware/câble/USB)

---

## 3. Restauration Recovery — iPhone 8

### Contexte
iPhone 8 ne démarrant plus après un **changement de carte mère**.
Problème classique : la nouvelle carte mère n'est pas appairée aux composants
d'origine (Touch ID, caméra, batterie) — iOS détecte une anomalie hardware
et refuse de démarrer normalement.

### Problème spécifique au changement de carte mère
Apple lie cryptographiquement certains composants à la carte mère via le **Secure Enclave**.
Lors d'un remplacement, iOS peut afficher des alertes ou refuser certaines fonctions :

```
Composants liés à la carte mère (iPhone 8) :
- Touch ID (Home button)     → désactivé si carte mère changée
- Face ID (iPhone X+)        → idem
- Batterie                   → alerte "batterie non certifiée"
- Caméra (certains modèles)  → fonctionnalités réduites
```

### Déroulement
Restauration via mode Recovery (moins profond que DFU, suffisant ici) :

```
Séquence Recovery (iPhone 8) :
1. Éteindre l'iPhone
2. Maintenir Volume haut → Volume bas → Side button
3. Maintenir Side button jusqu'à l'écran Recovery (câble iTunes)
→ iTunes/Finder propose Mettre à jour ou Restaurer
```

Restauration complète depuis iTunes avec firmware IPSW signé.

### Ce que ça m'a appris
- Concept de **pairing cryptographique** des composants Apple (composants liés à la puce T1/T2)
- Fonctionnement du **Secure Enclave Processor (SEP)** et son rôle dans l'authentification biométrique
- Limites du remplacement de composants sur les appareils Apple modernes
- Gestion de la séquence de démarrage post-restauration

---

## 4. Concepts clés appris

### Chaîne de démarrage Apple (Secure Boot Chain)
```
Boot ROM (immuable, gravé en usine)
    ↓ vérifie la signature de
LLB — Low Level Bootloader
    ↓ vérifie la signature de
iBoot
    ↓ vérifie la signature de
Kernel iOS
    ↓
Espace utilisateur (apps, SpringBoard…)
```
Chaque maillon vérifie cryptographiquement le suivant.
Si une vérification échoue → l'appareil ne démarre pas.
checkm8 agit au niveau Boot ROM, avant toute vérification.

### Secure Enclave (SEP)
Coprocesseur dédié à la sécurité, isolé du processeur principal.
Gère : Touch ID / Face ID, chiffrement des données, clés cryptographiques.
Inaccessible même avec un jailbreak actif.

### SHSH Blobs
Tickets de signature générés par Apple pour valider un firmware sur un appareil précis.
Apple ne signe que les versions iOS récentes → impossible d'installer une ancienne version
sans avoir sauvegardé ses SHSH au moment où Apple la signait encore.

---

## 5. Outils utilisés

| Outil | Usage |
|-------|-------|
| **checkra1n** | Jailbreak basé sur l'exploit checkm8 (bootrom A7–A11) |
| **Cydia** | Gestionnaire de paquets post-jailbreak |
| **3uTools** | Gestion firmware, SHSH blobs, informations système |
| **iTunes / Finder** | Restauration officielle via DFU et Recovery |

---

## ⚠️ Avertissement

Ces manipulations ont été réalisées sur mes propres appareils à des fins
d'apprentissage et de compréhension de la sécurité iOS.
Le jailbreak d'un appareil appartenant à autrui sans autorisation est illégal.

---

*Ghali Kadiri — Ingénieur Cybersécurité (EFREI Paris) — [LinkedIn](https://linkedin.com/in/ghalikadiri)*
