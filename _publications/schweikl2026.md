---
title: "Machine Learning Forecasting of the Geomagnetic Hp30 Index"
authors: "Felix Schweikl, Fabian Scheipl, Elena A. Kronberg, Jürgen Matzka"
venue: "JGR: Machine Learning and Computation"
date: 2026-09-11
excerpt: "Journal Publication. This work presents a machine learning approach to forecasting the geomagnetic Hp30 index up to 21 hours ahead using a direct forecasting strategy. The models use input data from the preceding 12 hours, including solar wind measurements from the ACE  spacecraft, seasonal input data and past Hp30 index values."
bibtexurl: '/files/schweikl2026.bib'
paperurl: "https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2026JH001348"
bibtex: |
  @article{https://doi.org/10.1029/2026JH001348,
    author = {Schweikl, Felix and Scheipl, Fabian and Kronberg, Elena A. and Matzka, Jürgen},
    title = {Machine Learning Forecasting of the Geomagnetic Hp30 Index},
    journal = {Journal of Geophysical Research: Machine Learning and Computation},
    volume = {3},
    number = {6},
    pages = {e2026JH001348},
    doi = {https://doi.org/10.1029/2026JH001348},
    url = {https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/2026JH001348},
    eprint = {https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/2026JH001348},
    note = {e2026JH001348 2026JH001348},
    abstract = {Abstract The Hp30 geomagnetic index reflects the geomagnetic disturbances on a planetary scale with a high temporal resolution of 30 min. In this work, we develop forecasting models of Hp30 for horizons of 0.5, 3, 6, and 9 h ahead using extreme gradient boosting (XGBoost) algorithm. We develop a separate model for each of the horizons, and use the time-history of solar wind data provided by the Advanced Composition Explorer (ACE) mission at the L1 point, as well as the history of the Hp30 index. We evaluate the performance of the models using various metrics and show strong predictive performance, especially for the events with Hp30 values up to 7. The overall performance decreases for strong events driven by the coronal mass ejections (CMEs), especially for longer horizons of 6 and 9 h ahead. These results provide a useful methodological framework that includes multi-hour predictions of the Hp30 and can also be applied to forecasting other geomagnetic indices.},
    year = {2026}
  }



    
---

This study follows up on my Master's thesis and further improves the forecasting performance of the geomagnetic Hp30 index. The machine learning technique XGBoost was used to predict the Hp30 index up to 21 hours ahead using a direct forecasting strategy. The models use input data from the preceding 12 hours, including solar wind measurements from the ACE spacecraft, seasonal input data and past Hp30 index values. The forecast performance is evaluated on various metrics, and some forecasting examples for magnetic storms are provided.
This work was conducted in collaboration with Fabian Scheipl, Elena A. Kronberg and Jürgen Matzka.


📄 [PDF herunterladen](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2026JH001348) 
📜 [BibTeX anzeigen](/files/schweikl2026.bib)