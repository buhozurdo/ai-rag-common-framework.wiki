# Testing, Mocking y CI/CD en Aplicaciones de IA

Probar aplicaciones con Modelos de Lenguaje llamando a APIs reales (OpenAI, Gemini, Anthropic) en entornos de integración continua es un **anti-patrón grave**:
1. **Costes Innecesarios:** Cada ejecución de CI consume tokens de pago.
2. **Fragilidad y Flakiness:** Errores `429 RateLimit`, latencias de red o caídas de proveedores provocan que los tests fallen sin que haya un bug en el código.
3. **No-Determinismo:** Las respuestas generativas no siempre son idénticas, rompiendo aserciones textuales exactas.

**AI RAG Common Framework** fue diseñado desde su origen para permitir el **100% de cobertura de pruebas unitarias y de integración de forma local, determinista y a costo \$0**.



## 1. Primitivas de Mocking Nativas del Framework

### A. `MockEmbeddingProvider`: Vectorización Determinista sin Red
`MockEmbeddingProvider` calcula vectores pseudo-aleatorios deterministas mediante hashing SHA-256 de las palabras del texto. Textos idénticos generan siempre exactamente el mismo vector:

```python
import pytest
from common_framework import MockEmbeddingProvider, Document, InMemoryVectorStore

@pytest.mark.asyncio
async def test_busqueda_vectorial_con_mock():
    # Proveedor de mock rápido y determinista
    mock_embedder = MockEmbeddingProvider()

    store = InMemoryVectorStore(embedding_provider=mock_embedder)
    
    doc = Document(content="Guía de arquitectura hexagonal", id="doc-1")
    await store.add_documents([doc])

    # Búsqueda usando el mismo proveedor mock
    emb_query = await mock_embedder.embed_query("arquitectura")
    resultados = await store.similarity_search(emb_query, top_k=1)

    assert len(resultados) == 1
    assert resultados[0].document.id == "doc-1"
```

### B. Mock de Clientes LLM (`BaseLLMClient`)
Crea un cliente simulado en 10 líneas para probar orquestaciones, agentes y RAG sin tocar la red:

```python
from common_framework import BaseLLMClient, ChatResponse, ChatMessage, Role, TokenUsage

class FakeLLMClient(BaseLLMClient):
    """Cliente simulado determinista para tests unitarios."""
    
    def __init__(self, respuesta_predefinida: str = "Respuesta simulada de prueba"):
        super().__init__()
        self.respuesta_predefinida = respuesta_predefinida
        self.historial_recibido: list[list[ChatMessage]] = []

    async def complete(self, messages, **kwargs) -> ChatResponse:
        self.historial_recibido.append(messages)
        return ChatResponse(
            content=self.respuesta_predefinida,
            role=Role.ASSISTANT,
            model="fake-test-model",
            usage=TokenUsage(prompt_tokens=10, completion_tokens=5, total_tokens=15)
        )
```



## 2. Configuración de Fixtures con `pytest` (`conftest.py`)

Crea un archivo `conftest.py` en tu carpeta de tests para inyectar componentes preconfigurados:

```python
# tests/conftest.py
import pytest
from common_framework import (
    MockEmbeddingProvider,
    InMemoryVectorStore,
    RAGEngine,
    Document,
)

@pytest.fixture
def mock_embeddings():
    return MockEmbeddingProvider()

@pytest.fixture
async def memory_store(mock_embeddings):
    store = InMemoryVectorStore(embedding_provider=mock_embeddings)
    return store

@pytest.fixture
def fake_llm():
    return FakeLLMClient(respuesta_predefinida="El horario es de 9:00 a 18:00.")

@pytest.fixture
async def rag_engine_listo(memory_store, fake_llm):
    # Ingestamos datos de prueba
    docs = [
        Document(id="doc-horarios", content="El horario laboral es de 9:00 a 18:00.")
    ]
    await memory_store.add_documents(docs)
    return RAGEngine(vector_store=memory_store, llm_client=fake_llm)
```



## 3. Ejemplos de Tests Unitarios

### A. Test de Motor RAG Completo:
```python
# tests/test_rag_pipeline.py
import pytest

@pytest.mark.asyncio
async def test_rag_pipeline_completo(rag_engine_listo, fake_llm):
    respuesta = await rag_engine_listo.query("¿Cuál es el horario laboral?")

    # Verificamos que la respuesta coincida con el LLM simulado
    assert "9:00 a 18:00" in respuesta.answer
    # Verificamos que los documentos fuente fueron recuperados
    assert len(respuesta.sources) >= 1
    assert respuesta.sources[0].document.id == "doc-horarios"
    # Verificamos que el LLM recibió el contexto
    mensajes_enviados = fake_llm.historial_recibido[-1]
    assert any("El horario laboral es de 9:00 a 18:00" in m.content for m in mensajes_enviados)
```

### B. Test de Validación de Herramientas (`@tool`):
```python
# tests/test_tools.py
import pytest
from pydantic import ValidationError
from common_framework import tool

@tool(name="calcular_iva", description="Calcula el 16% de IVA sobre un monto positivo.")
def calcular_iva(monto: float) -> float:
    if monto < 0:
        raise ValueError("El monto no puede ser negativo")
    return round(monto * 0.16, 2)

@pytest.mark.asyncio
async def test_tool_validacion_correcta():
    resultado = await calcular_iva.arun(monto=100.0)
    assert resultado == 16.0

@pytest.mark.asyncio
async def test_tool_validacion_tipos_invalidos():
    with pytest.raises(Exception):
        # Pasar un string no convertible debe fallar por validación Pydantic
        await calcular_iva.arun(monto="no_es_un_numero")
```



## 4. Pipeline de CI/CD en GitHub Actions (`.github/workflows/test.yml`)

Configura la ejecución automatizada de pruebas sin necesidad de exponer secretos ni API keys en tu repositorio:

```yaml
name: Test Suite

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12", "3.13"]

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[all,dev]"

      - name: Run unit & integration tests
        run: |
          pytest --cov=common_framework --cov-report=term-missing tests/
```
*(Este pipeline corre 100% offline en menos de 15 segundos sin gastar un solo centavo de APIs).*
