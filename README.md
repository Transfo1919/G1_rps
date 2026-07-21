# ✊✋✌️ RPS — Pierre, Feuille, Ciseaux avec le Unitree G1

Le G1 joue à Pierre-Feuille-Ciseaux contre un adversaire humain : détection du geste par vision, arbitrage automatique, et réponse physique via les mains Inspire RH56E2 + une réaction du robot (wave / reject...).

## 🎯 Architecture

```
Caméra (D435i sur Jetson, ou webcam PC pour les tests)
        ↓
yolo11-rps-detection.pt   → détecte ET classifie pierre/feuille/ciseaux en une passe
        ↓
rps_game.py                → arbitre : qui gagne ?
        ↓
rps_hand.py                → la main du robot joue le coup (avec délai pouce)
        ↓
robot_controller.py (G1ArmActionClient) → réaction du robot (wave si victoire, reject si défaite...)
```

## 📦 Fichiers du module

| Fichier | Rôle |
|---|---|
| `rps_vision.py` | Détecte le geste adverse (webcam/D435i + modèle YOLO) |
| `rps_hand.py` | Fait jouer le coup à la main Inspire RH56E2 (avec délai pouce) |
| `rps_game.py` | Logique d'arbitrage (`RPSGame` : qui gagne, score, historique) |
| `rps_controller.py` | Chef d'orchestre — relie vision + main + réaction |
| `hand_gestures.yaml` | Poses calibrées des 3 gestes pour la main utilisée |
| `yolo11-rps-detection.pt` | Modèle de détection/classification |

## 🧠 Modèle utilisé

**`yolo11-rps-detection.pt`** — fine-tuning YOLO11n sur le dataset Roboflow Rock-Paper-Scissors (par Gholamrezadar), qui **détecte et classifie en une seule passe** (pas besoin d'un pipeline détection-main + classification séparé).

Classes du modèle : `{0: 'Paper', 1: 'Rock', 2: 'Scissors'}`

**Téléchargement — deux sources possibles :**

- **Hugging Face** (recommandé, pas besoin de cloner tout un repo) :
  ```
  https://huggingface.co/Transfo1919/G1_RPS
  ```

- **Repo GitHub d'origine** (source du fine-tuning) :
  ```bash
  git clone https://github.com/Gholamrezadar/yolo11-rock-paper-scissors-detection.git
  # Le .pt est dans weights/yolo11-rps-detection.pt
  ```

> Crédit : ce modèle n'est pas issu de ce projet — il vient du repo `Gholamrezadar/yolo11-rock-paper-scissors-detection` (fine-tuning sur dataset Roboflow RPS). Toute republication doit respecter sa licence d'origine.

## 🎮 Logique de jeu (`rps_game.py`)

```python
BEATS = {
    "pierre":  "ciseaux",
    "ciseaux": "feuille",
    "feuille": "pierre",
}
```
Le robot choisit son coup **aléatoirement** (pas de stratégie d'apprentissage de l'adversaire pour l'instant).

## 🖐️ Poses de la main (`hand_gestures.yaml`)

Chaque geste anime d'abord les 4 doigts, **puis +1 seconde** le pouce (flexion + rotation) suit — évite un conflit mécanique entre les deux axes du pouce.

⚠️ Les poses par défaut (`[1000, 1000, 1000, 1000, 800, 500]`) sont génériques. Il faut les recalibrer pour ta main via un enregistreur de poses par sliders, sinon le pipeline affiche :
```
[WARN] Pose 'pierre' absente du YAML — défaut utilisé
```

## 🧪 Procédure de test (étape par étape)

Tester chaque brique séparément avant le pipeline complet :

```bash
# 1. Logique du jeu seule (sans caméra ni robot)
python3 rps_game.py

# 2. Vision seule — vérifie que les 3 gestes sont bien reconnus
python3 rps_vision.py --source /dev/video9   # webcam PC (Logitech C270)

# 3. Main seule — vérifie les poses
python3.8 rps_hand.py --hand r --geste pierre
python3.8 rps_hand.py --hand r --geste feuille
python3.8 rps_hand.py --hand r --geste ciseaux

# 4. Pipeline complet, sans les mains (juste vision + arbitrage)
python3 rps_controller.py --source /dev/video9 --no-hands

# 5. Pipeline complet avec les mains
python3 rps_controller.py --source /dev/video9 --hand r

# 6. Sur la Jetson (D435i), caméra frontale du G1
python3.8 rps_controller.py --source 4
```

> Tous les fichiers doivent être dans le même dossier, avec `hand_gestures.yaml` et `yolo11-rps-detection.pt` à côté.

## 🕹️ Jouer (commandes en jeu)

```
══════════════════════════════════════
  PIERRE FEUILLE CISEAUX — G1
══════════════════════════════════════
  Entrée → jouer un round
  s      → voir le score
  r      → reset score
  q      → quitter
══════════════════════════════════════
```

## ⚠️ Difficultés rencontrées & solutions

### 1. Détection fiable sur PC, mais pas sur la Jetson/D435i
- **Symptôme** : le modèle détecte parfaitement les 3 gestes sur PC (webcam Logitech C270), mais peine à détecter sur la Jetson avec la caméra D435i intégrée au G1.
- **Pistes explorées** (non toutes confirmées résolues) :
  - Résolution/luminosité différente entre les deux caméras (exposition auto de la D435i)
  - Versions différentes d'`ultralytics` entre l'environnement PC et Jetson
  - Python 3.10 (PC) vs Python 3.8 (Jetson) — comportement de certaines libs
  - Distance sujet/caméra différente de celle utilisée à l'entraînement du modèle
- **Statut** : non résolu définitivement — à surveiller si le comportement persiste après alignement des versions.

### 2. Index caméra incorrect sur la Jetson
- **Symptôme** : `[ERR] Impossible d'ouvrir : 0` — `/dev/video0` ne s'ouvre pas.
- **Cause** : sur le G1, `/dev/video0` est occupé par un autre service (`v4l2-relayd`) ; la caméra frontale utilisable pour la vision est en réalité sur un **autre index**.
- **Solution** : vérifier avec `ls /dev/video*`, puis utiliser `--source 4` (index confirmé pour la caméra frontale du G1).
- **Statut** : résolu.

### 3. Poses YAML incomplètes
- **Symptôme** : `[WARN] Pose 'pierre' absente du YAML — défaut utilisé` (idem feuille/ciseaux).
- **Cause** : le `hand_gestures.yaml` déployé sur le robot ne contenait pas encore les clés `pierre/feuille/ciseaux` calibrées.
- **Solution** : enregistrer les vraies poses via l'enregistreur de poses (sliders) sur la main réelle, puis redéployer le YAML mis à jour sur la Jetson.
- **Statut** : à vérifier après recalibration.

### 4. Conflit mécanique sur le pouce
- **Symptôme** : mouvement saccadé/bloqué si les deux axes du pouce (flexion + rotation) bougent en même temps que les 4 doigts.
- **Solution** : séquencer le mouvement — 4 doigts d'abord, pouce (flexion + rotation) 1 seconde après.
- **Statut** : résolu, intégré dans `rps_hand.py`.

## ➡️ À faire

- [ ] Recalibrer les poses `pierre/feuille/ciseaux` avec les vraies limites de la main droite
- [ ] Diagnostiquer précisément l'écart de détection PC vs Jetson (comparer versions `ultralytics`, tester même résolution/distance)
- [ ] Valider le pipeline complet avec mains + réaction robot sur le G1 en conditions réelles
# G1_rps
