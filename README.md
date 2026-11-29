# hcygnus2mqtt

Intégration **Home Assistant** des pompes à chaleur **MTA HCygnus Tech** (modèle de
référence : HCygnus Tech 171) par leur liaison **Modbus RTU**.

Le régulateur de ces PAC est un **Dixell IC121CX**. MTA ne publie pas sa table Modbus,
mais l'a transmise sur demande (nov. 2026) : `registers/hcygnus_tech.yaml` reprend
désormais les adresses **documentées** (sondes, consignes, états, relais, alarmes,
compteurs, commandes de marche/arrêt et de mode). Le projet se déroule en deux phases :

| | Phase 1 — Vérification | Phase 2 — Home Assistant |
|---|---|---|
| **But** | confirmer sur la machine les registres de la doc (décalage d'adresse, échelle) | publier et piloter la PAC dans Home Assistant |
| **Matériel** | clé USB-RS485 + ordinateur portable | clé USB-RS485 ou passerelle RS485 ↔ Ethernet/Wi-Fi, dans la chaufferie |
| **Outils** | `probe`, `scan`, `find`, `watch`, `diff`, `read` | `run` (passerelle MQTT + auto-découverte) |
| **Guide** | [docs/PHASE1_IDENTIFICATION.md](docs/PHASE1_IDENTIFICATION.md) | [docs/PHASE2_HOME_ASSISTANT.md](docs/PHASE2_HOME_ASSISTANT.md), [docs/PILOTAGE.md](docs/PILOTAGE.md) |

```
 PAC (extérieur) ──RS485, ~20 m── chaufferie ── clé USB / passerelle ── hcygnus2mqtt ──MQTT── Home Assistant
```

Câblage et vérification de l'option RS485 : [docs/CABLAGE.md](docs/CABLAGE.md).
Commandes, consignes, loi d'eau et précautions : [docs/PILOTAGE.md](docs/PILOTAGE.md).

> ⚠️ **Projet communautaire, non affilié à MTA.** La table livrée suit la documentation
> du fabricant, mais tous ses registres restent `verified: false` tant qu'ils n'ont pas été
> confirmés sur une vraie machine (notamment le décalage d'adresse de ±1 et l'échelle des
> températures). Les écritures sont désactivées par défaut.

## Feuille de route

**Phase 1 — Vérification**
- [x] Outils de découverte : `probe`, `scan`, `find`, `watch`, `diff`, `read`
- [x] Référence du régulateur : Dixell IC121CX (doc MTA)
- [x] Table Modbus documentée intégrée (`registers/hcygnus_tech.yaml`)
- [ ] Vérifier la présence du kit RS485 (Dixell XJRS485) sur la PAC
- [ ] Établir la liaison (`probe`) : 9600 bauds 8N1 attendus, adresse = paramètre CF34
- [ ] Confirmer le décalage d'adresse et l'échelle (températures d'eau et extérieure)
- [ ] Confirmer consignes, états, relais et alarmes (`watch`)
- [ ] Tester une écriture de consigne, puis les commandes marche / arrêt / mode

**Phase 2 — Home Assistant**
- [x] Passerelle Modbus → MQTT avec auto-découverte HA
- [x] Liaison RTU (clé USB) ou TCP (passerelle RS485 ↔ Ethernet/Wi-Fi)
- [ ] Câble RS485 PAC → chaufferie
- [ ] Mise en service avec la table vérifiée
- [x] Commandes de type bouton (marche chaud / froid, arrêt) et anti-rafale d'écritures
- [x] Contrôle par relecture des écritures ignorées par le régulateur
- [ ] Commandes (consignes) depuis Home Assistant, sur table vérifiée
- [ ] Loi d'eau dans Home Assistant (exemple d'automatisation)
- [ ] Tableau de bord Home Assistant d'exemple

## Installation

```bash
git clone https://github.com/pduparc40/hcygnus2mqtt.git
cd hcygnus2mqtt
python3 -m venv .venv
. .venv/bin/activate          # Windows : .venv\Scripts\activate
pip install -e .
hcygnus2mqtt --help
```

## Phase 1 en bref

```bash
hcygnus2mqtt probe --port COM3 --units 1-10                          # la PAC répond-elle ?
hcygnus2mqtt scan --port COM3 holding:250-270 holding:765-775 holding:1535-1540 -o scan_ref.csv
hcygnus2mqtt find scan_ref.csv 44.8 39.6 12.5                         # valeurs lues sur l'afficheur
hcygnus2mqtt watch --port COM3 holding:765-775 --noise 2              # puis change la consigne au clavier
```

Exemple de sortie de `find` :

```
44.8 → 1 candidat(s)
  holding    257  brut=  448  ×0.1 = 44.8   (écart 0.00)
…
```

## Phase 2 en bref

```bash
cp config.example.yaml config.yaml    # liaison, broker MQTT, options
hcygnus2mqtt run -c config.yaml
```

L'appareil « PAC centrale » apparaît dans l'intégration MQTT de Home Assistant.
Service permanent : `contrib/hcygnus2mqtt.service` (systemd) ou `docker compose up -d`.

## Format de la table de registres

```yaml
registers:
  - key: water_out_temp          # identifiant (topics, entity_id)
    name: Température départ eau
    table: holding               # holding | input | coil | discrete
    address: 257                 # adresse 0-based
    type: int16                  # int16 | uint16 | int32 | uint32 | bool
    scale: 0.1
    unit: "°C"
    device_class: temperature
    state_class: measurement
    verified: true
    note: "= afficheur sur 3 relevés"

  - key: compressor_on
    name: Compresseur
    component: binary_sensor     # sensor | binary_sensor | number | select | switch | button
    address: 2050
    bit: 8                       # un bit d'un registre d'état

  - key: setpoint_heating
    name: Consigne chaud
    component: number
    address: 771
    scale: 0.1
    min: 25
    max: 45
    writable: true
    min_write_interval: 900      # au plus une écriture tous les 1/4 h

  - key: cmd_start_heating
    name: Démarrer en chaud
    component: button            # écrit press_value à chaque appui, jamais lu
    address: 1283
    press_value: 0x8080
```

## Développement

```bash
pip install -e ".[dev]"
pytest
ruff check .
```

## Historique

Une variante avec transport LoRaWAN (Dragino RS485W-LB) a été explorée puis écartée au
profit d'un câble : pas de temps réel et commandes différées. Elle reste disponible dans
la branche [`archive/lorawan`](https://github.com/pduparc40/hcygnus2mqtt/tree/archive/lorawan).

## Contribuer

La contribution la plus utile : **une table de registres vérifiée** pour ton modèle (020 à
301), avec la référence du régulateur. Utilise le modèle d'issue « Table de registres ».

## Licence

Apache 2.0 — voir [LICENSE](LICENSE).
