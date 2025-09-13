# Symmetric Non-Negative Matrix Factorization for Image Forgery Detection

This repository hosts the accepted (non-edited) version of the paper:  

**Symmetric Non-Negative Matrix Factorization applied to the detection of communities in graphs and forensic image analysis**  
*Gaël Marec, Nédra Mellouli*  

---

## Paper

The paper investigates the use of **Symmetric Non-Negative Matrix Factorization (SNMF)** for clustering *Forensic Similarity Graphs (FSGs)* in order to localize image forgeries.  
Our approach explores robustness across multiple datasets, including classical splicing datasets (Columbia, DSO-1) and deepfake-oriented datasets (DALLE2, Img2Text2Img).  

---

## Abstract

With the proliferation of data, particularly on social networks, the accuracy of information becomes uncertain. Detecting **image manipulations** has become a major challenge, as forgeries can deceive human observers and affect domains such as journalism and forensic analysis.  

We propose a **community clustering method** based on **non-negative symmetric matrix factorization (SNMF)**, applied to *forensic similarity graphs*. Experiments across several datasets highlight the robustness of our method for localizing forged regions. We also provide:  

- A **new dataset generation process** (Img2Text2Img) using text-to-image models.  
- A **web application** to generate and test visually coherent forged images.  

---

## Method Overview

 
Our method involves:  
1. Splitting the image into overlapping patches.  
2. Building a **Forensic Similarity Graph (FSG)** using a CNN-based similarity measure.  
3. Applying **SNMF clustering** on the similarity matrix to detect communities (forged vs authentic regions).  


<p align="center">
  <img src="images/DiffClustering.jpeg" alt="ComparaisonClust" width="70%">
</p>
<p align="center"><em>Clustering Methods Comparison. SNMF clustering is more intuitive in terms of cluster structure.</em></p>

---

## Datasets

We evaluated our method on four datasets:  

- **Columbia**: Classical splicing dataset with coarse manipulations.  
- **DSO-1**: Higher resolution images with more realistic splicing.  
- **DALLE2**: Forged images generated with *DALL·E 2*.  
- **Img2Text2Img**: A new dataset constructed via automatic text-guided local modifications using *Stable Diffusion*.  

---

## Results

- **Columbia & DSO-1**: Both SNMF and Spectral clustering achieve strong performance, confirming robustness for classical manipulations.  
- **DALLE2**: A more challenging dataset, where SNMF provides sensible predictions on one-third of cases.  
- **Img2Text2Img**: SNMF achieves **MCC > 0.5**, confirming its ability to detect subtle, deepfake-like transformations.  

<p align="center">
  <img src="images/exampleCat.png" alt="Cat" width="70%">
</p>
<p align="center"><em>Exemple localization results on a DALLE2 forged image.</em></p>

---

## Web Application

We provide a simple **web demo** to generate forged images via text-guided transformations:  

👉 [Web App](https://app-python-521a9d874cee.herokuapp.com) *(currently under maintenance)*  

---

## References & Acknowledgments

This work builds on several datasets and methods. Key references include:  

- **Columbia Dataset** – Hsu & Chang, *ICME*, 2006.  
- **DSO-1 Dataset** – de Carvalho et al., *IEEE TIFS*, 2013.  
- **Forensic Similarity Graphs (FSG)** – Mayer & Stamm, *arXiv:1909.05286*, 2019.  
- **Forensic Similarity for Digital Images** – Mayer & Stamm, *IEEE TIFS*, 2020.  
- **Symmetric Non-Negative Matrix Factorization (SNMF)** – Kuang, Ding & Park, *2012*.  

Please refer to the full paper [here](./paper.pdf) for a complete bibliography.  

---

## 📌 Citation
If you use this work, please cite:  
```bibtex
@article{MAREC2025102411,
  title = {Symmetric non negative matrices factorization applied to the detection of communities in graphs and forensic image analysis},
  journal = {Data & Knowledge Engineering},
  volume = {157},
  pages = {102411},
  year = {2025},
  issn = {0169-023X},
  doi = {https://doi.org/10.1016/j.datak.2025.102411},
  url = {https://www.sciencedirect.com/science/article/pii/S0169023X25000060},
  author = {Gaël Marec and Nédra Mellouli},
  keywords = {Clustering, Data mining, Graphs, Forensic, Similarity},
}
