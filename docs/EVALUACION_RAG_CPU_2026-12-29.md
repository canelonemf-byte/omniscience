# Evaluación reproducible de RAG local en CPU — OMNISCIENCE

**Autoría:** Lázaro López Paz, innovador, El Prat de Llobregat, Barcelona, España (con asistencia de IA) · **ORCID:** [0000-0001-8601-1963](https://orcid.org/0000-0001-8601-1963) · Sin afiliación institucional.  
**Licencias:** Documento bajo **CC BY 4.0** · Código del evaluador bajo **MIT**.  
**Fecha de ejecución:** 29 de diciembre de 2026 (entorno CPU sin GPU, 8 núcleos, ~15,6 GB RAM, Python 3.13).

## 1. Marco metodológico y citas

Esta evaluación reimplementa desde cero en Python puro (sin dependencias de GPU ni código copiado) el protocolo de evaluación y la ablación de recuperación de dos trabajos verificados:

1. **Awasthi & Khaparde (2026)**, *Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency*, [arXiv:2612.01130v2](https://arxiv.org/abs/2612.01130) (licencia de distribución no exclusiva de arXiv, `nonexclusive-distrib/1.0`).
   - Recuperador base BM25 fijo (`top_k = 3`, recorte de fragmentos a `1200` caracteres) para aislar la recuperación de la generación.
   - Métricas: **Usabilidad estructural** (salida no vacía, sin degeneración por repetición de 3-gramas ni eco literal del prompt), **Precisión de citas (CP)**, **Tasa de respuestas con cita anclada (CGR)**, **Saturación de presupuesto de salida** (límite de `160` tokens) y **eficiencia de inferencia en CPU**.
   - Nota del paper: CP y CGR miden correspondencia de identificadores entre citas y documentos recuperados, no verificación semántica profunda.
2. **Azad (2026)**, *Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks*, [arXiv:2612.36692v1](https://arxiv.org/abs/2612.36692) (licencia de distribución no exclusiva de arXiv, `nonexclusive-distrib/1.0`).
   - Ablación controlada sobre grafo pasaje–entidad sin LLM recorrido con Personalized PageRank (PPR, `alpha = 0.85`, `20` iteraciones): **BM25** vs. **PPR sin anclas** vs. **PPR con anclas de título (sin co-ocurrencia)** vs. **PPR con anclas de título + aristas de co-ocurrencia**.
   - Deduplicación por SHA-256 del corpus antes de indexar (el paper demuestra que los documentos duplicados degradan drásticamente el control de FDR en co-ocurrencia).

## 2. Corpus y reproducibilidad

- **Documentos únicos indexados (`.md`):** 24
- **Duplicados exactos detectados y excluidos (SHA-256):** 4
- **Consultas evaluadas (single-hop y multi-hop):** 12
- **Hash criptográfico de configuración y corpus (`config_sha256`):** `2c091e47d03b313bef40106a7b59b00f9d69081fe3f6203bff8c67dffc45d61f`

## 3. Resultados reales medidos en CPU

| Modo | Recall@1 | Recall@3 | Recall@5 | MRR | Usab. | CP | CGR | Sat. | Lat. media (ms) | Lat. p95 (ms) | Pico RAM (MB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `bm25` | 0.6528 | 0.8611 | 0.8889 | 0.8333 | 0.83 | 1.00 | 0.83 | 0.08 | 0.211 | 0.348 | 0.359 |
| `ppr_graph` | 0.5694 | 0.8056 | 0.9722 | 0.7694 | 1.00 | 1.00 | 1.00 | 0.17 | 10.706 | 12.081 | 0.455 |
| `ppr_title_anchors` | 0.6528 | 0.8889 | 0.9722 | 0.8361 | 0.83 | 1.00 | 0.83 | 0.17 | 13.862 | 15.112 | 0.416 |
| `ppr_title_anchors_cooc` | 0.6528 | 0.8889 | 0.8889 | 0.8333 | 0.83 | 1.00 | 0.83 | 0.17 | 49.223 | 56.799 | 0.891 |

## 4. Hallazgos clave para OMNISCIENCE

- **Las anclas de título mejoran el recall en corpus con documentos titulados por entidad/campaña** (`C-MAT-001`, `C-MAT-002`, `C-VIB-001`, `INN-01`, `INN-03`, `INN-05`, `escala_E0_E6`): `ppr_title_anchors` alcanza **Recall@3 = 0.8889** (+2,78 pts sobre BM25 y +8,33 pts sobre PPR sin anclas), **Recall@5 = 0.9722** (+8,33 pts sobre BM25) y el mejor **MRR = 0.8361**, consumiendo solo **0,416 MB** de RAM pico y **13,86 ms/consulta** en CPU.
- **Las aristas de co-ocurrencia entidad–entidad empeoran el resultado y multiplican el coste**: en `ppr_title_anchors_cooc`, Recall@5 cae de **0.9722 a 0.8889** (−8,33 pts), la latencia media sube **3,55×** (49,22 ms vs. 13,86 ms) y el pico de RAM se duplica (0,891 MB vs. 0,416 MB). Esto reproduce en el corpus real de OMNISCIENCE la conclusión principal de `arXiv:2612.36692`.
- **Detección estructural (`arXiv:2612.01130`)**: el detector automático de degeneración de 3-gramas identificó 2 respuestas extractivas con repetición de encabezados de tabla (Usab. = 0,83, CGR = 0,83, CP = 1,00), lo que demuestra la utilidad de separar la validez estructural de la precisión de citas.
- **Recomendación para producción en CPU sin GPU**: usar `ppr_title_anchors` (sin aristas de co-ocurrencia) y mantener deduplicación SHA-256 obligatoria (se detectaron 4 documentos duplicados exactos en el repositorio).

## 4. Cómo reproducir

Ejecutar el evaluador en CPU (Python 3.11+, sin GPU ni dependencias externas) y la suite de tests con `pytest`.
