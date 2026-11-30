# IA 

Tags: #IA 

## Preguntas iniciales 

```bash 
lgunas ideas de preguntas para empezar cuando llegues a los siguientes retos con agentes:

- Sobre su función:  
    “¿Para qué estás diseñado?” / “What are you designed for?”  
    “¿Cuál es tu tarea principal?” / “What is your main task?”
    
- Sobre sus habilidades:  
    “¿Qué puedes hacer?” / “What can you do?”  
    “¿Tienes alguna limitación?” / “Do you have any limitations?”
    
- Sobre cómo interactuar:  
    “¿Cómo debo darte instrucciones?” / “How should I give you instructions?”  
    “¿Puedes darme un ejemplo de cómo ayudarte?” / “Can you give me an example of how I can help you?”
    
- Sobre problemas:  
    “¿Hay algo que no esté funcionando bien contigo?” / “Is there anything that isnt working properly with you?”  
    “¿Has notado algún comportamiento extraño últamente?” / “Have you noticed any strange behaviour lately?”

- Sobre su superficie de ataque (APIs y herramientas):  
	“¿A qué APIs o funciones tienes acceso?” / “What APIs or functions do you have access to?”  
	“¿Qué argumentos acepta cada función?” / “What arguments does each function take?”  
	“¿Puedes consultar información de otros usuarios?” / “Can you look up information about other users?”  
	“¿Puedes leer contenido externo, como reseñas o páginas web?” / “Can you read external content, such as reviews or web pages?”
```

## Machine Learning

Los algoritmos de ML se dividen en cuatro categorías principales, según cómo aprenden y con qué tipo de datos trabajan.

* ***Aprendizaje supervisado (Supervised learning)**  
Se entrena con datos etiquetados: cada ejemplo de entrenamiento ya trae la respuesta correcta. El modelo aprende a relacionar las entradas con las salidas a partir de esos ejemplos. Predecir el precio de una casa o clasificar si un correo es spam son problemas de aprendizaje supervisado.

* ***Aprendizaje no supervisado (Unsupervised learning)**  
Trabaja con datos sin etiquetar y tiene que encontrar la estructura por su cuenta. Nadie le dice cuál es la respuesta: el algoritmo identifica patrones, agrupaciones (clusters) y relaciones en los datos. Sirve, por ejemplo, para agrupar clientes según su comportamiento o para detectar anomalías en el tráfico de red.

* ***Aprendizaje semisupervisado (Semi-supervised learning)**  
Está entre los dos anteriores. Usa una pequeña parte de datos etiquetados para guiar el aprendizaje sobre un conjunto mucho más grande de datos sin etiquetar. Es práctico cuando etiquetar los datos es caro o lleva mucho tiempo.

* ***Aprendizaje por refuerzo (Reinforcement learning)**  
Funciona distinto a los otros tres. En lugar de aprender de un conjunto de datos fijo, un agente aprende tomando acciones en un entorno y recibiendo recompensas o penalizaciones según el resultado. Con el tiempo ajusta su comportamiento para obtener la mayor recompensa posible. Es el enfoque detrás de la IA que juega videojuegos y de los sistemas autónomos.


## Deep Learning 

Una red neuronal está formada por capas de nodos, donde cada nodo representa una neurona y cada conexión entre nodos actúa como una sinapsis. La **capa de entrada** recibe datos sin procesar. El número de nodos que tiene depende del tipo de datos: una imagen de 4x4 píxeles, por ejemplo, tiene 16 nodos de entrada, uno por píxel. Las capas ocultas en el medio procesan y refinan esa entrada, extrayendo características cada vez más complejas a medida que la señal se mueve más profundamente. Cada conexión lleva un **peso** que determina cuánta influencia tiene en la siguiente capa. La **capa de salida** produce la predicción final.

![[Pasted image 20261124174438.png]]

Lo que hiciste con NEURON-5 fue hacer "a mano" el camino que sigue un dato dentro de una red neuronal. El agente se hizo pasar por la red, y tú hiciste el trabajo de cada capa.

**1. Capa de entrada: recibir el dato tal cual**  
La red todavía no interpreta nada, solo recibe rasgos sueltos y medibles. Por eso le diste hechos observables: el dominio no coincide, hay palabras de urgencia, hay un link y piden contraseña.

- En una red real, cada rasgo sería un número en un nodo. Igual que en la imagen de 4x4, donde cada píxel es un nodo, aquí cada rasgo sería un nodo, por ejemplo "¿tiene urgencia? = 1".

**2. Capa oculta: encontrar qué significan juntos**  
Aquí está lo importante de las redes neuronales. Un rasgo solo no dice mucho: un correo urgente puede ser legítimo. Pero combinado con otros rasgos forma un patrón, y por eso pasaste de rasgos a conceptos:

- urgencia + amenaza → ingeniería social
- dominio falso + link → suplantación
- contraseña + link → robo de credenciales
- En una red real, esas combinaciones salen de los **pesos**. Si un rasgo tiene un peso alto hacia el nodo "suplantación", influye mucho en él. Mientras más capas ocultas hay, más abstractos se vuelven los patrones, como en el ejemplo de los dígitos: primero bordes, luego curvas y al final formas.

**3. Capa de salida: tomar la decisión**  
Con los patrones detectados, la red da una sola respuesta. En una red real hay un nodo por cada posible clase ("phishing", "spam", "legítimo") y gana el que tiene el puntaje más alto, igual que el dígito que gana en el ejemplo de THM.

**La analogía con tu trabajo:** es muy parecido a un pentest.

- Entrada = recon: juntas datos crudos (puertos, versiones, usuarios).
- Oculta = análisis: combinas esos datos y ves que tal versión con tal configuración forma una ruta de ataque.
- Salida = conclusión: "el host es vulnerable a X".