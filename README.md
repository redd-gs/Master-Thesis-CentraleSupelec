# Master's Thesis - Satellite Imagery for "Blue Carbon"

## Overview

This repository contains my final year internship thesis on satellite imagery for blue carbon, focusing on mangrove detection and carbon stock estimation. The thesis is available in both French and English versions.

---


**Note:** The `fr/` folder contains the thesis PDF in **French**, while the `en/` folder contains the thesis PDF in **English**.

---

## Author
**Alexandre GARS**  
CentraleSupélec - Department of Design and System Sciences  
Academic Year: 2024-2025

---

## Research Context

### Research Laboratories
- **SONDRA** (CentraleSupélec ONERA NUS DSO Research Alliance), Orsay, France
  - Partnership: CentraleSupélec, ONERA (French Aerospace Lab), NUS (National University of Singapore), DSO (Defence Science Organisation of Singapore)
- **NUS** (National University of Singapore) - Department of Electrical Engineering and Computer Science

### Supervisors
- Prof. Laetitia Thirion-Lefevre (SONDRA)
- Prof. Régis Guinvarc'h (SONDRA)
- Dr. Michaël Dell'Aiera (NUS)
- Dr. Koenraad Mouthaan (NUS)
- Dr. Afreen Siddiqi (MIT)

---

## Research Topic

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

## Technologies & Methods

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


## Keywords

Blue Carbon, Mangroves, Satellite Imagery, Remote Sensing, Artificial Intelligence, Deep Learning, Carbon Sequestration, Coastal Ecosystems, Sentinel-1, Sentinel-2, Climate Change, Environmental Sciences

---

## Key Contributions

1. **Mangrove Mapping** - Developed deep learning models using AlphaEarth embeddings to refine Global Mangrove Watch Project labels
2. **Literature Review** - Comprehensive analysis of carbon stock estimation methods in mangroves
3. **Methodology** - Novel approach combining foundational models with spectral indices for improved classification
4. **Uncertainty Analysis** - Framework for quantifying uncertainties in carbon stock estimation

---

## Abstract

Vegetated coastal ecosystems occupy only about 0.2% of the ocean surface but contribute to nearly 50% of organic carbon burial in marine sediments. Mangroves, covering approximately 0.1% of Earth's land surface, demonstrate carbon sequestration rates 4 to 10 times higher than most terrestrial forests. However, these ecosystems present significant analytical challenges due to their dense foliage canopy, incomplete and sometimes outdated detection model data, complex dynamics influenced by deforestation and tidal variations, and poor accessibility during high tides.

This thesis explores how space technologies and artificial intelligence, coupled with environmental sciences, enable the study of key issues related to coastal ecosystems, particularly mangroves: carbon stock estimation and precise mapping. The research was conducted at SONDRA laboratory (CentraleSupélec ONERA NUS DSO Research Alliance) in Orsay and at the National University of Singapore (NUS), leveraging expertise in satellite imagery and artificial intelligence.

The methodology combines multi-source satellite imagery (Sentinel-1 SAR radar, Sentinel-2 optical, and high-resolution Teleos-2 and DS-EO data) with advanced AI techniques, particularly foundational models like AlphaEarth from Google DeepMind. This model transforms satellite images into 64-dimensional vector embeddings, enabling each terrestrial pixel to be represented in a common vector space for various geospatial tasks. Deep learning models utilizing vision transformers with attention mechanisms were developed to refine Global Mangrove Watch Project labels, alongside traditional machine learning approaches (Random Forest, XGBoost) for comparison.

The case study focused on Pulau Ubin, Singapore, chosen for its diverse coastal ecosystems and accessibility for field validation. Key contributions include the development of novel deep learning models for mangrove mapping using AlphaEarth embeddings, a comprehensive literature review of carbon stock estimation methods in mangroves, an innovative methodology combining foundational models with spectral indices for improved classification, and a framework for quantifying uncertainties in carbon stock estimation essential for blue carbon credit verification.

The research addresses critical technical challenges including satellite imagery limitations for soil carbon stock estimation through dense canopies, incomplete and outdated data in detection models, complex ecosystem dynamics requiring temporal analysis, and accessibility constraints during tidal variations. The work establishes solid foundations for mangrove mapping and carbon stock estimation, while identifying remaining technical, technological, and scientific challenges requiring interdisciplinary collaboration between scientists, engineers, policymakers, and local communities to achieve effective global-scale mangrove monitoring for biodiversity conservation, climate change mitigation, and sustainable coastal resource management.

---

*This work is part of a research approach aimed at improving our understanding and ability to map and assess mangrove carbon stocks, which are key ecosystems in the fight against climate change.*


