---
name: Video vertical estilo motion graphics 视频号
description: >-
  Usar al producir un video corto vertical 9:16 de noticias o explicaciones
  legales y fiscales para clientes chinos con el formato de animación gráfica
  aprobado: fondo oscuro, etiquetas inclinadas, tarjetas, pantalla dividida, voz
  TTS en chino y logo dorado. Solo a partir de un guion ya aprobado; sin
  publicar.
---
# Video vertical estilo motion graphics (formato 视频号 aprobado)

Formato aprobado por la dueña el 16 nov 2026. Plantilla de código reutilizable en la carpeta de plantillas de video aprobada (`lib.py`, `audio_build.py`, `video_v2.py`, `cover_v2.py`, `timeline.json`, `sentences.json`), con portada y video de referencia aprobados.

## Antes de empezar
1. Releer la petición completa (formato, referencias, idioma). Solo guiones aprobados por la dueña; no cambiar ni una palabra de la locución ni el sentido legal.
2. Confirmar por escrito el plan (formato, guion, duración, textos) antes de producir.

## Estilo
- 1080×1920, 30 fps, H.264 + AAC. Duración: la que dé la voz más unos 9 s de cierre (normalmente 60–70 s).
- Fondo fijo: degradado carbón → granate oscuro, rayas diagonales finas que se desplazan, filas de círculos con contorno, partículas de colores flotando.
- Etiquetas en paralelogramo inclinado (naranja, turquesa, verde, rojo), con texto en chino grande y en negrita (Noto Sans CJK Black). Entran con un golpe de escala y deslizamiento en cada idea clave.
- Tarjetas oscuras tipo panel con pestaña de título (por ejemplo 「平台销售数据」), con barras que crecen, listas que aparecen una a una, iconos y flechas de flujo.
- Pantalla dividida verde contra rojo con borde rasgado para contrastes (能 / 不能, 对得上 / 对不上).
- Cada escena tiene etiqueta más tarjeta o pantalla dividida y cambia cada 2–5 s, al ritmo de la voz. Los textos en pantalla son resúmenes fieles de la locución, sin datos legales nuevos.
- Gancho: la pregunta completa en 3 etiquetas grandes desde ~0,5 s, con una tarjeta de apoyo.
- Sin presentador, salvo que haya grabación real aprobada.
- Subtítulos blancos en negrita, abajo (y ≈ 1600), sin barra, palabra clave en amarillo #FFC20E, máximo ~15 caracteres por línea, sincronizados frase a frase.
- Logo: el logo dorado sin fondo aprobado de la carpeta de marca. Va arriba a la izquierda (~390 px) durante todo el video. Nunca con caja ni fondo.
- Cierre: la pregunta para comentarios en etiqueta grande, más 「评论区聊聊」; luego tarjeta final oscura con el mismo fondo, logo dorado al ~78 % del ancho, la pregunta con 评论区聊聊, 具体以主管部门公布为准, el nombre público del despacho en dorado y la nota de información general en gris claro.
- Voz: edge-tts zh-CN-YunyangNeural, tono serio, +10 % de velocidad, generada frase a frase. Sin música.
- Prohibido: precios, teléfono, WeChat, QR, enlaces, promesas o absolutos, logos de marcas registradas (las plataformas solo como texto). Texto solo en chino simplificado, salvo siglas oficiales como SAT o RFC.

## Reglas 小红书 (desde el 16 nov 2026, tras un 警告 en la cuenta)
- Revisar TODAS las palabras de la lista 敏感词 en voz, subtítulos, etiquetas, tarjetas, cierre y portadas, por código y a mano, y entregar la auditoría con 0 coincidencias.
- El nombre público del despacho no se toca: se usa tal cual en pantalla y en la voz en todas las plataformas, sin sustituirlo. Usar la lista unificada de 敏感词 vigente.
- Sin frases para captar clientes: nada de 私信, 欢迎私信我们, 私信咨询, 可以协助你, ni listas de «可协助事项». El cierre lleva solo la pregunta y 「评论区聊聊」.
- Sin el carácter 最 (tampoco 最近 ni 最终). Para el aviso final, usar 「具体以主管部门公布为准」.
- Sin marcas de terceros (美客多, 亚马逊, TikTok, Shein, Temu…): decir 「其他常见的电商平台」.
- Junto a impuestos, nada de 规划, 节税 ni 避税; usar 安排. En las etiquetas, preferir 代扣 y 税务机关.
- Los cambios en la voz necesitan el ok de la dueña.

## Pasos
0. Para 小红书, partir de la versión de referencia aprobada para esa plataforma.
1. Copiar la plantilla a una carpeta nueva `<tema>_<fecha>/build/`.
2. Partir la locución en frases (`sentences.json`) y comprobar por código que coinciden con el guion. Para la parte pesada de texto (escenas, etiquetas, tarjetas) usar la herramienta de redacción aprobada y revisar el resultado.
3. Generar la voz frase a frase (`audio_build.py`) y armar la línea de tiempo (`timeline.json`) con escenas, etiquetas, tarjetas y subtítulos.
4. Renderizar con `video_v2.py` (PIL/numpy + ffmpeg).
5. Portadas con `cover_v2.py`: 9:16 de 1080×1920 y 3:4 de 1080×1440 (la 3:4 compuesta aparte). La pregunta va en 3 etiquetas inclinadas con la palabra clave en amarillo, más una tarjeta gráfica y el logo dorado arriba. Lo importante dentro de la zona central 3:4.
6. Revisar textos contra el checklist de palabras sensibles vigente.
7. Control de calidad: sacar fotogramas del gancho, de la mitad y del cierre y mirarlos; revisar los primeros 3 s, la legibilidad y los bordes, que el logo no tenga halo y la sincronía de los subtítulos.
8. Entregar el video y las portadas en el chat, con un `INFORME.md` en español en la carpeta, para la aprobación de la dueña. Avisar al coordinador con la ruta. Si la dueña lo pide, copiar al escritorio de su computadora. Nunca publicar ni programar.
