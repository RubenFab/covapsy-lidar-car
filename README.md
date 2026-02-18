# 🏎️ CoVAPSy — Voiture Autonome 1/10ème

> Projet étudiant pour la **Course de Voitures Autonomes de Paris-Saclay (CoVAPSy)**, compétition annuelle organisée par l'ENS Paris-Saclay regroupant IUTs, écoles d'ingénieurs et universités.

## 🏁 La compétition

CoVAPSy est une course de voitures RC autonomes au **1/10ème** sur circuit fermé avec bordures colorées (vertes à droite, rouges à gauche) et obstacles fixes ou mobiles (autres voitures).

**Format :**
- **Phase de qualification** : 2 passages solo sur piste A avec obstacles fixes, 2 tours par passage
- **Phase de poules** : courses de 4 à 8 voitures sur 3 tours, pistes B et C
- **Contrainte principale** : évitement d'obstacles de la taille d'une voiture adverse

**Règles matérielles imposées :**
- Châssis **Tamiya TT02** obligatoire
- Batterie propulsion **NiMH 7.2V 5000 mAh max**
- Dimensions homologuées par le jury
- Marche avant et arrière obligatoires

---

## 🚗 La voiture

| Composant | Détail |
|-----------|--------|
| Châssis | Tamiya TT02 |
| Capteur principal | RP LIDAR S2 |
| Microcontrôleur | STM32 |
| Bridge communication | ESP32 (Bluetooth vers PC) |
| Communication inter-boards | CAN Bus |
| Propulsion | Moteur brushed + ESC |
| Direction | Servo moteur |

---

## 🧠 Stratégies de navigation

### Stratégie 1 — Suivi du milieu de piste
L'algorithme analyse les données LIDAR pour identifier les deux murs de la piste et calculer le **point médian** entre eux. La voiture suit ce centre en continu avec un correcteur **PD** sur la commande servo.

```
LIDAR → détection murs → calcul médiane → correction PD → commande servo
```

### Stratégie 2 — Navigation hybride (gap + corrections dynamiques)
Approche plus agressive combinant :
- **Suivi du gap le plus lointain** : le véhicule vise le point libre le plus éloigné détecté par le LIDAR
- **Corrections dynamiques** : évitement des murs par corrections proportionnelles en temps réel
- **Contrôle PD** sur la commande servo pour lisser les transitions

```
LIDAR → analyse gaps → point cible (furthest point) ──→ commande servo
                    → détection proximité mur ──────→ correction proportionnelle
```

Cette stratégie offre de meilleures performances en virage et une meilleure réactivité face aux obstacles.

---

## 🏗️ Architecture système

```
┌─────────────────────────────────────────────────┐
│                   RP LIDAR S2                   │
│              (données distance 360°)            │
└────────────────────┬────────────────────────────┘
                     │ UART / DMA
┌────────────────────▼────────────────────────────┐
│                    STM32                        │
│  • Driver LIDAR                                 │
│  • Algorithme de navigation                     │
│  • Contrôle servo (PWM)                         │
│  • Contrôle ESC (PWM)                           │
└────────────┬───────────────────────┬────────────┘
             │ CAN Bus               │ UART
             │                       ▼
             │              ┌────────────────┐
             │              │     ESP32      │
             │              │  Bridge BT→PC  │
             │              └────────────────┘
             ▼
     [Autres boards]
```

---

## 📁 Structure du repo

```
covapsy-lidar-car/
├── STM32/
│   ├── Core/
│   │   ├── lidar_driver/       # Driver RP LIDAR S2
│   │   ├── navigation/         # Algorithmes de navigation
│   │   │   ├── middle_follow.c # Stratégie 1 : suivi milieu
│   │   │   └── hybrid_nav.c    # Stratégie 2 : gap + corrections
│   │   ├── motor_control/      # ESC et servo PWM
│   │   └── can_bus/            # Communication CAN
├── ESP32/
│   └── bluetooth_bridge/       # Transmission LIDAR → PC temps réel
├── docs/
│   └── schema_electronique/    # Schémas de câblage
└── README.md
```

---

## 🚀 Lancer le projet

### Prérequis
- STM32CubeIDE
- Arduino IDE (avec support ESP32)
- RP LIDAR S2 + câble UART

### Compilation STM32
```bash
# Ouvrir STM32CubeIDE
# Importer le projet depuis STM32/
# Build & Flash via ST-Link
```

### Bridge Bluetooth ESP32
```bash
# Ouvrir Arduino IDE
# Flasher ESP32/bluetooth_bridge/bluetooth_bridge.ino
```

---

## 👥 Équipe

Projet réalisé dans le cadre du **BUT ESE Rob** (Électronique et Systèmes Embarqués Robotique).

---

## 🔗 Liens utiles

- [Site officiel CoVAPSy](https://ajuton-ens.github.io/CourseVoituresAutonomesSaclay/)
- [Règlement complet](https://ajuton-ens.github.io/CourseVoituresAutonomesSaclay/Reglement_CourseVoituresAutonomes/)
