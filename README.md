# EBIS · News Reporter

Flujo de n8n que coge la noticia más reciente de WWWhat's new, la resume en español con IA, crea una ilustración y lo manda todo a Telegram en un solo mensaje. Tarda unos 20 segundos y cuesta unos 0,04 $.

![Imagen generada por el flujo](imagen-ultima-ejecucion.png)

## Decisiones clave

- **Fuente:** comparé cinco RSS. Elegí WWWhat's new porque trata de tecnología e innovación y da el texto completo, que la IA necesita para no inventar.
- **Tono:** informativo, cercano y divulgativo, porque el mensaje se lee en el móvil, entre otros chats. La IA solo puede usar lo que dice la noticia y tiene que indicar de dónde sale cada dato.
- **Modelo de texto:** empecé con el más barato, pero cambiaba el sentido de algunos datos. Comparé dos modelos con 12 resúmenes y elegí gpt-6.1-terra. Cuesta unos 0,002 $ más por noticia.
- **Imagen:** la IA escribe la escena a partir del resumen y yo fijo el estilo: tinta negra, fondo crema y un solo color, naranja. Así todas parecen del mismo boletín, sin marcas ni texto.
- **Disparador manual:** para controlar el gasto y revisar cada resultado.

## Gestor de errores

Si falla la escena, la imagen o el envío de la foto, la noticia llega igual, solo con texto, y queda anotado dónde ha fallado. Lo probé pidiendo un modelo de imagen que no existe. No cubre un fallo del RSS, del resumen o del propio Telegram: en esos casos el flujo se para.

## Límites

- Si no hay una noticia nueva, repite la última.
- El resumen no siempre explica bien por qué importa la noticia.
- A veces presenta una conclusión del autor de la noticia como si fuera un hecho. Añadí una regla para evitarlo, pero no siempre la cumple, así que conviene que una persona revise el texto antes de publicarlo.

## Cómo usarlo

1. Importa `ebis-news-reporter.json` en n8n (probado en la versión 2.44.6).
2. Elige tus credenciales de OpenAI y de Telegram en los nodos que las piden.
3. Cambia `TU_CHAT_ID` por el tuyo en los dos nodos de Telegram.
4. Pulsa **Execute workflow**.

n8n está instalado en mi ordenador, por eso comparto el archivo y no un enlace al flujo. El modelo de imagen devuelve un archivo, no un enlace, y por eso la imagen también está aquí.

Lo he montado con ayuda de Claude Code.
