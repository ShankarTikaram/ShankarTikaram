<div align="center">
  <img src="./assets/neural-banner.svg" width="100%" alt="Dark navy neural-network banner" />
  <h1>Shankar Tikaram</h1>
  <p><strong>Aspiring Junior AI/ML Engineer · Computer Vision · Applied Machine Learning</strong></p>
  <a href="https://github.com/ShankarTikaram">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=22&amp;duration=3000&amp;pause=1000&amp;color=FFCC00&amp;center=true&amp;vCenter=true&amp;width=610&amp;lines=Computer+Vision+%7C+Deep+Learning;Explainable+AI+%7C+Neural+Rendering;Edge+AI+%7C+Geospatial+AI" width="610" alt="Computer vision, deep learning, explainable AI, neural rendering, Edge AI and geospatial AI" />
  </a>
  <p>
    <img src="https://img.shields.io/badge/AVAILABLE-FEBRUARY_2027-006A44?style=for-the-badge&amp;labelColor=161B22" alt="Available February 2027" />
  </p>
  <p>
    <img src="./assets/gold-artificial-intelligence.svg" alt="MSc Artificial Intelligence" />
    <img src="https://img.shields.io/badge/KTU-LITHUANIA-006A44?style=for-the-badge&amp;labelColor=161B22" alt="Kaunas University of Technology, Lithuania" />
    <img src="https://img.shields.io/badge/ERASMUS%2B-INSA_TOULOUSE-C1272D?style=for-the-badge&amp;labelColor=161B22" alt="Erasmus+ at INSA Toulouse" />
  </p>
  <p><a href="#featured-projects">Featured projects</a> · <a href="https://github.com/ShankarTikaram?tab=repositories">All repositories</a></p>
</div>

I’m pursuing an MSc in Artificial Intelligence at Kaunas University of Technology and spending an Erasmus+ semester at INSA Toulouse. My project work covers model development and evaluation in Python, with a focus on computer vision, explainable AI and reproducibility. I also work on containerized microservices and have contributed to a team experiment on LLM code generation.

I’m based in Toulouse, France during my exchange and available from **February 2027** for Junior AI/ML Engineer, Computer Vision Engineer and Graduate Trainee roles.

## Featured Projects

### Thermal Infrared Object Detection with YOLOv8s

**Computer Vision · Object Detection**

![Python](https://img.shields.io/badge/Python-003399?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-C1272D?style=flat-square) ![Ultralytics YOLOv8s](https://img.shields.io/badge/Ultralytics_YOLOv8s-006A44?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-003399?style=flat-square)

Fine-tuned YOLOv8s to detect people and dogs in thermal infrared images. The original 20-image test set yielded **86.87% mAP50**, **70.23% mAP50–95**, **87.70% precision** and **83.13% recall**. These historical scores await independent reproduction, and the original checkpoint is unavailable.

<img src="https://raw.githubusercontent.com/ShankarTikaram/thermal-object-detection-yolov8/main/assets/test-predictions.png" width="640" alt="Original thermal test predictions with person and dog bounding boxes" />

[View the thermal detection repository](https://github.com/ShankarTikaram/thermal-object-detection-yolov8)

### SOLO12 Quadruped Robotics — AI-Driven Neuromorphic Locomotion

**Robotics · Neuromorphic Computing**

**Collaborative project · Private repository**

![PyBullet](https://img.shields.io/badge/PyBullet-003399?style=flat-square) ![PCA](https://img.shields.io/badge/PCA-006A44?style=flat-square) ![MLP encoders](https://img.shields.io/badge/MLP_encoders-C1272D?style=flat-square)

I contributed to principal component analysis (PCA) for dimensionality reduction, multilayer perceptron (MLP) encoders and knowledge distillation. The team reduced the artificial neural network (ANN) from **132 inputs to 16 (an 87.9% reduction)** and achieved comparable locomotion in PyBullet simulation.

Deployment of a spiking neural network (SNN) on the SynSense Xylo IMU is ongoing research at INSA Toulouse.

### Explainable AI for Network Intrusion Detection

**Machine Learning · Cybersecurity · Explainable AI**

![scikit-learn](https://img.shields.io/badge/scikit--learn-003399?style=flat-square) ![LightGBM](https://img.shields.io/badge/LightGBM-006A44?style=flat-square) ![LIME](https://img.shields.io/badge/LIME-003399?style=flat-square) ![TreeSHAP](https://img.shields.io/badge/TreeSHAP-C1272D?style=flat-square)

Developed Python experiments with Decision Tree and LightGBM for multiclass network-flow classification, comparing explanation stability and local surrogate fidelity. Both classifiers reached a historical **macro F1 of about 0.987** on 236,079 held-out flows from the final five-class CIC subset. Pre-split imputation and possible session overlap introduce leakage risks and limit what the score says about new traffic.

<img src="https://raw.githubusercontent.com/ShankarTikaram/Explainable-ai-intrusion-detection/main/assets/stability_by_dataset_model_method.png" width="640" alt="Original comparison of top-feature stability across datasets, classifiers and explanation methods" />

[View the intrusion detection repository](https://github.com/ShankarTikaram/Explainable-ai-intrusion-detection)

### Neural Radiance Fields for Novel View Synthesis and 3D Mesh Extraction

**3D Computer Vision · Neural Rendering**

![PyTorch](https://img.shields.io/badge/PyTorch-C1272D?style=flat-square) ![NeRF](https://img.shields.io/badge/NeRF-003399?style=flat-square) ![Marching cubes](https://img.shields.io/badge/Marching_cubes-006A44?style=flat-square)

Implemented NeRF volume rendering in Python for novel-view synthesis and used marching cubes to extract a mesh from the learned density field. On 10 held-out views, the historical PSNR was **24.77 dB** with 100 training views, **23.68 dB** with 50 and **22.78 dB** with 20.

<img src="https://raw.githubusercontent.com/ShankarTikaram/NeRF-Novel-View-Synthesis-and-Mesh-Extraction/main/results/loss_curves.png" width="640" alt="Original NeRF training-loss curves for the 100-, 50- and 20-view runs" />

[View the neural rendering repository](https://github.com/ShankarTikaram/NeRF-Novel-View-Synthesis-and-Mesh-Extraction)

### Edge AI for Fall-Related Posture Detection Using INT8 Autoencoders

**Embedded AI · Anomaly Detection · Model Optimization**

![TensorFlow](https://img.shields.io/badge/TensorFlow-C1272D?style=flat-square) ![TensorFlow Lite](https://img.shields.io/badge/TensorFlow_Lite-003399?style=flat-square) ![INT8 quantization](https://img.shields.io/badge/INT8_quantization-006A44?style=flat-square)

Used Python to evaluate autoencoder reconstruction error for scoring fall-related posture in individual person crops. The selected INT8 model was **about 105 kB** and achieved a historical offline **AUROC of 0.823**. The Edge TPU compiler mapped **7 of 15 operations**. The study covers offline, single-frame posture scoring and compiler analysis. Hardware execution and real-time performance remain unverified.

<img src="https://raw.githubusercontent.com/ShankarTikaram/Edge-AI-Fall-Posture-Detection/main/assets/posture-pipeline.png" width="640" alt="Public diagram of the offline TensorFlow Lite posture scoring workflow and Edge TPU compiler analysis" />

[View the Edge AI repository](https://github.com/ShankarTikaram/Edge-AI-Fall-Posture-Detection)

### Geospatial AI for Road Network Extraction, Graph Refinement and Map Matching

**Geospatial AI · Master’s Thesis Research**

**Ongoing research · Private repository**

![PyTorch](https://img.shields.io/badge/PyTorch-C1272D?style=flat-square) ![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-006A44?style=flat-square) ![Graph neural networks](https://img.shields.io/badge/Graph_neural_networks-003399?style=flat-square)

Investigating AI-driven road network extraction from aerial imagery and OpenStreetMap to support emergency routing applications. The Python and PyTorch workflow combines geospatial processing, semantic segmentation, road graph extraction, graph neural networks for refinement and HMM-based map matching, with an emphasis on reproducibility and failure-mode analysis.

### LLM Code Generation and Evaluation — Team Horizon

**Generative AI · Collaborative Research**

![Python](https://img.shields.io/badge/Python-003399?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-C1272D?style=flat-square)

Team Horizon is a collaborative AI research project that investigates how different large language model (LLM) architectures handle identical programming tasks from the Mostly Basic Python Problems (MBPP) dataset.

**Individual contributions**

- Prepared, structured and documented the MBPP dataset for standardized evaluation.
- Implemented **System B — Compiler-Feedback LLM** to refine generated code iteratively using compiler feedback.
- Designed and implemented **System C — Agentic LLM** to explore agentic workflows for code generation, refinement and evaluation.
- Ran comparative experiments across three architectures.
  - **System A** used one-shot LLM code generation.
  - **System B** used compiler feedback to refine generated code.
  - **System C** used an agentic workflow for code generation.
- Evaluated all three approaches on identical MBPP tasks using code correctness, execution time and token usage.
- Investigated architectural limitations and trade-offs across the three approaches.
- Contributed the MBPP dataset preparation through a merged GitHub pull request.

**Technologies**

Python, large language models (LLMs), agentic AI, compiler feedback, MBPP, LLM evaluation, Git and GitHub.

**Engineering workflow**

Dataset preparation → System B implementation → System C design and implementation → Comparative experimentation → Performance evaluation → Limitations analysis → GitHub contribution.

[View the original Team Horizon repository](https://github.com/Yogadarsa/Team-Horizon) · [View my dataset preparation pull request](https://github.com/Yogadarsa/Team-Horizon/pull/1)

### Kubernetes-Based E-Commerce Microservices Architecture

**Cloud Infrastructure · Distributed Software Engineering**

![C#](https://img.shields.io/badge/C%23-003399?style=flat-square) ![.NET 9](https://img.shields.io/badge/.NET_9-C1272D?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-003399?style=flat-square) ![Kubernetes](https://img.shields.io/badge/Kubernetes-003399?style=flat-square) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-006A44?style=flat-square)

Designed a containerized MVC storefront, Catalog API, Inventory API, Orders API and notification worker with ASP.NET Core. The design combines REST communication, Kubernetes services and NGINX Ingress with an event-driven checkout using RabbitMQ and MassTransit. The repository passed offline source and configuration checks. Builds, cluster rollout and broker delivery remain unverified. This project complements my AI/ML work with experience in distributed service design.

<img src="https://raw.githubusercontent.com/ShankarTikaram/Kubernetes-Ecommerce-Microservices/main/assets/architecture.svg" width="640" alt="Public e-commerce architecture diagram showing the storefront, APIs, NGINX Ingress, message broker and notification worker" />

[View the microservices repository](https://github.com/ShankarTikaram/Kubernetes-Ecommerce-Microservices)

## Technical Skills

- **Programming and data** — Python, SQL, C#
- **AI and machine learning** — scikit-learn, PyTorch, TensorFlow, LightGBM
- **Computer vision and neural rendering** — YOLOv8, OpenCV, NeRF
- **Explainable AI** — LIME, SHAP
- **Edge AI** — TensorFlow Lite, INT8 quantization
- **Geospatial AI** — OpenStreetMap, semantic segmentation, graph neural networks
- **Software infrastructure** — ASP.NET Core, Docker, Kubernetes, RabbitMQ
- **Development tools** — VS Code, Git, GitHub, Jupyter, Kaggle

I’m continuing to develop my skills in LLM experimentation, Docker and Git/GitHub through project work.

## Academic Journey

- <img src="https://flagcdn.com/w160/in.png" width="24" alt="" /> **India** — Bachelor of Engineering in Information Science and Engineering, MVJ College of Engineering (2020–2024)
- <img src="https://flagcdn.com/w160/lt.png" width="24" alt="" /> **Lithuania** — MSc Artificial Intelligence in Computer Science, Kaunas University of Technology (2025–Present)
- <img src="https://flagcdn.com/w160/fr.png" width="24" alt="" /> **France** — Erasmus+ exchange, Génie Électrique et Informatique, INSA Toulouse (September 2026–January 2027)

<p><img src="https://flagcdn.com/w160/eu.png" width="24" alt="" /> Open to early-career opportunities in Europe from February 2027.</p>

## GitHub Activity

[View contribution activity on GitHub](https://github.com/ShankarTikaram?tab=overview)

## Contact

Available from **February 2027** for Junior AI/ML Engineer, Computer Vision Engineer and Graduate Trainee opportunities.

[GitHub profile](https://github.com/ShankarTikaram) · [LinkedIn profile](https://www.linkedin.com/in/shankar-t-46bab8277/)
