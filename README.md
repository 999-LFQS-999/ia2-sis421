<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:9333EA,100:EC4899&height=200&section=header&text=Inteligencia%20Artificial%20II%20SIS-421&fontSize=38&fontColor=F8FAFC&desc=PyTorch%20Deep%20Learning%3A%20MLP%2C%20Inception-v3%2C%20Multi-Head%20Attention%2C%20LSTM%2FGRU%20%2B%20cGANs&descSize=16&descColor=FCE7F3" width="100%" />

# 🤖 Inteligencia Artificial II (SIS-421) — Laboratorios, Tareas y Exámenes

[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=for-the-badge)](https://pytorch.org/) [![CNN](https://img.shields.io/badge/Visi%C3%B3n-CNN%20%2B%20Inception--v3%20%2B%20MHA-3B82F6?style=for-the-badge)](#contenido-del-repositorio) [![Sequences](https://img.shields.io/badge/Secuencias-RNN%20%7C%20LSTM%20%7C%20GRU%20%28SWaT%29-10B981?style=for-the-badge)](#contenido-del-repositorio) [![Generative](https://img.shields.io/badge/Generativo-Conditional%20GAN-8B5CF6?style=for-the-badge)](#contenido-del-repositorio)

</div>

---

### 🌟 Resumen Ejecutivo & Proyectos Independientes del Curso

Monorepo limpio con los cuadernillos reproducibles de **Deep Learning (PyTorch)** de **IA II (SIS-421 · USFX)**.

#### Proyectos Mayores Separados en Repositorios Propios
1. 🎙️ **[`auditorio-forensic-ai`](../auditorio-forensic-ai)** — Diarización acústica forense (`DSP`, `GCC-PHAT`, `PyAnnote`, `Faster-Whisper`, `Ollama RAG`).
2. 🌿 **[`quirpinchaca-solar-waste-segmentation`](../quirpinchaca-solar-waste-segmentation)** — Segmentación solar y cascada de residuos fluviales (`YOLO11s-P2` + `ResiduoNet CBAM` + `SAM+CLIP`).
3. ⚡ **[`bitnet-b158-pytorch-from-scratch`](../bitnet-b158-pytorch-from-scratch)** — `BitNet b1.58` (`W1.58A8` + `STE` + empaquetado binario 2-bit).
4. 🖐️ **[`kinexus-gesture-collector`](../kinexus-gesture-collector)** — Recolector guiado de gestos con `MediaPipe Hands`.

---

## 🏛️ Mapa de Arquitecturas Deep Learning Cubiertas

```mermaid
flowchart TD
    DL["Deep Learning PyTorch (SIS-421)"]

    subgraph Vision["VISIÓN POR COMPUTADORA"]
        V1["Lab 01: MLP Puro (Caltech-101, 101 Clases)"]
        V2["Lab 02: CNN Propia vs Inception-v3 (30k Imgs)"]
        V3["Lab 05: Conv + Multi-Head Attention (30k Imgs)"]
    end

    subgraph Temporal["SERIES TEMPORALES Y CIBERSEGURIDAD"]
        T1["Examen 3: Fundamentos RNN"]
        T2["Lab 03: RNN / LSTM / GRU en Ataques SWaT"]
    end

    subgraph Gen["MODELOS GENERATIVOS ADVERSARIALES"]
        G1["Lab 04: cGAN Condicional (37 Clases Insectos)"]
        G2["Tarea 1 v4: cGAN Optimizada + Backbone Preentrenado"]
    end

    DL --> Vision
    DL --> Temporal
    DL --> Gen

    classDef root fill:#311042,stroke:#EC4899,stroke-width:2px,color:#F1F5F9;
    classDef blk fill:#1E293B,stroke:#38BDF8,stroke-width:2px,color:#F1F5F9;

    class DL root;
    class V1,V2,V3,T1,T2,G1,G2 blk;
```

---

## 📂 Contenido del Repositorio (`ia2-sis421`)

| Tipo | Módulo / Archivo | Arquitectura y Dataset |
| :--- | :--- | :--- |
| **Lab 01** | [`laboratorios/lab_01_mlp_caltech101/Lab_1_IA2.ipynb`](laboratorios/lab_01_mlp_caltech101/Lab_1_IA2.ipynb) | **MLP puro** (`Linear -> BatchNorm1d -> ReLU -> Dropout`) en **Caltech-101** (`11,036` imgs, `101` clases, `WeightedRandomSampler`) · [Notas](laboratorios/lab_01_mlp_caltech101/README.md) |
| **Lab 02** | [`laboratorios/lab_02_cnn_vs_inception_v3/11_lab_animales_cnn_inception.ipynb`](laboratorios/lab_02_cnn_vs_inception_v3/11_lab_animales_cnn_inception.ipynb) | **CNN propia vs Inception-v3 (Transfer Learning / Fine-Tuning)** en `30,000` imágenes (`10` clases) |
| **Lab 03** | [`laboratorios/lab_03_rnn_lstm_gru_swat/rnn_lstm_gru_swat_v3.ipynb`](laboratorios/lab_03_rnn_lstm_gru_swat/rnn_lstm_gru_swat_v3.ipynb) | **RNN / LSTM / GRU** para detección de ciberataques en **SWaT** (*Secure Water Treatment*) |
| **Lab 04** | [`laboratorios/lab_04_cgan_insectos/gan_condicional_insectos.ipynb`](laboratorios/lab_04_cgan_insectos/gan_condicional_insectos.ipynb) | **Conditional GAN (`cGAN`)** sobre `37` clases de insectos (`classes.json` incluido) |
| **Lab 05** | [`laboratorios/lab_05_cnn_multihead_attention/12_lab_animales_cnn_attention.ipynb`](laboratorios/lab_05_cnn_multihead_attention/12_lab_animales_cnn_attention.ipynb) | **CNN propia vs Arquitectura híbrida Conv + Multi-Head Attention** sobre `30,000` imágenes |
| **Tarea 1** | [`tareas/tarea_01_cgan_insectos_v4/gans_insectos_mejorado_v4.ipynb`](tareas/tarea_01_cgan_insectos_v4/gans_insectos_mejorado_v4.ipynb) | `cGAN v4` con backbone preentrenado en discriminador, monitoreo en vivo y *early stopping* |
| **3.º Examen** | [`examenes/examen_03_rnn_intro/01_rnn_intro.ipynb`](examenes/examen_03_rnn_intro/01_rnn_intro.ipynb) | Fundamentos de Redes Neuronales Recurrentes |
