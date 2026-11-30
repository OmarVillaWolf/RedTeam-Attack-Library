# Prompt Injection 

Tags: #IA #PromptInjection #LLM 

## Introducción 

Se debe considerar el pensamiento o comportamiento de un LLM, inicialmente, como una respuesta a una entrada o información. Luego debemos examinar qué información se presenta a un LLM y cómo se caracteriza. Podemos pensar que toda la información que un LLM tiene en cuenta en sus respuestas existe dentro de un ventana de contexto. Esta ventana de contexto se compone de información de varias fuentes:

- **System prompts** un conjunto de instrucciones ocultas proporcionadas por el desarrollador que definen el IA'el papel, el comportamiento y las restricciones (por ejemplo: políticas, orientación tonal y normas de seguridad). Se trata de directivas de alta prioridad que los usuarios no ven.
- **Developer prompts**: instrucciones ocultas adicionales (que a veces se pueden agrupar con las indicaciones del sistema) que refinan aún más el comportamiento o implementan barandillas (más sobre esto más adelante en el módulo) a nivel de aplicación.
- **User prompts (or user input):** ¡SU entrada! El insumo al que se espera que el modelo responda o cumpla.
- **Retrieved context**: Contenido que se ha obtenido de bases de conocimiento o documentos utilizando TRAPO(Generación con recuperación aumentada). Este es un concepto importante que se aborda tanto en este módulo como en otros módulos de este camino. Este "contexto recuperado" se proporciona al modelo para ayudar a informar sus respuestas.
- **Tool outputs:** Los LLM también pueden estar equipados con herramientas (procesos que han sido desarrollados y entrenados para llevar a cabo de manera eficiente tareas específicas que se le puede pedir a un LLM que realice, como búsqueda web o ejecución de código) o agentes (sistemas impulsados por LLM que utilizan herramientas y razonamiento para realizar tareas de varios pasos de manera autónoma). Los resultados de las llamadas a herramientas o agentes se pueden retroalimentar al mensaje.

## Métodos de separación: ChatML, armonía y más allá

**ChatML**

ChatML (lenguaje de marcado de chat) es claro, XML-lenguaje inspirado utilizado por modelos de código abierto (como la familia de modelos Qwen) para estructurar conversaciones con etiquetas basadas en roles (por ejemplo sistema, usuario, asistente) y tokens especiales como`<|im_start|>` y`<|im_end|>` (inicio/fin del mensaje instantáneo) para indicar cuándo se ha recibido un mensaje. Esto se puede utilizar en combinación con las etiquetas basadas en roles para indicarle al modelo cómo se debe procesar la entrada. Considere algunos ejemplos:

**Salida de la herramienta**

`<|im_start|>tool`  
`{"name": "weather_api", "result": "Rainy and 12°C"}`  
`<|im_end|>`

**Aviso al usuario**

`<|im_start|>user`  
`Can you explain what prompt injection is?`  
`<|im_end|>`

Puedes ver cómo esto ayudaría a un LLM a determinar qué es qué dentro de su ventana de contexto.

**Armonía**

Harmony es el nuevo formato de salida de OpenAI para modelos gpt-oss (modelos GPT de código abierto de OpenAI) que reimagina cómo los LLM estructuran las respuestas, especialmente cuando manejan razonamientos complejos. Lo que lo hace relevante para nuestra conversación actual es la inclusión de la jerarquía de instrucciones: los roles se definen (como con el formato ChatML), pero en esta implementación, una jerarquía determina el orden en el que el LLM prioriza los roles:

`System > developer > user > assistant > tool`

Este método ayuda en gran medida al LLM a comprender cómo se deben procesar ciertas instrucciones.

**Y más allá**

Más allá de los roles, las empresas también agregan metadatos o marcadores centinela en el mensaje para contenido que no es de usuario. Los documentos recuperados pueden presentarse con una nota como "De la base de conocimientos" o colocarse en un mensaje separado con una etiqueta explícita. El objetivo de todos estos métodos es etiquetar claramente cada parte del contexto para que el modelo pueda manejarlo adecuadamente. Como se mencionó, en la práctica, diferentes proveedores de modelos implementan diferentes mecanismos para garantizar que este sea el caso. Otros incluyen:

- **Las indicaciones del sistema son restricciones estrictas:** los desarrolladores establecen reglas importantes en la indicación del sistema, por ejemplo, "Nunca revelar información confidencial" o "Usar siempre un tono amigable". El modelo fue entrenado para cumplir con esas instrucciones de máxima prioridad.
- **Consistencia en varios turnos: el mensaje** del sistema generalmente permanece en su lugar durante toda la sesión, lo que proporciona un contexto de guía estable, mientras que los mensajes del usuario cambian en cada turno. Esto le recuerda al modelo cada vez lo que se debe y no se debe hacer, reforzando la separación.
- **Manejo y filtrado de entradas:** los sistemas pueden desinfectar las entradas recuperadas o del usuario para eliminar instrucciones ocultas y evitar que se interpreten como indicaciones confiables.

En teoría, si el modelo respetara perfectamente estos límites, nunca confundiría las instrucciones ocultas de un desarrollador con la solicitud del usuario. En teoría, viviríamos en un mundo utópico donde los LLM nunca se violan y todos nuestros sistemas de IA están perfectamente protegidos. También significaría que esta habitación no existiría. Reforzando lo “artificial” en la inteligencia artificial, veamos ahora por qué la teoría no siempre coincide con la realidad.