# Inteligencia Artificial II (SIS-421) — Laboratorios, Tareas y Exámenes

**Autor:** Luis Fernando Quispe Sullca  
**Universidad:** Universidad Mayor, Real y Pontificia de San Francisco Xavier de Chuquisaca (USFX)  
**Semestre:** 02/2026

Repositorio académico limpio con los cuadernillos reproducibles de Deep Learning (PyTorch) de la asignatura **IA II**. Para evitar duplicados y peso innecesario en Git, se excluyeron pesos preentrenados `.pth`/`.pt` y material bibliográfico externo, manteniendo los cuadernillos verificados y enlaces a los proyectos principales separados en repositorios propios.

---

## Proyectos Independientes Relacionados (Mismo Semestre)

Los proyectos completos de ingeniería de IA2 viven en sus propios repositorios especializados:
1. **`auditorio-forensic-ai`** — Plataforma forense de diarización acústica (`DSP`, `GCC-PHAT`, `PyAnnote`, `Faster-Whisper`, `Ollama RAG`).
2. **`quirpinchaca-solar-waste-segmentation`** — Segmentación por iluminación solar (`luz/borde/sombra`) y cascada de residuos con `YOLO11s-P2` + `ResiduoNet CBAM` + `SAM+CLIP`.
3. **`bitnet-b158-pytorch-from-scratch`** — Implementación PyTorch de `BitNet b1.58` (`W1.58A8` con `STE` y empaquetado binario a 2 bits/peso).
4. **`kinexus-gesture-collector`** — Recolector guiado de gestos con `MediaPipe Hands` y `OpenCV`.

---

## Contenido del Repositorio (`ia2-sis421`)

### Laboratorios
| Módulo | Archivo | Arquitectura y Dataset |
| :--- | :--- | :--- |
| **Lab 01** | [`laboratorios/lab_01_mlp_caltech101/Lab_1_IA2.ipynb`](laboratorios/lab_01_mlp_caltech101/Lab_1_IA2.ipynb) | **MLP puro** (`Linear -> BatchNorm1d -> ReLU -> Dropout`) sobre **Caltech-101** (`11,036` imgs, `101` clases, `WeightedRandomSampler`) · [Notas](laboratorios/lab_01_mlp_caltech101/README.md) |
| **Lab 02** | [`laboratorios/lab_02_cnn_vs_inception_v3/11_lab_animales_cnn_inception.ipynb`](laboratorios/lab_02_cnn_vs_inception_v3/11_lab_animales_cnn_inception.ipynb) | **CNN desde cero vs Inception-v3 (Transfer Learning / Fine-Tuning)** en dataset propio de animales/insectos (`10` clases, `30,000` imágenes) |
| **Lab 03** | [`laboratorios/lab_03_rnn_lstm_gru_swat/rnn_lstm_gru_swat_v3.ipynb`](laboratorios/lab_03_rnn_lstm_gru_swat/rnn_lstm_gru_swat_v3.ipynb) | **RNN / LSTM / GRU** para detección de ciberataques en series temporales **SWaT** (*Secure Water Treatment*) |
| **Lab 04** | [`laboratorios/lab_04_cgan_insectos/gan_condicional_insectos.ipynb`](laboratorios/lab_04_cgan_insectos/gan_condicional_insectos.ipynb) | **Conditional GAN (`cGAN`)** sobre dataset propio de `37` clases de insectos (`classes.json` incluido) |
| **Lab 05** | [`laboratorios/lab_05_cnn_multihead_attention/12_lab_animales_cnn_attention.ipynb`](laboratorios/lab_05_cnn_multihead_attention/12_lab_animales_cnn_attention.ipynb) | **CNN propia vs Arquitectura híbrida Conv + Multi-Head Attention** sobre `30,000` imágenes |

### Tareas y Exámenes
| Tipo | Archivo | Descripción |
| :--- | :--- | :--- |
| **Tarea 1** | [`tareas/tarea_01_cgan_insectos_v4/gans_insectos_mejorado_v4.ipynb`](tareas/tarea_01_cgan_insectos_v4/gans_insectos_mejorado_v4.ipynb) | cGAN optimizada v4 con backbone preentrenado en discriminador, monitoreo en vivo y *early stopping* |
| **3.º Examen** | [`examenes/examen_03_rnn_intro/01_rnn_intro.ipynb`](examenes/examen_03_rnn_intro/01_rnn_intro.ipynb) | Fundamentos y evaluación de Redes Neuronales Recurrentes (RNN) |
