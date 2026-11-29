# Piloter la PAC depuis Home Assistant

**Prérequis** : la passerelle tourne ([phase 2](PHASE2_HOME_ASSISTANT.md)) et les registres
utilisés ici sont `verified: true` ([phase 1](PHASE1_IDENTIFICATION.md)).

Ce guide couvre trois usages :
1. changer la consigne d'eau, par exemple pour une loi d'eau ;
2. passer la PAC en chaud ou en froid ;
3. la mettre en marche ou à l'arrêt.

> **Les premières écritures se font devant la PAC**, avec quelqu'un qui sait la remettre en
> route au clavier, à un moment où une coupure de chauffage ou de froid ne gêne personne.

## Ce qu'il faut savoir sur le régulateur (Dixell IC121CX)

D'après la documentation MTA :

- **Sonde de régulation** : en usine, la PAC régule sur **BEWIT**, l'entrée d'eau de
  l'évaporateur, c'est-à-dire le **retour** (paramètre CF03 = 0). La consigne porte donc
  sur la température de retour, pas sur celle de départ.
- **Bornes des consignes** : de ST05 à ST06 en froid (4 à 25 °C en usine) et de ST07 à
  ST08 en chaud (25 à 45 °C en usine). Une écriture hors bornes n'aboutit pas. Pour élargir
  la plage, il faut modifier ces paramètres côté installateur.
- **Pas de loi d'eau intégrée utilisable** : le manuel signale les fonctions de point de
  consigne dynamique (Sd..) et d'Energy Saving (ES..) comme non actives sur ces machines.
  La loi d'eau se calcule donc dans Home Assistant.
- **Condition d'écriture** : une écriture n'est prise en compte que si l'afficheur est
  sur sa page principale. La passerelle relit la valeur et signale dans son journal une
  écriture ignorée.
- **Changement de mode** : le régulateur coupe toutes les sorties et attend une
  temporisation (protection du compresseur) avant de repartir dans le nouveau mode.

## 1. Consigne d'eau

Entités `number` **Consigne chaud (ST03)**, registre 771, et **Consigne froid (ST01)**,
registre 769. Par défaut, `min_write_interval: 900` refuse plus d'une écriture par
quart d'heure.

La doc ne dit pas si ces consignes sont enregistrées en EEPROM. Tant que ce n'est pas
confirmé par le fabricant, garde des écritures **rares**, par pas d'au moins 0,5 °C.

### Exemple de loi d'eau

Loi linéaire sur la température extérieure lue par la PAC (BAT1), écrite toutes les
30 minutes seulement si la consigne doit bouger d'au moins 0,5 °C. Les points de la droite
sont à adapter au bâtiment.

```yaml
automation:
  - alias: PAC – loi d'eau chauffage
    mode: single
    triggers:
      - trigger: time_pattern
        minutes: "/30"
    conditions:
      - condition: state
        entity_id: binary_sensor.hcygnus171_unit_running
        state: "on"
      - condition: template      # sonde extérieure disponible
        value_template: "{{ has_value('sensor.hcygnus171_outdoor_temp') }}"
    actions:
      - variables:
          t_ext: "{{ states('sensor.hcygnus171_outdoor_temp') | float }}"
          # 45 °C de retour à -5 °C dehors, 30 °C à +15 °C, bornée par ST07/ST08
          brut: "{{ 45 + (t_ext + 5) * (30 - 45) / 20 }}"
          cible: "{{ ([30, [45, (brut * 2) | round / 2] | min] | max) }}"
          actuelle: "{{ states('number.hcygnus171_setpoint_heating') | float(0) }}"
      - if: "{{ (cible - actuelle) | abs >= 0.5 }}"
        then:
          - action: number.set_value
            target:
              entity_id: number.hcygnus171_setpoint_heating
            data:
              value: "{{ cible }}"
```

Conseils :
- commence en **mode virtuel** : calcule `cible` dans un capteur template et compare-la
  quelques semaines à la consigne fixe avant d'activer l'écriture ;
- prévois un retour à la consigne d'origine si la sonde extérieure ou la passerelle
  devient indisponible ;
- la température de départ (BEWOT), l'état du compresseur et ses heures de marche
  permettent de vérifier que la PAC suit sans multiplier les cycles courts.

## 2. Mode chaud / froid

Boutons **Démarrer en chaud** (registre 1283 ← `0x8080`) et **Démarrer en froid**
(registre 1283 ← `0x4040`). Ce sont les seules valeurs que la doc autorise : n'écris
jamais d'autres bits dans ce registre.

Avec le réglage d'usine (CF28 = 0, sélection au clavier prioritaire), le clavier de la PAC
reste utilisable. Autre solution prévue par le constructeur : imposer le mode par un
contact sec sur l'entrée numérique configurée en « Cool/heat » (ID2 en usine) avec
CF28 = 1. Dans ce cas, le choix du mode au clavier est désactivé.

Un changement de mode est une opération rare (changement de saison) : ne l'automatise pas
sur une condition qui peut osciller.

## 3. Marche / arrêt

- **Arrêter** : bouton qui écrit `0x0001` dans le registre 1281.
- **Remettre en marche** : bouton « Démarrer en chaud » ou « Démarrer en froid ».
- **État** : capteur binaire « Unité en marche » (registre 1281, bit 8).

Pour une mise en veille commandée par une automatisation, un **contact sec** sur l'entrée
« On/off à distance » (ID5 en usine) est souvent plus robuste que le Modbus. Avec la
polarité d'usine (CF16 = 1), l'entrée est active contact **ouvert**. Un relais câblé en
contact normalement fermé laisse donc la PAC en marche si le relais ou Home Assistant
tombe en panne.

À vérifier avant d'arrêter la PAC en hiver : le comportement de la protection hors-gel
(résistances, circulateur) quand l'unité est à l'arrêt ou en off à distance.

## Paramètres de la machine utiles

| Paramètre | Rôle | Usine |
|---|---|---|
| CF03 | sonde de régulation : 0 = BEWIT (retour), 1 = BEWOT (départ) | 0 |
| CF07 | configuration de BAT1 (3 = air extérieur) | 3 |
| CF08 / CF09 / CF10 | fonction des entrées ID1 / ID2 / ID5 (3 = on/off à distance, 4 = cool/heat) | 2 / 4 / 3 |
| CF12 à CF16 | polarité des entrées (0 = active fermée, 1 = active ouverte) | 1 |
| CF28 | sélection du mode : 0 clavier, 1 entrée numérique, 2 entrée analogique | 0 |
| CF34 | adresse série Modbus (1 à 247) | 1 |
| ST01 / ST03 | consigne froid / chaud | 13 / 40 °C |
| ST05–ST06 / ST07–ST08 | bornes des consignes froid / chaud | 4–25 / 25–45 °C |

Les valeurs d'usine peuvent varier selon le modèle : relève-les sur la machine avant de
modifier quoi que ce soit.
