---
layout: archive
title: "CV"
permalink: /cv-dec/
author_profile: true
---

<!-- # Voon Hueh Goh

gohvh95@gmail.com | +65-8525-3003 | [LinkedIn](https://linkedin.com/in/gohvh95) | [Personal website](https://gohvh.github.io)

--- -->

## Education

**Universiti Teknologi Malaysia** — Master of Philosophy (Biomedical Engineering)
*Oct 2020 – Jan 2023*
- Research Focus: Image/Video Processing, Computer Vision, Deep Learning, Multimodal Learning

**Universiti Teknologi Malaysia** — Bachelor of Engineering (Biomedical) with Honours
*Aug 2014 – Aug 2018*
- GPA: 3.61
- Courses: Computer Programming, Differential Equations, Engineering Mathematics & Statistics, Signal Processing, Image Processing, Artificial Intelligence

---

## Experience

**Research Associate, Clinical Imaging Research Centre (CIRC), National University of Singapore**
*Oct 2025 – Current*
- Design and develop AI/ML methods for medical image analysis across MRI and PET/MR, including deep learning segmentation (nnU-Net, MuscleMap, TotalSegmentator), radiomics and habitat radiomics, and classical ML/deep learning classifiers.
- Build automated end-to-end pipelines that turn raw scans into analysis-ready results, enabling consistent and reproducible processing of large clinical cohorts.
- Conduct neuroimaging analysis for a longitudinal simultaneous PET/MR brain study, covering diffusion imaging and brain volumetry across multiple patient visits.
- Prepare and quality-check multi-centre, multi-phase DCE-MRI liver cohorts, including spatial harmonisation, deformable registration and automated liver/lesion segmentation.
- Work with radiologists, clinicians and researchers to turn clinical questions into analysis plans, and audit data quality (protocol and acquisition errors, missing phases, failed cases).
- Write methods sections, supplementary material, handover manuals and step-by-step guides for reproducibility and knowledge transfer.

**Research Associate / iOS Developer, S-Lab for Advanced Intelligence (NTU)**
*Dec 2023 – July 2025*
- Built and maintained iOS applications using SwiftUI, UIKit, and MVVM, applying concurrency concepts to ensure responsive UI and smooth user interactions. Built features ranging from AI-driven image editing to interactive 3D previews using SceneKit.
- Integrated backend API services to support functionalities such as AI-powered LUT generation, multimodal chatbot communication, and real-time content processing.
- Developed and designed reusable UI components/modules (e.g., XY pad controls, sliders, carousel views) and collaborated with designers to translate Figma prototypes into user-friendly interfaces.
- Integrated MobileCLIP, Vision, and Core Image to enable real-time image analysis, saliency detection, and on-device enhancement features, reducing backend reliance.
- Supported the research team by applying LUT-based colour transformations to COCO dataset images as part of model preprocessing.

**AI Application Engineer, Emage Innovation Sdn Bhd**
*Apr 2023 – Oct 2023*
- Collaborated with teams to improve AI/vision algorithm performance and integrate models into internal platforms.
- Partnered with the AI team to improve PatchCore-based defect detection through model evaluation, threshold tuning, anomaly map visualisation, and dataset refinement.
- Configured GPU environments and implemented algorithms using Python and shell scripting for seamless integration into user applications.

**Quality Assurance Engineer, Dominant Opto Technologies Sdn Bhd**
*Jul 2019 – Sep 2020*
- Worked with QA operation group to ensure smooth running of Quality Assurance activities.
- Handled external customer complaints which requires collaboration with Customer Quality engineer, Failure Analysis engineer and Internal QA engineers on the proper failure analysis procedures. Issued defects detected to respective IQA engineer and followed up the proposed corrective action in production.

**Clinical Design Engineer, Materialise**
*Aug 2018 – Jun 2019*

---

## Projects & Research Work

**Multi-Phase Delta-Radiomics and Deep Learning for HCC VETC Prediction** — *manuscript in preparation*
- VETC classification for hepatocellular carcinoma from Gd-EOB-DTPA five-phase DCE-MRI, combining tumour segmentation, intra- and peritumoral radiomics, delta-radiomics and predictive modelling.
- Benchmarked feature-selection strategies (e.g. Extra Trees, LASSO) and multiple classifiers, reporting AUC, sensitivity and specificity with 95% confidence intervals and checking stability across random seeds.
- Built radiomics (Rad-score) and deep learning (DL-score) signatures and combined them into a nomogram; prepared the manuscript, figures, tables and supplementary material.

**Habitat Radiomics for HCC VETC and MVI Prediction**
- Built a habitat (sub-regional) radiomics pipeline: 3 mm and 5 mm peritumoral rims clipped to the liver, SLIC superpixel partitioning of the lesion and rims on each contrast phase, and PyRadiomics features per sub-region.
- Turned sub-regional features into patient-level intratumoral and peritumoral heterogeneity scores, then compared two feature-selection strategies and a reference method across six classical ML models and a residual MLP.
- Audited the pipeline for data leakage, failed or degenerate habitat maps and statistical-reporting issues, with written exclusion criteria.

**Longitudinal PET/MR Neuroimaging after Out-of-Hospital Cardiac Arrest**
- Brain imaging for a heart–brain study on a simultaneous 3T PET/MR scanner, with multiple visits per patient (DTI, T1/T2 structural, ASL, QSM, FDG PET).
- Diffusion MRI: DWI quality checks, phase-encoding audit of b0 series (found mislabelled reversed-PE scans on baseline visits), topup, GPU eddy, dtifit and TBSS, plus regional FA/MD/AD extraction on FreeSurfer parcellations (aseg, aparc, wmparc).
- Structural MRI: parallel FreeSurfer recon-all (cross-sectional, T2-pial refinement and longitudinal stream) with stats compilation and QC guidance (Freeview, Talairach/eTIV).

**Automated Muscle and Fat Analysis Pipeline**
- End-to-end pipeline for Dixon MRI: DICOM conversion, multi-station stitching, nnU-Net fat-compartment segmentation (SAT, IMAT, IMF), TotalSegmentator vertebrae, and MuscleMap whole-body and region-specific muscle segmentation.
- Bootstrapped fat-compartment training labels through a staged, semi-automated process, deriving masks from fat-fraction maps and muscle masks via thresholding and morphological operations, then progressively replacing manual steps with nnU-Net predictions to train a unified multi-compartment model.
- Region volumes (thigh, leg) clipped to bone-based anatomical windows and averaged across two independent segmentations, with a fallback rule when the models disagree; produces Excel workbooks and per-subject Markdown/PDF reports.
- Applied across cohorts (including DEXA-linked data), with model-version comparisons and thigh vs thigh+leg correlation analyses; resumable per-subject runs.

**Aerial Segmentation Using ResNet34-UNet**
- [github.com/GohVh/resnet34-unet](https://github.com/GohVh/resnet34-unet)
- Designed and trained a U-Net architecture with a ResNet34 encoder backbone for semantic segmentation of aerial drone imagery.
- Released as an open-source repository *(21 stars, 4 forks)*.

**Multimodal CNN for Sperm Motility and Concentration Prediction**
V. H. Goh, M. A. Mansor, M. A. As'ari, L. H. Ismail. *Malaysian Journal of Fundamental and Applied Sciences.* DOI: [10.11113/mjfas.v20n2.3263](https://doi.org/10.11113/mjfas.v20n2.3263)

- Formulated a multimodal deep learning method for semen-parameter prediction, combining 3DCNN and 2DCNN architectures across complementary input modalities.
- Engineered motion-based modalities using the Gunnar Farnebäck optical-flow method and computer vision preprocessing, implemented in Python with PyTorch, TensorFlow, OpenCV, Pandas, and NumPy.

**CutCha Photo** — image editing super-app
- Led UI/UX design and built reusable components; built the text editor, cropper, and collage module with auto-framing, custom layouts, and project saving.

**LumixLUT** — POC project
- Designed a LUT generation app interfacing with backend AI via APIs, processing image and text inputs and applying server-generated LUTs for local image transformation.

**MobileCLIP** — POC project
- Extended LumixLUT by integrating a lightweight MobileCLIP model for fully on-device LUT generation.

**Synvolution** — POC project
- Developed frontend features enabling multimedia interactions, structured content/history retrieval, and enhanced user interaction with an LLM backend.

**GLBViewer** — POC project
- Contributed to a 3D visualisation app displaying digital models with real-time rendering, with customizable lighting, background environments, and camera controls.

---

## Skills

**Languages:** Python, Swift, Objective-C, Shell/Bash

**Medical Imaging & AI:** PyTorch, PyTorch Lightning, nnU-Net, MuscleMap, TotalSegmentator, PyRadiomics, scikit-learn, lifelines, TensorFlow, Torchvision, OpenCV, NumPy, Pandas, Plotly, Seaborn, Jupyter

**Neuroimaging & Image Processing:** FSL (topup, eddy, dtifit, TBSS), FreeSurfer (recon-all, longitudinal stream), ANTsPy, SimpleITK, nibabel, pydicom, dcm2niix, BIDS, Freeview

**App Development:** iOS SDK, SwiftUI, UIKit, MVVM, SceneKit, Vision Framework, Core Image, CoreML, Xcode

**APIs & Tools:** Docker, Singularity/Neurodesk containers, HuggingFace, RESTful APIs, Postman, Git, Swift Package Manager

**Databases:** SQLite, MySQL

**Infrastructure:** Linux, Conda environments, GPU computing, tmux, GNU Parallel
