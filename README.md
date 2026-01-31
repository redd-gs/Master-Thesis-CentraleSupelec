# Master's Thesis - Satellite Imagery for "Blue Carbon"

## 🌍 Overview

This repository contains my final year internship thesis on satellite imagery for blue carbon, focusing on mangrove detection and carbon stock estimation. The thesis is available in both French and English versions.

---

## 📁 Repository Structure

```
Mémoire_de_Stage/
├── README.md (this file)
├── .gitignore
├── fr/          # French version - Contains the PDF of the thesis in French
│   ├── texte.pdf (complete thesis in French)
│   ├── fiche_resume.pdf (summary sheet in French)
│   └── *.tex (LaTeX source files)
└── en/          # English version - Contains the PDF of the thesis in English
    ├── text.pdf (complete thesis in English)
    └── *.tex (LaTeX source files)
```

**Note:** The `fr/` folder contains the thesis PDF in **French**, while the `en/` folder contains the thesis PDF in **English**. LaTeX source files and images are excluded from Git tracking via `.gitignore`.

---

## 🎓 Author
**Alexandre GARS**  
CentraleSupélec - Department of Design and System Sciences  
Academic Year: 2024-2025

---

## 🔬 Research Context

### Research Laboratories
- **SONDRA** (CentraleSupélec ONERA NUS DSO Research Alliance), Orsay, France
  - Partnership: CentraleSupélec, ONERA (French Aerospace Lab), NUS (National University of Singapore), DSO (Defence Science Organisation of Singapore)
- **NUS** (National University of Singapore) - Department of Electrical Engineering and Computer Science

### Supervisors
- Prof. Laetitia Thirion-Lefevre (SONDRA)
- Prof. Régis Guinvarc'h (SONDRA)
- Dr. Michaël Dell'Aiera (NUS)
- Dr. Koenraad Mouthaan (NUS)
- Dr. Afreen Siddiqi (MIT - Systems expert)

---

## 📊 Research Topic

### Main Question
How can space technologies and artificial intelligence, coupled with environmental sciences, enable us to study key issues related to coastal ecosystems, particularly mangroves: estimating their carbon stocks and mapping them precisely?

### Key Challenges
- **Foliage density** complicates soil carbon stock estimation via satellite imagery
- **Incomplete data** - Detection models rely on sometimes outdated information
- **Complex dynamics** - Accounting for deforestation, tides, and temporal variations
- **Accessibility** - Mangroves are poorly accessible and undetectable at high tide with conventional optical imagery

### Scientific Context
Mangroves constitute exceptional ecosystems:
- **Carbon sequestration rate** 4-10× higher than most terrestrial forests
- Cover only ~0.1% of Earth's land surface but play a major role in organic carbon burial
- Contribute to ~50% of carbon burial in marine sediments despite occupying only 0.2% of ocean surface

---

## 🚀 Technologies & Methods

### Satellite Imagery
- **Sentinel-1** (SAR radar) - All-weather, day/night imaging with canopy penetration
- **Sentinel-2** (optical) - High spatial and spectral resolution
- **Teleos-2** (high-resolution radar)
- **DS-EO** (high-resolution optical)

### Artificial Intelligence
- **AlphaEarth Foundations** (Google DeepMind) - Foundational model with 64-dimensional pixel embeddings
- **Deep Learning** - Vision transformers with attention mechanisms
- **Machine Learning** - Random Forest, XGBoost
- **Computer Vision** - CNN, fully connected networks

### Tools & Platforms
- Python (GDAL, Rasterio)
- Google Earth Engine
- QGIS
- SentinelHub

### Case Study
**Pulau Ubin**, Singapore - Chosen for its diverse coastal ecosystems and accessibility for field validation

---

## 📄 Available Documents

### French Version (fr/)
- **texte.pdf** - Complete thesis in French
- **fiche_resume.pdf** - Summary sheet in French

### English Version (en/)
- **text.pdf** - Complete thesis in English (translation of the French version)

---

## 🔑 Keywords

Blue Carbon • Mangroves • Satellite Imagery • Remote Sensing • Artificial Intelligence • Deep Learning • Carbon Sequestration • Coastal Ecosystems • Sentinel-1 • Sentinel-2 • Climate Change • Environmental Sciences

---

## 📈 Key Contributions

1. **Mangrove Mapping** - Developed deep learning models using AlphaEarth embeddings to refine Global Mangrove Watch Project labels
2. **Literature Review** - Comprehensive analysis of carbon stock estimation methods in mangroves
3. **Methodology** - Novel approach combining foundational models with spectral indices for improved classification
4. **Uncertainty Analysis** - Framework for quantifying uncertainties in carbon stock estimation

---

## 📖 Publication Target

**IGARSS Conference** (International Geoscience and Remote Sensing Symposium)  
Washington D.C., August 2026  
Submission deadline: January 2026

---

*This work is part of a research approach aimed at improving our understanding and ability to map and assess mangrove carbon stocks, which are key ecosystems in the fight against climate change.*

## Résumé du sujet

### Problématique principale
Comment les technologies spatiales et d'intelligence artificielle couplées aux sciences environnementales permettent-elles d'étudier les enjeux clés liés aux écosystèmes côtiers et particulièrement les mangroves : l'estimation de leurs stocks de carbone et leur cartographie précise ?

### Contexte scientifique
Les mangroves constituent des écosystèmes exceptionnels :
- **Séquestration de carbone** : elles ont un taux de séquestration de carbone 4 à 10 fois supérieur à la plupart des forêts terrestres
- **Impact disproportionné** : bien qu'elles ne couvrent que ~0,1% de la surface terrestre mondiale, elles jouent un rôle majeur dans l'enfouissement du carbone organique
- **Écosystèmes fragiles** : difficiles à analyser en raison de leur densité de feuillage, leur accessibilité limitée et les variations dues aux marées

### Défis techniques abordés
1. **Limitations de l'imagerie satellitaire** : la densité du feuillage complique l'estimation des stocks de carbone du sol
2. **Données incomplètes** : les modèles de détection s'appuient sur des données parfois obsolètes
3. **Dynamiques complexes** : prise en compte des défrichages, marées et autres variations temporelles
4. **Accessibilité** : mangroves peu accessibles et indétectables en cas de haute marée avec l'imagerie optique classique

### Technologies et méthodes utilisées
- **Imagerie satellitaire** : utilisation notamment de Sentinel-1 (radar) capable de fournir des images par tous les temps, de jour comme de nuit
- **Intelligence artificielle** : exploitation de modèles fondationnels qui regroupent et compactent des milliers de données satellitaires
- **Approche multispectrale** : combinaison d'images satellitaires optiques, radar et lidar

## Contenu des chapitres

Le mémoire est structuré autour de plusieurs axes :
1. **Chapitre 1** : Présentation du cadre de travail et définition du sujet
2. **Autres chapitres** : Analyses approfondies des problématiques liées aux mangroves, méthodologies développées et résultats obtenus
3. **Conclusion** : Synthèse des apports du travail et perspectives

## Mots-clés
- Carbone bleu
- Mangroves
- Imagerie satellitaire
- Sentinel-1
- Intelligence artificielle
- Écosystèmes côtiers
- Séquestration de carbone
- Télédétection

## Fichiers disponibles
- `texte.pdf` : Mémoire complet
- `fiche_resume.pdf` : Fiche résumé du stage

---

*Ce travail s'inscrit dans une démarche de recherche visant à améliorer notre compréhension et notre capacité à cartographier et évaluer les stocks de carbone des mangroves, écosystèmes clés dans la lutte contre le changement climatique.*

---

*Ce mémoire est disponible en version française et anglaise. Pour les versions traduites, voir le README.md.*
