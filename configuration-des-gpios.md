# Configuration des GPIO — Beaper-Esp32s3 (mBot Ranger)

Source : netlist de `Beaper-Esp32s3.kicad_pcb` et `Beaper-Esp32s3.kicad_sch` du 2026-11-30 (après l'intégration du Panel Module Auriga).
En cas de doute, le schéma fait foi. Le tableau GPIO du `README.md` date d'avant plusieurs changements (RGB, KEY, encodeurs, ports RJ25 B) et n'est plus à jour.

## 1. Carte de développement et microcontrôleur

| Élément | Valeur |
|---|---|
| Carte | Espressif **ESP32-S3-DevKitC-1-N16R8** (U5), montée sur les supports 2x22 J17 / J18 |
| Module | ESP32-S3-WROOM-1-**N16R8** : flash 16 Mo (quad SPI), PSRAM 8 Mo (**octal** SPI) |
| MCU | **ESP32-S3** : double cœur Xtensa LX7 jusqu'à 240 MHz, Wi-Fi 2,4 GHz + Bluetooth LE 5, USB OTG natif |
| Alimentation du DevKit | broche **5V** (J17.21) depuis le rail +5V (buck U1 par D11). Le 3V3 du DevKit (régulateur interne) alimente le rail **+3V3** de la carte |
| Niveau logique des GPIO | **3,3 V**, jamais de 5 V directement sur un GPIO (les sorties 5 V passent par U2 / U7 / BSS138) |
| Antenne | dépasse du bord de la carte : aucun cuivre ni câble dessous |

Correspondance des supports : la broche *n* du DevKit est reliée aux broches 2n−1 et 2n du support.
- **J17** = connecteur gauche du DevKit (J1, broches L1 à L22).
- **J18** = connecteur droit du DevKit (J3, broches R1 à R22).

La rangée intérieure reçoit le DevKit ; l'autre rangée sert aux fils Dupont et est sur le même net.

### Broches réservées ou à part

| GPIO | Raison |
|---|---|
| 26 à 32 | flash SPI du module (non sortis sur le DevKit) |
| **35, 36, 37** | **PSRAM octale** du N16R8 : ne jamais utiliser (laissés non connectés sur la carte) |
| 19 / 20 | USB natif D− / D+ (port « USB » du DevKit) : non connectés sur la carte, garder pour l'USB-CDC / JTAG |
| 43 / 44 | UART0 TX / RX vers le pont USB-UART (port « UART » du DevKit, console) : non connectés sur la carte |
| 0, 3, 45, 46 | broches de **strapping** (voir § 4) : utilisées, mais leur état au reset compte |
| 38, 48 | DEL RGB adressable du DevKit (GPIO48 sur DevKit v1.0, GPIO38 sur v1.1) : ici en entrées (KEY, encodeur), ne pas envoyer de données à la DEL |

## 2. Tableau des GPIO

| DevKit | GPIO | Net | Fonction sur la carte | Configuration |
|---|---|---|---|---|
| L4 | 4 | D4/PA_S2 | Port RJ25 **A**, signal S2 (Q4, convertisseur 3V3↔5V) | voir § 3.4 |
| L5 | 5 | D5 | Capteur de température MCP9700 (U4) | ADC1_CH4, entrée analogique |
| L6 | 6 | D6 | **Servo 3** (H7, A6) par U2 → 470 Ω | sortie push-pull, PWM LEDC 50 Hz |
| L7 | 7 | D7 | **Servo 4** (H8, A7) par U2 → 470 Ω | sortie push-pull, PWM LEDC 50 Hz |
| L8 | 15 | D15 | Moteur 2, entrée **M2_IN2** (U2 → TB6612 BIN2) + DEL témoin D5 | sortie push-pull, PWM LEDC |
| L9 | 16 | D16 | Moteur 1, entrée **M1_IN1** (U2 → TB6612 AIN1) + DEL témoin D2 | sortie push-pull, PWM LEDC |
| L10 | 17 | D17 | Moteur 1, entrée **M1_IN2** (U2 → TB6612 AIN2) + DEL témoin D3 | sortie push-pull, PWM LEDC |
| L11 | 18 | D18 | Moteur 2, entrée **M2_IN1** (U2 → TB6612 BIN1) + DEL témoin D4 | sortie push-pull, PWM LEDC |
| L12 | 8 | D8/SDA | **Bus I2C principal SDA** (3V3) | I2C, voir § 3.1 |
| L13 | 3 | D3/VOL_BAT | Mesure de la tension batterie (VCC / 3,56) | ADC1_CH2, entrée analogique — strapping |
| L14 | 46 | D46/IMU_INT1 | Interruption INT1 de l'IMU LSM6DSO (U6) | entrée, voir § 3.7 — strapping |
| L15 | 9 | D9/SCL | **Bus I2C principal SCL** (3V3) | I2C, voir § 3.1 |
| L16 | 10 | D10 | Port RJ25 **C**, signal S2 (Q8) **et** J3 broche 7 (TFT) | voir § 3.4 et § 3.8 |
| L17 | 11 | D11/COPI | J3 broche 4 : SPI COPI (MOSI) | SPI, sortie |
| L18 | 12 | D12/SCK | J3 broche 3 : SPI SCK | SPI, sortie |
| L19 | 13 | D13/CIPO | J3 broche 8 : SPI CIPO (MISO) | SPI, entrée |
| L20 | 14 | D14 | Port RJ25 **C**, signal S1 (Q7) **et** J3 broche 6 (TFT) | voir § 3.4 et § 3.8 |
| L3 | EN | ~RST | Reset : bouton SW1 (par R1 100 Ω) et J3 broche 5 | — |
| R2 | 43 | — | UART0 TX (console USB-UART) | non connecté sur la carte |
| R3 | 44 | — | UART0 RX (console USB-UART) | non connecté sur la carte |
| R4 | 1 | D1 | Capteur de lumière 1 du Panel Module (J12.3), diviseur 27k / 30k | ADC1_CH0, entrée analogique |
| R5 | 2 | D2 | Capteur de lumière 2 du Panel Module (J12.4), diviseur 27k / 30k | ADC1_CH1, entrée analogique |
| R6 | 42 | D42/PB_S1 | Port RJ25 **B**, signal S1 (Q5) | voir § 3.4 |
| R7 | 41 | D41/PB_S2 | Port RJ25 **B**, signal S2 (Q6) | voir § 3.4 |
| R8 | 40 | D40/PA_S1 | Port RJ25 **A**, signal S1 (Q3) | voir § 3.4 |
| R9 | 39 | D39/ENC1B | Encodeur moteur 1, voie B (M1.1, par 51 Ω) | entrée, PCNT, voir § 3.6 |
| R10 | 38 | D38/KEY_GPIO | Bouton KEY du Panel Module (par Q9), **actif bas** | entrée, voir § 3.5 |
| R11-R13 | 37, 36, 35 | — | PSRAM octale | **ne pas utiliser** |
| R14 | 0 | D0/RGB_3V3 | Données de l'anneau RGB du Panel Module (U7 → 330 Ω → J12.5) | sortie, RMT, voir § 3.3 — strapping |
| R15 | 45 | D45 | Buzzer piézo LS1 (R15 1 kΩ vers GND en parallèle) | sortie PWM LEDC — strapping |
| R16 | 48 | D48/ENC1A | Encodeur moteur 1, voie A (M1.2, par 51 Ω) | entrée, PCNT, voir § 3.6 |
| R17 | 47 | D47/ENC2B | Encodeur moteur 2, voie B (M2.1, par 51 Ω) | entrée, PCNT, voir § 3.6 |
| R18 | 21 | D21/ENC2A | Encodeur moteur 2, voie A (M2.2, par 51 Ω) | entrée, PCNT, voir § 3.6 |
| R19 / R20 | 20 / 19 | — | USB natif D+ / D− | non connectés sur la carte |

Aucun GPIO n'est libre en dehors de 19, 20, 43 et 44, qui sont gardés pour l'USB et la console. Les 4 sont accessibles sur la rangée Dupont des supports.

## 3. Configuration par fonction

### 3.1 Bus I2C principal (GPIO 8 = SDA, GPIO 9 = SCL)
- Pull-ups **externes** 4,7 kΩ vers +3V3 (R16, R17) : désactiver les pull-ups internes. 100 kHz ou 400 kHz.
- Appareils et connecteurs :
  - IMU **LSM6DSO** (U6) : adresse 0x6A, WHO_AM_I = 0x6C ;
  - **VL53L1X** (J10) : adresse 0x29 ;
  - écran **OLED** (J11) : adresse 0x3C habituelle, module pas encore choisi ;
  - QWIIC **J4** sur +3V3 et **J8** sur +3V3_EXT ;
  - en-têtes I2C **J9 / J15 / J16** (GND, 3V3, SCL, SDA) ;
  - **H1** (A4 = SDA) et **H4** (A5 = SCL) par 150 Ω ;
  - suiveur de ligne prévu (seesaw, 0x49).
- Le même bus est recopié vers les ports RJ25 (EXT_SDA / EXT_SCL) par Q1 / Q2 (BSS138). Les pull-ups de ce côté (R43, R44 4,7 kΩ) vont à 3,3 V ou 5 V selon **JP1** (1-2 = 3V3, 2-3 = 5V, réglage Makeblock).
- Tous les modules partagent les mêmes adresses : pas deux modules de même adresse sur la carte et les RJ25.

### 3.2 Moteurs (GPIO 16, 17 = moteur 1 ; GPIO 18, 15 = moteur 2)
- Chemin : GPIO → U2 74HCT541 (3,3 V → 5 V, toujours actif) → TB6612FNG (U3).
- PWMA / PWMB du TB6612 sont fixés à +5V, et STBY est tiré à +5V par R19 : la vitesse se règle par **PWM sur les entrées IN1 / IN2** (LEDC, environ 20 kHz, 8 à 10 bits).
- Table de vérité (même chose pour M2 avec M2_IN1 = GPIO18 et M2_IN2 = GPIO15) :

  | IN1 | IN2 | Moteur |
  |---|---|---|
  | PWM | 0 | sens 1, vitesse = rapport cyclique (roue libre entre les impulsions) |
  | 0 | PWM | sens 2 |
  | 1 | 1 | frein (court-circuit) |
  | 0 | 0 | arrêt, roue libre |

- Pull-downs RN1 (10 kΩ) sur 15 à 18 : les moteurs restent arrêtés pendant le reset et le flash (ces GPIO n'ont pas de pull au reset). Ne pas activer de pull-up interne.
- Les DEL témoins D2 à D5 (270 Ω) s'allument avec les entrées : normal.
- Fusibles : F3 (1 A) moteur 1, F5 (1 A) moteur 2.

### 3.3 Servos et anneau RGB
- **Servos 3 et 4** (GPIO 6, 7) : PWM LEDC 50 Hz, impulsion de 0,5 à 2,5 ms (16 bits conseillé). Signal à 5 V par U2 et 470 Ω.
  - Alimentation +5V par F7 (1,5 A).
  - Pull-downs RN2 : sortie basse au reset.
  - **Ne pas utiliser les servos avec l'USB seul**, brancher la batterie.
- **Anneau RGB** (GPIO 0) : 12 DEL WS2812 du Panel Module, données à 5 V par U7 74AHCT1G125 et 330 Ω.
  - Utiliser le périphérique **RMT**, par exemple la bibliothèque FastLED / Adafruit_NeoPixel, ou `led_strip` dans ESP-IDF.
  - GPIO0 est une broche de strapping (§ 4) : ne la configurer en sortie qu'après le démarrage.

### 3.4 Ports RJ25 A / B / C, signaux S1 et S2
- Chaque signal passe par un BSS138 bidirectionnel 3,3 V ↔ 5 V, avec des pull-ups de 10 kΩ des deux côtés.

  | Port | S1 | S2 |
  |---|---|---|
  | A (J5) | GPIO 40 | GPIO 4 |
  | B (J6) | GPIO 42 | GPIO 41 |
  | C (J7) | GPIO 14 | GPIO 10 |

- **Sortie** (ou signal bidirectionnel, par exemple capteur à un fil) : GPIO en **open-drain** (`GPIO_MODE_OUTPUT_OD` / `INPUT_OUTPUT_OD`). Le niveau haut vient des pull-ups. Une sortie push-pull fonctionne aussi vers le module, mais l'open-drain est la règle de la carte pour ces lignes.
- **Entrée** (capteur numérique 5 V) : entrée **sans** pull interne. Le niveau haut est déjà tiré par les 10 kΩ.
- Pas d'entrée analogique 0 à 5 V sur les ports (convertisseurs numériques seulement).
- Alimentation des ports : +5V_EXT par F8 (1,1 A, partagé avec J12.7).
- Le port **C** partage GPIO 10 et 14 avec le connecteur TFT J3 : un seul des deux à la fois (§ 3.8).
- Exemple : capteur ultrason Makeblock = un seul fil (S2). Déclenchement en sortie open-drain, puis lecture de l'écho en entrée sur la même broche.

### 3.5 Bouton KEY du Panel Module (GPIO 38)
- Le bouton relie KEY à la tension batterie. Le diviseur R38 / R37 (100 k / 100 k) commande Q9, qui tire GPIO38 à la masse.
- **Actif bas** : appuyé = 0, relâché = 1 grâce au pull-up externe R63 10 kΩ vers +3V3.
- Configuration : entrée, pas de pull interne, anti-rebond logiciel (environ 20 ms). Interruption sur front descendant possible.
- Ne fonctionne que si la batterie est branchée (KEY = tension batterie).

### 3.6 Encodeurs des moteurs (GPIO 48 / 39 = moteur 1 A / B, GPIO 21 / 47 = moteur 2 A / B)
- Signaux par 51 Ω, encodeurs alimentés en **3,3 V** (+3V3_EXT), sur les broches 1 et 2 de M1 / M2.
- Moteurs : Makeblock « 180 Optical Encoder Motor » (7,4 V, réduction 39,6). Makeblock ne publie pas les caractéristiques électriques de l'encodeur (type de sortie, tension) : aucune fiche technique dans `datasheets/`.
- Ce que montrent les documents disponibles :
  - **Schéma de l'Auriga** : l'encodeur est alimenté en **5 V** (broche 3 du MHDR1X6), et les voies A / B vont directement au ATmega2560 par 51 Ω (R36, R37, R41, R42).
    - Il n'y a ni pull-up ni pull-down sur la carte.
    - La voie A arrive sur une broche d'interruption (D19 / D18), la voie B sur D42 / D43.
  - **Fiche ESP32-S3** :
    - VIH ≥ 0,75 × VDD = 2,5 V ;
    - entrée max = VDD + 0,3 = 3,6 V, donc les GPIO **ne tolèrent pas 5 V** ;
    - pull-up interne ≈ 45 kΩ.
  - L'exemple Arduino de Makeblock pour l'Auriga ne fait aucun `pinMode()`. Le réglage éventuel est dans la bibliothèque `MeEncoderOnBoard`, que je n'ai pas pu lire.
- Conséquences pour cette carte :
  - Alimenter l'encodeur en 3,3 V (choix de la carte) est **obligatoire** pour protéger les GPIO. S'il était à 5 V comme sur l'Auriga, une sortie active à 5 V dépasserait 3,6 V.
  - Il reste à **vérifier que l'encodeur optique fonctionne à 3,3 V** : sa DEL et son récepteur ont été prévus pour 5 V. Premier test à faire à l'oscilloscope avec un vrai moteur.
  - Mettre le **pull-up interne** (`GPIO_PULLUP_ENABLE`).
    - Sortie à collecteur ouvert : le pull-up est nécessaire.
    - Sortie active (push-pull) : le pull-up de 45 kΩ est sans effet.
    - C'est donc le réglage sûr dans les deux cas.
- Configuration : entrées, pull-up interne, périphérique **PCNT** (compteur en quadrature, une unité par moteur, voie A = impulsions, voie B = sens), filtre anti-glitch d'environ 1 µs.
- Comme sur l'Auriga (front montant de A, puis lecture de B), on peut aussi utiliser une interruption sur la voie A, mais le PCNT est plus fiable à haute vitesse.
- GPIO48 / GPIO38 portent aussi la DEL RGB du DevKit (selon la version) : ne pas piloter cette DEL.

### 3.7 IMU LSM6DSO, interruption INT1 (GPIO 46)
- Entrée avec interruption sur **front montant** (INT1 actif haut par défaut), ou entrée flottante si non utilisée (pull-up et pull-down désactivés).
- **Jamais** en sortie ni avec pull-up : INT1 haut à la mise sous tension met le LSM6DSO en mode I3C seul et désactive son I2C (DS12140 § 5.3).
- INT2 n'est pas connecté : router les interruptions sur INT1 (bit INT2_on_INT1, registre CTRL4_C 0x13).
- GPIO46 est une broche de strapping : INT1 doit rester bas pendant un reset.

### 3.8 Connecteur TFT / SPI J3
- Brochage de J3 :

  | Broche | Signal |
  |---|---|
  | 1 | GND |
  | 2 | +3V3_EXT |
  | 3 | SCK (GPIO 12) |
  | 4 | COPI (GPIO 11) |
  | 5 | RST (EN du DevKit) |
  | 6 | GPIO 14 |
  | 7 | GPIO 10 |
  | 8 | CIPO (GPIO 13) |

- Bus SPI2 (FSPI) par la matrice GPIO, jusqu'à environ 40 MHz.
- GPIO 10 et 14 servent de CS / DC de l'écran (push-pull) ; l'attribution exacte dépend de l'écran.
- Ils sont aussi reliés au port RJ25 C (pull-ups 10 kΩ vers 3V3) : ne pas brancher de module sur le port C quand l'écran est utilisé.
- La broche 5 est le **reset du DevKit** (EN), pas un GPIO : un écran qui la tire bas redémarre l'ESP32.

### 3.9 Entrées analogiques (ADC1 seulement : utilisables avec le Wi-Fi)

| GPIO | Canal | Signal | Plage | Atténuation | Conversion |
|---|---|---|---|---|---|
| 1 | ADC1_CH0 | Lumière 1 du Panel (D1_PANEL) | 0-5 V → 0-2,63 V (×30/57) | 12 dB | V_capteur = V_adc × 1,9 |
| 2 | ADC1_CH1 | Lumière 2 du Panel (D2_PANEL) | 0-5 V → 0-2,63 V | 12 dB | V_capteur = V_adc × 1,9 |
| 3 | ADC1_CH2 | Batterie (VOL_BAT), R35 100 k / R36 39 k | VCC / 3,56 | 12 dB | VCC = V_adc × 3,56 (max ≈ 10,3 V) ; mesuré après D8, donc environ 0,4 V sous la batterie : étalonner |
| 5 | ADC1_CH4 | MCP9700 (U4) | 0,1-1,75 V | 6 dB | T (°C) = (V_adc − 0,5 V) / 0,010 |

Utiliser l'étalonnage de l'ADC (`adc_cali` dans ESP-IDF, ou `analogReadMilliVolts()` dans Arduino). Ne pas mettre de pull interne sur ces broches.

### 3.10 Buzzer (GPIO 45)
- Piézo LS1 en direct, avec R15 1 kΩ vers GND (décharge du piézo et niveau bas au reset).
- Configuration : sortie, PWM LEDC à la fréquence de la note (2 à 4 kHz pour un bip), rapport cyclique de 50 %. Mettre la sortie à 0 entre les bips.

## 4. Broches de strapping utilisées

| GPIO | Rôle au reset | Sur la carte | Précaution |
|---|---|---|---|
| 0 | mode de démarrage (1 = flash, 0 = téléchargement) | données RGB (entrée de U7, sans pull) ; pull-up et bouton BOOT sur le DevKit | ne rien tirer bas au reset ; sortie seulement après le démarrage |
| 3 | source JTAG (seulement si l'eFuse correspondant est programmé) | mesure de batterie (diviseur) | aucune avec les eFuses par défaut |
| 45 | tension VDD_SPI (0 = 3,3 V, obligatoire pour le N16R8) | buzzer + R15 1 kΩ vers GND | garde la broche basse : **ne jamais ajouter de pull-up** |
| 46 | messages ROM / mode de démarrage (avec GPIO0) | IMU INT1 | INT1 bas au reset ; jamais de pull-up |

## 5. Résumé de la configuration au démarrage (ordre conseillé)

1. Moteurs : GPIO 15, 16, 17, 18 en sortie à 0, puis LEDC.
2. Servos : GPIO 6, 7 en sortie à 0, puis LEDC 50 Hz (seulement si la batterie est branchée).
3. Buzzer : GPIO 45 en sortie à 0.
4. I2C : GPIO 8 / 9, sans pull interne.
5. Entrées : GPIO 38 (KEY) et 46 (INT1) en entrée sans pull. Encodeurs 48, 39, 21, 47 en PCNT avec pull-up interne.
6. ADC1 : GPIO 1, 2, 3, 5.
7. Ports RJ25 : GPIO 40, 4, 42, 41, 14, 10 selon le module branché (open-drain en sortie, entrée sans pull) ; ou TFT sur J3 au lieu du port C.
8. Anneau RGB : GPIO 0 en RMT.

## 6. Alimentation et protections (rappel)

| Rail | Source | Utilisation | Protection |
|---|---|---|---|
| Entrée J1 | batterie 7,2 V NiMH, **10 V max** | tout le robot | F1 4 A temporisé, TVS D14 |
| VCC | batterie après D8 | moteurs (TB6612), J12.1 | F3 / F5 1 A par moteur, F9 1 A vers J12.1 |
| +5V | buck U1 TPS54331 (3 A) | DevKit (broche 5V), U2, U3 logique, U7 | F7 1,5 A servos, F8 1,1 A RJ25 + J12.7 |
| +3V3_EXT | buck U8 AP63203 (2 A) | connecteurs I2C, VL53L1X, OLED, encodeurs, J3 | — |
| +3V3 | régulateur du DevKit | IMU, pull-ups I2C, convertisseurs de niveau, J4 | — |
