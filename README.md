# CoVAPSy : voiture autonome 1/10ème

Voiture RC autonome au 1/10ème développée pour la **Course de Voitures Autonomes de Paris-Saclay (CoVAPSy)**, compétition organisée chaque année par l'ENS Paris-Saclay entre IUT, écoles d'ingénieurs et universités.

Navigation 100 % embarquée sur **STM32** à partir d'un **LIDAR RPLidar S2**, sans calculateur Linux à bord.

**Résultat édition 2025-2026 : 2ème à la carnage race** (épreuve d'endurance : rester en course le plus longtemps sans casse).

---

## La compétition

Course de voitures autonomes sur circuit fermé, bordures vertes à droite et rouges à gauche, avec obstacles fixes et mobiles (les autres voitures).

- **Qualifications** : 2 passages solo sur piste A avec obstacles fixes, 2 tours par passage
- **Poules** : courses de 4 à 8 voitures sur 3 tours, pistes B et C
- **Contrainte principale** : éviter des obstacles de la taille d'une voiture adverse

Contraintes matérielles imposées : châssis **Tamiya TT02**, batterie **NiMH 7.2 V 5000 mAh max**, dimensions homologuées par le jury, marche avant et arrière obligatoires.

---

## La voiture

| Composant | Détail |
| --- | --- |
| Châssis | Tamiya TT02 |
| Capteur principal | RPLidar S2 (360°) |
| Calcul | Plusieurs STM32 |
| Communication inter-cartes | Bus CAN |
| Debug / télémétrie | ESP32 (bridge Bluetooth vers PC) |
| Propulsion | Moteur brushed + ESC |
| Direction | Servomoteur |
| Électronique | Carte maison en composants CMS |
| Mécanique | Pièces conçues sur SolidWorks |

---

## Architecture

- Le **RPLidar S2** envoie ses mesures de distance sur 360° au **STM32 stratégie** en UART, reçues par DMA.
- Le **STM32 stratégie** gère le driver LIDAR, les algorithmes de navigation et la commande du servo et de l'ESC en PWM.
- Il échange avec les **autres STM32** de la voiture via le **bus CAN**.
- Un **ESP32**, relié en UART, transmet les scans en Bluetooth vers un PC pour le debug.

Le traitement LIDAR tourne directement sur le STM32 : acquisition par DMA, découpage du scan, décision de trajectoire et commande des actionneurs dans la même boucle.

---

## Stratégies de navigation

### 1. Suivi du milieu de piste

Détection des deux bordures dans le scan LIDAR, calcul du point médian, puis suivi de ce point avec un correcteur **PD** sur le servo.

Stable et prévisible, mais lente en virage serré.

### 2. Navigation hybride : gap le plus lointain + corrections

- La voiture vise le **point libre le plus éloigné** du scan
- Une **correction proportionnelle** l'écarte des murs quand elle s'en approche trop
- Un **PD** lisse la commande servo

Plus rapide en virage et plus réactive face aux obstacles : c'est la stratégie utilisée en course.

---

## Mon rôle

Projet mené à trois. J'ai pris en charge :

- **Driver du RPLidar S2** sur STM32 (UART + DMA, parsing des trames)
- **Stratégies de course** : trajectoire et évitement d'obstacles
- **Communication entre les cartes embarquées** (bus CAN)

---

## Contenu du repo

| Dossier | Contenu |
| --- | --- |
| `STM32/Core/lidar_driver/` | Driver RPLidar S2 |
| `STM32/Core/navigation/` | `middle_follow.c` (stratégie 1) et `hybrid_nav.c` (stratégie 2) |
| `STM32/Core/motor_control/` | PWM ESC et servo |
| `STM32/Core/can_bus/` | Communication CAN |
| `ESP32/bluetooth_bridge/` | Envoi des scans LIDAR vers le PC |
| `docs/schema_electronique/` | Schémas de câblage |

---

## Lancer le projet

**Prérequis** : STM32CubeIDE, Arduino IDE avec support ESP32, RPLidar S2 + câble UART.

**STM32** : importer le dossier `STM32/` dans STM32CubeIDE, puis Build et Flash via ST-Link.

**ESP32** : ouvrir `ESP32/bluetooth_bridge/bluetooth_bridge.ino` dans Arduino IDE et flasher.

---

## Édition 2026-2027

Deuxième participation avec une nouvelle équipe. Ajout en cours : une **OpenMV Cam H7 Plus** pour détecter si la voiture roule dans le bon sens, avec un verdict simple (bon sens / mauvais sens) envoyé à la carte stratégie.

---

## Équipe

- **Ruben** : LIDAR, stratégies de navigation, communication embarquée
- **Louka Meuric**
- **Yassine Krama**

Projet réalisé en **BUT GEII parcours ESE** (Électronique et Systèmes Embarqués).

---

## Liens

- [Site officiel CoVAPSy](https://ajuton-ens.github.io/CourseVoituresAutonomesSaclay/)
- [Règlement](https://ajuton-ens.github.io/CourseVoituresAutonomesSaclay/Reglement_CourseVoituresAutonomes/)
