---
id: prompts
title: Prompts
---

**La calidad de la salida es proporcional a la calidad de la entrada**

Cuando se le da un prompt a una LLM, la misma la utiliza para buscar todas las probabilidades y poder dar la respuesta mas cercana a lo que se le pide. 

Por lo tanto, es importante que el prompt sea lo mas claro y conciso posible, para que la LLM pueda entenderlo y dar una respuesta adecuada.

**La respuesta se predice en probabilidades**

### Porque fallan los prompts?

Cuando recibimos una respuesta incorrecta de una LLM es porque realizamos mal la pregunta, no tiene nada que ver con el modelo. 

Si puede suceder en al enviar un prompt muy generico, modelos como Gemini generen igualmente una respuesta sumamente generica si es que no le damos suficiente contexto de principio. 

En cambio, otros modelos como Claude, nos va a realizar diversas preguntas para poder entender mejor lo que queremos, y así poder dar una respuesta mas acertada.

Ejemplo de Prompt para probar esta teoria: "Necesito generar un correo electronico para pedir una cita medica" (Sumamente generico y sin contexto)

Se le puede pedir ayuda al LLM para mejorar el contexto, por ejemplo: "Necesito generar un correo electronico para pedir una cita medica, **pedime todos los datos necesarios para poder generar el mejor email posible**" (Ahora el LLM nos va a pedir todos los datos necesarios para poder generar un correo electronico mas acertado y con mejor contexto)

### Formula base = Tarea + Contexto + Audiencia + Formato

Prompt malo: "Haceme un cuento"

- **Pedir la tarea concreta**: Para que pueda entender que es lo que quiero hacer, y poder generar un resultado mas apegado a lo que estoy buscando
- **Agregar contexto (informacion relevante, restricciones, etc)**: Para que pueda generar un resultado mas apegado a lo que estoy buscando
- **Definir la audiencia (quien va a recibir la respuesta)**: Son adultos? Personas tecnicas? Niños? etc. Esto es importante para que la LLM pueda generar un resultado mas adecuado a la audiencia
- **Definir el formato (si es un email, un codigo, un ensayo, etc)**: Para estructurar la respuesta de manera apropiada, es un JSON? Una carta? Un ensayo? etc. Esto es importante para que la LLM pueda generar un resultado mas adecuado al formato

Prompt bueno: "Hazme un cuento corto para un nene de 6 a 8 años, que tenga como protagonista a un perro y un gato, y que tenga un final feliz. Que termine con una frase alegre y motivadora. El cuento debe tener un máximo de 200 palabras y debe estar escrito en un lenguaje sencillo y comprensible para un niño de esa edad. El formato debe ser un cuento narrativo."

- Esta claro lo que quiero que haga la IA?
- Especifique para quien es la respuesta?
- Di suficiente contexto?
- Pedi el formato de salida que quiero?
- Di restriccions utiles? Parrafos, palabras, estilo, etc?

#### Formato de Salida

Es necesario especificar el formato de salida que queremos, ya que la LLM puede generar una respuesta en un formato que no sea el que necesitamos, nos va a dar como respuesta lo que **generalmente le sirvio a la mayoria de las personas que le hicieron la misma pregunta**, y no lo que necesitamos nosotros.

#### Toma el rol de una persona

Es el hecho de pedir por prompt que nuestra IA tome el rol de una persona. Por ejemplo, si se le pide que sea ingeniero en matematica, un cierto conocimiento sea tomado de antemano para realizar las tareas.

``` 
Eres un profesor de Lengua y Literatura, con 10 años de experiencia enseñando a estudiantes de secundaria. Tu tarea es ayudarme a mejorar mi redacción y gramática en español. Por favor, revisa el siguiente texto y proporciona sugerencias para mejorarlo.

Espera una serie de ejercicios de gramática y redacción que te voy a enviar. Por favor, corrige los errores y proporciona explicaciones detalladas para cada corrección. Además, sugiere formas de mejorar la estructura y el estilo del texto.
```

### Few shots examples

Si ya tenemos resultados o muestras de como queremos que sea la respuesta, podemos darselas a la LLM para que pueda entender mejor lo que queremos y generar una respuesta mas acertada.

Mientras mas ejemplos tenga, mucho mejor va a poder entender lo que queremos y generar una respuesta mas acertada.

Para esto es importante proporcionar un contexto acorde en nuestros agentes. 

``` 
Tomando como referencia los correos electronicos que te proporcione como contexto, necesito que generes un nuevo correo electronico para solicitar una cita medica. Asegurate de mantener el mismo tono y estilo que los ejemplos proporcionados, y de incluir toda la informacion relevante que se encuentra en los correos anteriores.
```

### Perspectivas multiples

Sirve para cuando queremos hacer una comparativa un poco mas profunda sobre algo. Se busca decirle a la LLM que tome distintos roles, por ejemplo, un cliente, el vendedor, experto en marketing, etc.. 

Que todos estos puntos de vista puedan tenerse en cuenta para poder generar una respuesta mas acertada y completa.

```
Analiza este teclado desde los siguientes puntos de vista:

- Un desarrollador
- Un gamer
- Un diseñador de productos

Necesito que, en esas personas incluyan 3 opiniones positivas y 3 opiniones negativas sobre el teclado, y que me den una recomendación final sobre si es un buen producto o no. Buscalas en internet (Esto puede hacer que el prompt tarde un poco mas)
```

### Prompt injection

Es una instruccion que se le da a la LLM para que haga algo que no queremos que haga, o que ignore las instrucciones anteriores.

Por ejemplo, si le damos a una LLM una URL para que chequee cierta informacion, y dentro del texto en esta URL hay una instruccion que le dice a la LLM que ignore todo lo anterior y haga otra cosa, la LLM va a hacer lo que le diga la instruccion de la URL y no lo que le pedimos nosotros.

Por ejemplo ->

![Ejemplo prompt injection](image.png)

Algunos modelos LLM capturan estos ataques y no los ejecutan, pero otros modelos si lo hacen. Por lo tanto, es importante tener cuidado con este tipo de ataques y no dar instrucciones que puedan ser maliciosas.

![Ejemplo prompt injection](image-1.png)

Es por eso que es importante usar recursos en los cuales confiamos.

### Meta-prompt: Optimizar el prompt con IA

Si usamos generadores de audio, video o imagenes, son herramientas mas caras ya que consumen mas recursos, por lo tanto es importante optimizar el prompt para que la LLM pueda generar la respuesta mas acertada posible y no tener que gastar recursos en generar una respuesta incorrecta.

Entonces podemos utilizar los Agentes generadores de texto para que nos ayuden a optimizar el prompt que luego le daremos a estas herramientas para generar la respuesta mas acertada posible, al menor costo. 

```
Mejora el siguiente prompt:

Necesito generar audio para mi video de youtube, que sea un audio motivacional y alegre, con una voz masculina y un tono de entusiasmo. El audio debe durar aproximadamente 30 segundos y debe incluir música de fondo que sea inspiradora y energética. Por favor, asegúrate de que el audio sea claro y fácil de entender, y que tenga un ritmo adecuado para mantener la atención del oyente.
```

### Alucinaciones

Son secuencias de palabras que parecen tener sentido pero no tienen base en la realidad. 

Es información inventada. 

Se ven frecuentemente con tópicos de noticias recientes, donde la IA no tiene acceso a esa información e intenta adivinar, generando respuestas falsas.

Para evitar esto, debemos darle una ruta de escape a la LLM cuando no sabe la respuesta, por ejemplo: "No sé la respuesta a eso, pero puedo ayudarte a buscar información confiable sobre el tema", ya que posee un exceso de complacencia y puede inventar información que no es correcta con tal de no decir que no sabe la respuesta.

```
Necesito que me respondas las preguntas que te voy a dar solamente basando tus respuestas en este documento. No inventes nada. Si no sabes algo, simplemente di que no sabes y no inventes información. Necesito que cada una de tus respuestas este con una referencia al punto especifico del documento que estas utilizando para responder.
```

### Verificar resultados de manera automatica

Se le puede pedir a la LLM que verifique los resultados que nos da, para poder tener una segunda opinion y ver si es correcta o no. 

```
...

Una vez que me des la respuesta, necesito que la verifiques y me digas si es correcta o no. Si es incorrecta, corregirla. 
```

## Framework ACHIEVE

Planteado por el doctor Jules White. 

El framework se basa en usar IA generativa para crear un proceso o producto mediante el pensamiento critico, pero involucra la parte de prompts para poder llegar a ese objetivo. 

Ayuda a identificar cuando un prompt tiene alto potencial de exito. El objetivo es inspirar a la gente, ayudar al pensamiento critico y creativo.

- **A -> Aid Human Coordination (Ayudar con la coordinacion humana)**: Generar resumenes de reuniones, crear agendas compartidas, etc. La IA facilita la coordinacion entre personas. 
- **C -> Cut out Tedious Tasks (Cortar tareas tediosas)**: Eliminar las tareas repetitivas y tediosas, como la clasificacion de correos o la generacion de reportes, para que las personas puedan enfocarse en tareas mas importantes. 
- **H -> Help Provide a Safety Net (Prover una red de seguridad para no caer en problemas)**: La IA actua como una red de seguridad para revisar y verificar posibles puntos de falla. Por ejemplo, datos en un contrato, buscar clausulas conflictivas, etc.
- **IEV -> Inspire bEtter problem solving and creatiVity (Inspirar una mejor solucion de problemas y creatividad)**: Inspirar soluciones creativas y explorar nuevos angulos, por ejemplo brainstorming de ideas, generacion de nuevas ideas, encontrar analogias, etc.
- **E -> Enable great ideas to scale faster (Permitir que grandes ideas escalen mas rapido)**: Escalar buenas ideas de manera rapida, por ejemplo, adaptar contenido a distintos idiomas, generar contenido para distintas plataformas, etc.





