# Tazzdel-Biwaire Maison Auto Card

La maison animée de **tazzdel** en carte Home Assistant : panneaux solaires, batteries, ballon d'eau chaude, borne de recharge, robots et l'assistante NOVA. Les flux d'énergie bougent en direct.

La carte **trouve toute seule** ton installation **Zendure** (SolarFlow, Hyper…) ou **Izypower / Isypower** (Titan, Link…), ainsi que ton compteur réseau, ta production solaire, ta voiture et ton ballon.

| Zendure | Izypower |
|---|---|
| ![Zendure](images/zendure.jpg) | ![Izypower](images/izypower.jpg) |

## Deux vues

La carte contient la **Maison** et la **Ville Éco** de tazzdel. Touche ou clique la flèche sur le côté ; sur smartphone et tablette, tu peux aussi glisser le doigt. La carte retient la dernière vue choisie sur chaque appareil. La Ville Éco reprend les capteurs de la Maison et affiche jusqu'à 4 batteries.

```yaml
show_city: true          # false = Maison seule
city_title: Mon énergie  # facultatif
```

## Installation

**Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/Tazzdel-Biwaire-maison_auto_card`.

**Home Assistant 2026.10 ou plus ancien** : HACS → Dépôts personnalisés → même lien (type *Dashboard*) → Télécharger.

**Manuelle** : copie `dist/tazzdel-biwaire-maison-auto-card.js` dans `/config/www/`, puis ajoute la ressource `/local/tazzdel-biwaire-maison-auto-card.js` (type *Module JavaScript*).

🔄 Après une mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

Ajoute la carte **« Tazzdel-Biwaire Maison Auto (Zendure, Izypower) »** et laisse tout vide : un assistant s'ouvre et affiche ce qu'il a trouvé. Tu valides et c'est parti.

```yaml
type: custom:tazzdel-biwaire-maison-auto-card
```

Animations, prix de l'électricité et heures creuses se règlent dans le menu ☰ de la carte.

## Chauffage, chauffe-eau et caméras

- **Chauffage** : une bulle « Chauffage » s'affiche sur la maison (puissance, zones en chauffe). Touche-la pour régler chaque thermostat : consigne − / +, modes (Arrêt, Chauffe, Auto…) et préréglages (Éco, Confort…). Sans réglage, la carte prend tous tes thermostats (`climate`).
- **Chauffe-eau** : touche le ballon pour le mettre en marche ou à l'arrêt, changer la consigne et le mode (Éco, Boost…). Ça marche avec une entité `water_heater`, `switch`, `input_boolean` ou `climate`. Le graphique reste accessible avec le bouton 📈. Avec une 2ᵉ sonde (bas du ballon), une bulle « Bas du ballon » s'affiche sous le ballon et la bulle du haut devient « Haut du ballon ».
- **Caméras** : le bouton 📷, au-dessus du plein écran, ouvre toutes tes caméras. Touche une caméra pour l'agrandir.

```yaml
water_heater_temp_bottom: sensor.xxx_temperature_bas   # 2e sonde, facultatif
water_heater_entity: water_heater.xxx
heating_power: sensor.xxx_chauffage_puissance   # facultatif
heating:                                         # vide = tous les thermostats
  - entity: climate.salon
    name: Salon
    power: sensor.xxx_radiateur_salon_puissance  # facultatif
  - entity: climate.pac
cameras:                                         # vide = toutes les caméras
  - camera.piscine
show_heating: true
show_cameras: true
```

## Scènes et scripts

Le bouton ▶ (au-dessus de 📷) ouvre tes scènes, scripts, automatisations et boutons sous forme de tuiles. Un toucher les lance. La tuile affiche « en cours… » tant qu'un script tourne, puis « ✓ lancé ».

```yaml
scripts:
  - entity: script.ecs_force_palier
    name: ECS - Forçage par palier
    icon: 🔥
  - entity: scene.modes_avant_planning_voiture
    name: Avant planning voiture
scripts_show_ids: false   # true = affiche script.… sous le titre
```

## Prix, heures creuses et seuils

Tout se règle dans l'éditeur visuel (sections « Prix, heures creuses et seuils » et « Affichage et animations ») ou dans le menu ☰ de la carte.

```yaml
price_buy: 0.2516            # €/kWh
price_buy_offpeak: 0.1696    # prix heures creuses (0 = même prix)
price_sell: 0.13
offpeak_periods: "22:00-06:00, 13:00-15:00"   # plusieurs plages possibles
offpeak_entity: binary_sensor.xxx_heures_creuses   # facultatif, passe avant les plages
soc_min: 15                  # alerte batterie par défaut
ev_target: 80                # charge max de la voiture (vert quand atteinte)
ev_target_entity: number.xxx_charge_limit          # facultatif
batteries:
  - level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out
    soc_min: number.xxx_min_soc   # ou un nombre · vide = cherché automatiquement
```

## Réglages dans l'éditeur (facultatif)

Remplis seulement ce qui est mal trouvé. Ce qui est rempli dans l'éditeur passe avant la détection.

```yaml
type: custom:tazzdel-biwaire-maison-auto-card
grid: sensor.xxx_total_active_power        # + = achat
solar: sensor.xxx_output_power
ev: sensor.xxx_charging_power
ev_soc: sensor.xxx_state_of_charge
water_heater: sensor.xxx_puissance
water_heater_temp: sensor.xxx_temperature
brand: izypower                             # ou zendure (vide = automatique)
batteries:
  - name: Titan
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out
  - name: Link
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out
```

- Jusqu'à 5 batteries. Sans 5ᵉ batterie, la case du bas affiche le **Total**.
- Puissance : **+ = décharge**. Un `-` devant le capteur inverse son signe. Deux capteurs se combinent avec `|`, par exemple `sensor.xxx_pack_input_power|-sensor.xxx_output_pack_power` (Zendure).
- `invert_grid: true` / `invert_battery: true` inversent tout le réseau ou toutes les batteries si le sens est faux.

### Capteurs détectés

| Marque | Niveau | Puissance |
|---|---|---|
| Zendure | `…_electric_level` | `…_pack_input_power` (décharge) et `…_output_pack_power` (charge) |
| Izypower | `…_pile_average` | `…_bat_in_out` ou `…_ac_input_and_output` |

## Crédits

Création : **tazzdel** · Intégration en carte : **Biwaire**

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant les auteurs et sous la même licence.

## Assistance

L'aide est donnée uniquement pour la version officielle, non modifiée, de ce dépôt.
