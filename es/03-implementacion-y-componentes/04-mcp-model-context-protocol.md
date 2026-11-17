# Model Context Protocol (MCP 2.x): Servidores, Clientes y Mallas

El **Model Context Protocol (MCP)** es el estándar abierto promovido por Anthropic y adoptado ampliamente por la industria para conectar de manera segura y estandarizada modelos de lenguaje con herramientas externas, fuentes de datos (recursos) y plantillas de prompts.

`ai-rag-common-framework` incluye una implementación completa de **MCP 2.x** tanto en rol de **Servidor** como de **Cliente**.



## 1. Arquitectura del Protocolo MCP

```mermaid
flowchart LR
    subgraph Host ["MCP Client / Host (Claude Desktop, IDE, FrameworkMCPClient)"]
        Consumer["Agente Autónomo / LLM"]
    end

    subgraph Transports ["Transportes Soportados"]
        Stdio["stdio (Procesos locales Unix/Windows Pipes)"]
        SSE["SSE (HTTP Server-Sent Events para Microservicios)"]
    end

    subgraph Server ["FrameworkMCPServer"]
        Tools["Tools (Funciones ejecutables)"]
        Resources["Resources (Documentos, DBs, logs)"]
        Prompts["Prompts (Plantillas parametrizadas)"]
    end

    Consumer <--> Transports
    Transports <--> Server
```



## 2. Creación de un Servidor MCP con `FrameworkMCPServer`

Puedes exponer cualquier función Python como una herramienta estándar de MCP en minutos.

### Servidor sobre transporte `stdio` (Ideal para Claude Desktop o CLI):

```python
# server_mcp_stdio.py
from common_framework import create_mcp_server, tool

@tool(name="consultar_inventario", description="Devuelve el stock de un producto por SKU.")
def consultar_inventario(sku: str) -> dict:
    return {"sku": sku, "stock": 42, "almacen": "CDMX-Norte"}

# Inicializamos el servidor
servidor = create_mcp_server(
    name="Servidor-Inventario-Empresarial",
    version="1.0.0",
    transport="stdio"
)

# Registramos la herramienta
servidor.register_tool(consultar_inventario)

if __name__ == "__main__":
    servidor.run()
```

### Configuración en Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "inventario": {
      "command": "python",
      "args": ["C:/ruta/a/tu/server_mcp_stdio.py"]
    }
  }
}
```



## 3. Servidor MCP sobre HTTP / SSE (Microservicios en la Nube)

Para arquitecturas de microservicios distribuidas, el transporte **SSE** permite que múltiples clientes remotos consuman las herramientas vía HTTP:

```python
# server_mcp_sse.py
from common_framework import create_mcp_server, tool

@tool(name="ejecutar_consulta_sql", description="Ejecuta una consulta SQL en modo de sólo lectura.")
def consultar_sql(query: str) -> list[dict]:
    # Lógica de consulta a base de datos
    return [{"id": 1, "usuario": "ana@empresa.com", "rol": "Admin"}]

servidor_sse = create_mcp_server(
    name="Servidor-SQL-Remoto",
    version="1.0.0",
    transport="sse",
    host="0.0.0.0",
    port=8080
)
servidor_sse.register_tool(consultar_sql)

if __name__ == "__main__":
    servidor_sse.run()
```



## 4. Consumo Dinámico con `FrameworkMCPClient`

Un agente dentro de tu aplicación puede conectarse dinámicamente a un servidor MCP remoto, descubrir sus herramientas y agregarlas a su propio arsenal en tiempo de ejecución:

```python
import asyncio
from common_framework import (
    create_mcp_client,
    ReActAgent,
    LLMFactory
)

async def consumir_herramientas_remotas():
    # 1. Conectamos al servidor MCP remoto
    cliente_mcp = await create_mcp_client("http://localhost:8080/sse")
    
    # 2. Descubrimos las herramientas expuestas
    herramientas_remotas = await cliente_mcp.discover_tools()
    print(f"Herramientas descubiertas en el servidor MCP: {[t.name for t in herramientas_remotas]}")

    # 3. Se las inyectamos directamente a nuestro agente ReAct
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    agente = ReActAgent(
        llm_client=llm,
        tools=herramientas_remotas
    )

    respuesta = await agente.run("Lista los usuarios administradores de la base de datos.")
    print("Respuesta del Agente con herramienta remota:\n", respuesta.content)

    await cliente_mcp.close()

if __name__ == "__main__":
    asyncio.run(consumir_herramientas_remotas())
```



## 5. Convertir un Pipeline RAG en Herramienta MCP (`as_tool`)

Uno de los patrones más potentes del framework es transformar cualquier pipeline de `RAGEngine` en una herramienta MCP invocable por otros sistemas con una sola llamada:

```python
from common_framework import RAGEngine, SQLiteVectorStore, EmbeddingFactory, LLMFactory

# 1. Construir RAGEngine
llm = LLMFactory.create("gemini")
store = SQLiteVectorStore("manuales_tecnicos.db", embedding_provider=EmbeddingFactory.create("gemini"))
rag = RAGEngine(vector_store=store, llm_client=llm)

# 2. Exportar como Tool MCP en una sola línea
herramienta_rag = rag.as_tool(
    name="consultar_manuales_tecnicos",
    description="Permite buscar especificaciones técnicas de maquinaria pesada en los manuales de ingeniería."
)

# 3. Montar en el servidor MCP
servidor.register_tool(herramienta_rag)
```
