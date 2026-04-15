# Alerte audio HomePod sur détection NVR

Procédure pour faire lire un mémo vocal dissuasif sur le HomePod mini de la
cuisine quand un capteur NVR Hikvision remonté par Home Assistant passe à
`on`.

## Architecture

```
NVR Hikvision ──alertStream──▶ Home Assistant (192.168.1.63)
                                      │
                                      │ HomeKit Bridge (port 21063)
                                      ▼
                              App Maison (iOS)
                                      │
                                      │ Automation "capteur détecte"
                                      ▼
                              Raccourci "Alerte HomePod"
                                      │
                                      ▼
                              HomePod mini Cuisine
```

## Prérequis validés

- [x] NVR Hikvision : détection mouvement + VCA fonctionnels
- [x] Home Assistant reçoit les événements via alertStream
- [x] 6 automations HA actives et testées
- [x] HomeKit Bridge déployé (config entry "HA Bridge NVR:21063")
- [x] Mémo vocal "Message dissuasif" existe dans Dictaphone
- [ ] **Hub domestique Apple actif 24/7** (voir section Hub)

## Capteurs exposés par le HomeKit Bridge

| Entity ID | Zone | À sonoriser ? |
|---|---|---|
| `binary_sensor.network_video_recorder_channel_1_mouvement` | Salon D1 | Oui |
| `binary_sensor.network_video_recorder_channel_2_mouvement` | Portail D2 | Oui |
| `binary_sensor.network_video_recorder_channel_2_field_detection` | Intrusion D2 | Oui |
| `binary_sensor.network_video_recorder_channel_2_line_crossing` | Franchissement D2 | Optionnel |
| `binary_sensor.network_video_recorder_channel_2_face_detection` | Visage D2 | Oui |
| `binary_sensor.network_video_recorder_channel_3_mouvement` | Poulailler D3 | Oui |
| `binary_sensor.network_video_recorder_channel_1_disk_error` | Diagnostic | Non |
| `binary_sensor.network_video_recorder_channel_1_disk_full` | Diagnostic | Non |
| `binary_sensor.network_video_recorder_channel_1_recording_failure` | Diagnostic | Non |

## Étape 1 — Appairer HA HomeKit Bridge avec l'app Maison

1. Dans Home Assistant : **Paramètres → Appareils et services → HomeKit Bridge**
   → cliquer l'entry "HA Bridge NVR:21063".
2. Afficher le QR code (ou le code à 8 chiffres dans les notifications HA).
3. Sur iPhone : **app Maison → + → Ajouter un accessoire** → scanner le QR.
4. Assigner chaque capteur à une pièce (Salon, Portail, Poulailler...).
5. Vérifier que les 6 capteurs apparaissent bien dans l'app Maison.

## Étape 2 — Créer le raccourci "Alerte HomePod"

Dans l'app **Raccourcis** (iOS) → **+ Nouveau raccourci** :

1. **Action 1** : `Régler la destination audio de la lecture`
   - Appareil : **HomePod Cuisine**
   - Volume : **80–100 %** (ajuster selon le besoin dissuasif)
2. **Action 2** : `Lire un mémo vocal`
   - Mémo : **Message dissuasif** (sélection directe, pas de recherche)
3. Nommer le raccourci : **Alerte HomePod**
4. **Supprimer toute action** "Rechercher dans Dictaphone" si proposée par
   défaut — elle casse le raccourci quand déclenché par Maison.

> Option jour/nuit : dupliquer le raccourci en "Alerte jour" et
> "Alerte nuit" avec des mémos et volumes différents, puis gérer la
> condition d'heure dans l'automation Maison.

## Étape 3 — Tester le raccourci

1. Dans Raccourcis, appuyer ▶︎ sur **Alerte HomePod**.
2. Le son doit sortir **exclusivement** sur le HomePod Cuisine.
3. Si le son sort sur l'iPhone : l'action "Régler la destination audio"
   a échoué → vérifier que le HomePod est bien visible sur le même
   réseau WiFi et dans la même Maison iCloud.

## Étape 4 — Créer les automations dans l'app Maison

Pour **chaque capteur à sonoriser**, répéter :

1. App **Maison → Automatisation → +**
2. **"Un capteur détecte quelque chose"**
3. Choisir le capteur (ex. `NVR Portail Mouvement`) → **Détecte un mouvement**
4. Heure : **N'importe quand** (ou conditionner si besoin).
5. Personnes : **N'importe qui est à la maison ou absent** (24/7).
6. **Suivant**.
7. Descendre tout en bas de la liste d'actions :
   **"Convertir en raccourci"** (ou "Exécuter un raccourci" selon iOS).
8. Dans l'éditeur de raccourci : ajouter **Exécuter Alerte HomePod**,
   supprimer toute action auto-générée (scène, allumage...).
9. **Terminé**.

### Capteurs à automatiser (5 automations)

- [ ] Salon D1 — Mouvement
- [ ] Portail D2 — Mouvement
- [ ] Portail D2 — Field detection (intrusion)
- [ ] Portail D2 — Face detection (visage)
- [ ] Poulailler D3 — Mouvement

Le line_crossing D2 est optionnel (souvent redondant avec field_detection).

## Hub domestique Apple (obligatoire)

**Une automation Apple Home nécessite un hub 24/7** qui reste à la maison :

| Appareil | Peut être hub ? |
|---|---|
| HomePod mini (gen 1/2) | **Oui** |
| HomePod (gen 1/2) | Oui |
| Apple TV HD / 4K | Oui |
| iPad (toujours à la maison, connecté) | Oui |
| iPhone | **Non** (se déplace) |

**Bonne nouvelle** : le HomePod mini gen 2 de la cuisine **est déjà**
un hub domestique automatiquement. Vérifier dans :
**app Maison → icône Maison (haut gauche) → Réglages de la maison →
Hubs et passerelles**. Le HomePod doit apparaître comme **"Connecté"**.

Si aucun hub n'est listé : les automations ne se déclencheront que
quand un iPhone est présent et déverrouillé → cas d'usage cassé.

## Dépannage

| Symptôme | Cause probable | Action |
|---|---|---|
| Pas de son HomePod au test du raccourci | Destination audio non appliquée | Reconstruire l'action "Régler la destination audio" |
| Son sur iPhone au lieu du HomePod | HomePod hors WiFi ou hors Maison iCloud | Vérifier WiFi + compte iCloud partagé |
| Automation Maison ne se déclenche pas | Hub domestique inactif | Vérifier section Hub ci-dessus |
| Déclenchement en rafale (spam) | Capteur NVR qui oscille | Ajouter temporisation 30 s dans le raccourci (action "Attendre" + drapeau) |
| Mémo ne joue pas | Action "Rechercher dans Dictaphone" présente | Supprimer cette action, garder uniquement "Lire un mémo vocal" |

## Anti-spam (optionnel)

Pour éviter 10 lectures en 30 secondes, ajouter au début du raccourci :

1. `Obtenir la valeur de "last_alert" depuis Éphémère`
2. `Si` la valeur est vide ou plus vieille que 60 s → continuer ;
   sinon → `Arrêter ce raccourci`
3. `Définir la valeur "last_alert"` à **Date actuelle**

Alternative plus simple : faire l'anti-spam côté Home Assistant avec un
`throttle` dans l'automation HA avant que l'état `on` ne soit propagé au
HomeKit Bridge.
