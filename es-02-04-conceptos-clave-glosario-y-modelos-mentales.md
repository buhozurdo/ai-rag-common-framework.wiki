# Conceptos Clave, Glosario y Modelos Mentales

Para dominar el desarrollo de sistemas con Inteligencia Artificial, es indispensable poseer **modelos mentales precisos** de los fenómenos matemáticos y arquitectónicos subyacentes.

Este glosario técnico formaliza los conceptos esenciales implementados en **AI RAG Common Framework**.



## 1. Tokens y Ventana de Contexto (Context Window)

### ¿Qué es un Token?
Los LLMs no procesan texto como secuencias de letras o palabras, sino como identificadores numéricos de fragmentos estadísticos llamados **tokens** (mediante algoritmos como Byte-Pair Encoding o BPE).
- En español e inglés, 1 token equivale aproximadamente a 4 caracteres o 0.75 palabras.
- 1,000 palabras $\approx$ 1,330 tokens.

```
Texto: "Arquitectura de software"
Tokens: ["Arqui", "tectura", " de", " software"]
```

### La Ventana de Contexto
Es la cantidad máxima de tokens que el modelo puede mantener en su memoria de atención durante una única llamada (ej. 128,000 tokens en GPT-4o, 1,000,000 en Gemini 2.5 Flash).
> [!WARNING]
> Aunque los modelos modernos soportan millones de tokens, saturar la ventana provoca el problema de **"Lost in the Middle"** (el modelo ignora detalles ubicados en el centro del texto) y dispara exponencialmente el costo y la latencia. Por ello, **RAG sigue siendo la solución arquitectónica superior**.



## 2. Embeddings y Espacios Métricos

Un **Embedding** es una proyección de un texto hacia un espacio vectorial continuo multidimensional $\mathbb{R}^d$ (donde $d \in \{768, 1536, 3072\}$):

$$\vec{v} = \text{Embedder}(\text{texto})$$

En este espacio, la distancia geométrica entre dos vectores refleja su similitud de significado semántico.

```mermaid
flowchart LR
    subgraph Space ["Espacio Vectorial Semántico Multidimensional"]
        subgraph ClusterTech ["Cluster Tecnológico (Alta afinidad mutua)"]
            V1["Vector('PostgreSQL')"]
            V2["Vector('SQLite')"]
            V3["Vector('Redis')"]
            V1 <-->|Distancia Coseno Mínima| V2
            V2 <-->|Distancia Coseno Mínima| V3
        end

        subgraph ClusterBio ["Cluster Biológico (Alta afinidad mutua)"]
            V4["Vector('Gato')"]
            V5["Vector('Perro')"]
            V4 <-->|Distancia Coseno Mínima| V5
        end

        ClusterTech <-.->|Gran Distancia Angular / Ortogonales| ClusterBio
    end
```

### Medidas de Proximidad Vectorial:

| Métrica | Fórmula Matemática | Propiedades en el Framework |
| : | :: | : |
| **Similitud Coseno** | $\cos(\theta) = \frac{\vec{u} \cdot \vec{v}}{\|\vec{u}\| \|\vec{v}\|}$ | Mide el ángulo entre vectores, ignorando la longitud del texto. Rango: $[-1, 1]$. Es el estándar en `SQLiteVectorStore`. |
| **Producto Escalar (Dot Product)** | $\vec{u} \cdot \vec{v} = \sum_{i=1}^d u_i v_i$ | Idéntico a similitud coseno si los vectores están previamente normalizados ($\|\vec{v}\| = 1$). Es la operación más veloz en CPU vía BLAS GEMV. |



## 3. Recuperación Dispersa (Sparse) vs Recuperación Densa (Dense)

```mermaid
flowchart TD
    subgraph Sparse ["Recuperación Dispersa (Léxica - BM25)"]
        BM25Desc["Busca coincidencia exacta de términos y frecuencia inversa. Excelente para: SKUs, IDs, nombres propios, códigos de error."]
    end

    subgraph Dense ["Recuperación Densa (Semántica - Embeddings)"]
        DenseDesc["Busca afinidad de significado conceptual. Excelente para: sinónimos, paráfrasis, preguntas conceptuales abstractas."]
    end

    subgraph Hybrid ["Búsqueda Híbrida del Framework"]
        RRF["Fusión Recíproca de Rangos (RRF): Combina lo mejor de ambos mundos."]
    end

    Sparse --> Hybrid
    Dense --> Hybrid
```

### ¿Por qué no normalizar con sumas ponderadas?
Sumar puntajes de BM25 y similitud vectorial directamente es problemático: BM25 genera valores arbitrarios sin cota superior ($[0, \infty)$) mientras que el coseno varía entre $[-1, 1]$.
Por ello, el framework usa **Reciprocal Rank Fusion (RRF)**, que prescinde de los puntajes brutos y fusiona únicamente las **posiciones relativas** de los documentos en cada lista ordenada.



## 4. Chunking (División Textual)

El proceso de fragmentar documentos extensos en bloques manejables:
- **Chunk Size:** Longitud máxima del fragmento en caracteres o tokens (recomendado: 400 a 800 caracteres para RAG fino).
- **Chunk Overlap:** Cantidad de caracteres compartidos entre bloques adyacentes (recomendado: 10% a 20%). Previene que una oración se corte por la mitad y pierda su contexto semántico.



## 5. Recuperación Bi-Etapa: Bi-Encoder vs Cross-Encoder

Para lograr el equilibrio óptimo entre velocidad y precisión:

```mermaid
flowchart LR
    Docs["100,000 Chunks en DB"] --> Stage1["Stage 1: Bi-Encoder (Vectores independientes)"]
    Stage1 -- "Filtrado Rápido (15ms)" --> Top20["Top 20 Candidatos"]
    Top20 --> Stage2["Stage 2: Cross-Encoder (Atención profunda Query + Doc)"]
    Stage2 -- "Re-clasificación Precisa (60ms)" --> Top3["Top 3 Chunks de Máxima Calidad"]
    Top3 --> LLM["LLM Generativo"]
```

1. **Bi-Encoder:** Calcula el vector del documento y de la pregunta por separado. Permite precomputar millones de vectores en la base de datos y hacer comparaciones ultra-rápidas.
2. **Cross-Encoder (Reranker):** Recibe la consulta y el documento juntos en una sola red neuronal, permitiendo que cada palabra de la consulta preste atención cruzada a cada palabra del documento. Es mucho más preciso, pero computacionalmente más costoso (por eso solo se aplica sobre los mejores 15 a 30 candidatos).



## 6. La Tríada RAG (The RAG Triad)

Modelo mental para evaluar objetivamente la calidad de un sistema RAG sin suposiciones subjetivas:

```mermaid
flowchart TD
    Pregunta["Pregunta del Usuario"]
    Contexto["Contexto Recuperado"]
    Respuesta["Respuesta Generada"]

    Pregunta <--> |1. Context Relevance: ¿El contexto recuperado es relevante a la pregunta?| Contexto
    Contexto <--> |2. Groundedness (Faithfulness): ¿La respuesta se basa 100% en el contexto?| Respuesta
    Pregunta <--> |3. Answer Relevance: ¿La respuesta atiende de forma directa a la pregunta?| Respuesta
```

- **Alucinación:** Ocurre cuando el puntaje de *Groundedness* cae, lo que indica que el LLM inventó datos que no estaban en los documentos provistos.
