# Trip Distance Calculator

> [Version française ci-dessous](#calculateur-de-distance-de-trajet)

A single-page web app that calculates the distance and duration of a trip across multiple waypoints, using real road/path routing from OpenStreetMap (via OSRM).

## Features

- Click on the map to add waypoints; the route is computed automatically once you have at least 2 points.
- Drag any marker to adjust its position — the route recalculates instantly.
- Three travel modes: **Walking**, **Cycling**, **Driving**.
- Switch units between **kilometers** and **miles**.
- **Undo** the last point (button or `Cmd+Z` / `Ctrl+Z`) or **Clear** all points.
- **Save** the current trip as a JSON file (waypoints, distance, duration, mode, unit, route geometry).
- **Import** a previously saved JSON file to visualize it again — markers and route are restored, and the map zooms to fit the trip.

## Usage

A local HTTP server is required — opening `index.html` directly via `file://` may break tile loading and routing requests due to browser security policies.

From the project directory, start any static server, for example:

```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx serve .
```

Then:

1. Open `http://localhost:8000` (or the port your server reports) in any modern browser.
2. Click on the map to drop waypoints in the order you want to travel through them.
3. Pick your travel mode and preferred unit in the toolbar.
4. Use **Save** to download the trip as JSON, or **Import** to load a previously saved one.

## Technical stack

- [Leaflet](https://leafletjs.com/) for the interactive map.
- [OpenStreetMap](https://www.openstreetmap.org/) tiles for the base layer.
- [OSRM](http://project-osrm.org/) public demo server for routing.

## Notes

- Routing relies on a free public OSRM instance — please be respectful with usage.
- OpenStreetMap tile servers may occasionally rate-limit or block requests depending on referrer policy.

---

# Calculateur de distance de trajet

Une application web monopage qui calcule la distance et la durée d'un trajet entre plusieurs points de passage, en utilisant un calcul d'itinéraire réel sur les routes/chemins d'OpenStreetMap (via OSRM).

## Fonctionnalités

- Cliquez sur la carte pour ajouter des points de passage ; l'itinéraire est calculé automatiquement dès qu'il y a au moins 2 points.
- Faites glisser n'importe quel marqueur pour ajuster sa position — l'itinéraire est recalculé instantanément.
- Trois modes de déplacement : **Marche**, **Vélo**, **Voiture**.
- Bascule entre **kilomètres** et **miles**.
- **Annuler** le dernier point (bouton ou `Cmd+Z` / `Ctrl+Z`) ou **Effacer** tous les points.
- **Sauvegarder** le trajet courant dans un fichier JSON (points de passage, distance, durée, mode, unité, géométrie de l'itinéraire).
- **Importer** un fichier JSON précédemment sauvegardé pour le visualiser à nouveau — les marqueurs et l'itinéraire sont restaurés, et la carte se recentre sur le trajet.

## Utilisation

Un serveur HTTP local est requis — ouvrir `index.html` directement via `file://` peut empêcher le chargement des tuiles et des requêtes d'itinéraire à cause des politiques de sécurité du navigateur.

Depuis le dossier du projet, lancez n'importe quel serveur statique, par exemple :

```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx serve .
```

Puis :

1. Ouvrez `http://localhost:8000` (ou le port indiqué par votre serveur) dans un navigateur moderne.
2. Cliquez sur la carte pour placer les points de passage dans l'ordre du trajet.
3. Choisissez le mode de déplacement et l'unité dans la barre d'outils.
4. Utilisez **Save** pour télécharger le trajet en JSON, ou **Import** pour charger un trajet précédemment sauvegardé.

## Stack technique

- [Leaflet](https://leafletjs.com/) pour la carte interactive.
- [OpenStreetMap](https://www.openstreetmap.org/) pour le fond de carte.
- Serveur public de démonstration [OSRM](http://project-osrm.org/) pour le calcul d'itinéraires.

## Remarques

- Le calcul d'itinéraire repose sur une instance publique gratuite d'OSRM — merci d'en faire un usage raisonnable.
- Les serveurs de tuiles OpenStreetMap peuvent parfois limiter ou bloquer les requêtes selon la politique de referer.
