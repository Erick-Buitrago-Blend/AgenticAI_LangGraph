# Lo que he aprendido sobre agentes

## El modelo de chat y su cliente

`ChatOpenAI` es la integración de **LangChain** para configurar un modelo de chat. Aunque el nombre diga “OpenAI”, también puede conectarse a otros servicios que ofrecen una API compatible, como Gemini en este notebook.

Al crear `model`, se le indica qué modelo usar (`gemini-3.5-flash-lite`), a qué endpoint enviar las solicitudes y qué API key usar. Esto configura el modelo; todavía no le envía una pregunta.

## Cómo se construye el agente

La clase `Agent` del notebook combina **LangChain** y **LangGraph**. Al instanciarla, recibe:

- **El modelo** (`model`), para que el agente pueda consultar a Gemini.
- **Las herramientas** (`tools`), que en este ejemplo incluyen la búsqueda de Tavily.
- **El prompt del sistema** (`system`), con instrucciones para el agente.

Dentro de la clase, `model.bind_tools(tools)` configura el modelo para que conozca las herramientas disponibles y pueda solicitar su uso. La clase también guarda las herramientas en un diccionario para encontrarlas y ejecutarlas por nombre.

## El grafo del agente

Durante la inicialización, la clase arma un grafo de LangGraph con dos nodos:

- **`llm`**: envía al modelo el historial de mensajes y, si existe, el prompt del sistema.
- **`action`**: ejecuta las herramientas solicitadas por el modelo y devuelve sus resultados.

El punto de entrada es `llm`. Desde allí, una conexión condicional revisa la respuesta:

- Si el modelo **no solicita herramientas**, el flujo termina.
- Si solicita una o más herramientas, el grafo pasa a `action`.

Después de `action`, una conexión vuelve a `llm`. Así, el modelo recibe los resultados de las herramientas y puede responder al usuario o solicitar otra acción. Si una herramienta falla o su nombre no es reconocido, el nodo devuelve un mensaje con el resultado o el error para que el modelo lo vea en el siguiente paso.

El ciclo continúa hasta que el modelo deja de solicitar herramientas. Esto permite que el modelo reaccione a los resultados, pero no garantiza por sí solo que todas las acciones hayan tenido éxito: el grafo termina cuando la respuesta no incluye solicitudes de herramientas.

## Cómo se ejecuta

La instancia, por ejemplo `abot`, se crea pasando el modelo, las herramientas y el prompt del sistema. Luego, al invocar el grafo con un mensaje inicial, LangGraph ejecuta los nodos siguiendo las conexiones definidas.

```text
Mensaje del usuario
        ↓
Nodo llm: consulta a Gemini
        ↓
¿Gemini pidió usar alguna herramienta?
       ↙                         ↘
     No                           Sí
     ↓                             ↓
    Fin                    Nodo action: ejecuta
                                   ↓
                         Devuelve resultados al grafo
                                   ↓
                         Vuelve al nodo llm
```

En resumen: **LangChain configura el modelo y sus herramientas; LangGraph coordina cuándo consultar al modelo, cuándo ejecutar herramientas y cómo devolver sus resultados.**
