# README – Pipeline d’Extraction des Données HDRO API

## Objectif

Ce projet permet d’extraire automatiquement les données du **Human Development Report Office (HDRO)** du **PNUD** via son API officielle.
L’objectif est de récupérer :

* **Tous les indicateurs disponibles** (codes + descriptions)
* **Les données de plusieurs pays et années**
* **Exporter les résultats en CSV** pour analyse et visualisation

---

## Contenu du pipeline

Le projet contient deux fonctions principales :

1. **`get_indicators(apikey)`**

   * Récupère la liste complète des indicateurs (IDH, espérance de vie, RNB, CO₂, etc.).
   * Résultat : un fichier `hdro_indicators.csv` contenant le code et la description de chaque indicateur.

2. **`extraction_data_hdro(countries, years, apikey)`**

   * Extrait toutes les données des indicateurs pour une liste de **pays** et **années**.
   * Résultat : un fichier `hdro_data.csv` avec les valeurs pour chaque indicateur, pays et année.

---

## Installation

1. **Cloner le dépôt**

   ```bash
   git clone https://github.com/ton-projet/hdro-pipeline.git
   cd hdro-pipeline
   ```

2. **Créer un environnement virtuel (optionnel mais recommandé)**

   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows
   ```

3. **Installer les dépendances**

   ```bash
   pip install -r requirements.txt
   ```

---

## API Key

Pour utiliser l’API HDRO, tu dois :

1. Créer un compte sur [https://hdrdata.org](https://hdrdata.org).
2. Vérifier ton email.
3. Récupérer ta **clé API** reçue par email.
4. Remplacer `"TA_CLE_API"` par ta clé dans le script.

---

## 🖥️ Exemple d’utilisation

Exemple pour extraire les données de **1990 à 2024** pour :

* Sénégal (`SEN`)
* Togo (`TGO`)
* Bénin (`BEN`)
* Burkina Faso (`BFA`)

```python
if __name__ == "__main__":
    api_key = "TA_CLE_API"  # Remplace par ta vraie clé API
    countries = ["SEN", "TGO", "BEN", "BFA"]
    years = list(range(1990, 2025))
    
    # Récupérer la liste des indicateurs
    indicators_df = get_indicators(api_key)
    indicators_df.to_csv("hdro_indicators.csv", index=False)
    
    # Récupérer les données
    df_hdro = extraction_data_hdro(countries, years, api_key)
    df_hdro.to_csv("hdro_data.csv", index=False)
```

---

## Résultats attendus

* **`hdro_indicators.csv`** : liste complète des indicateurs disponibles (code + description).
* **`hdro_data.csv`** : données brutes pour tous les indicateurs des pays sélectionnés (1990–2024).

---

## Améliorations possibles

* Ajouter une **visualisation automatique** (graphiques matplotlib/seaborn).
* Intégrer le pipeline dans un **dashboard interactif** (Streamlit, Dash).
* Stocker les données dans une **base SQL** pour des analyses plus complexes.
* Automatiser l’extraction régulière avec un **cron job / CI/CD**.

