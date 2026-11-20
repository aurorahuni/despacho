---
name: guardar-proceso-aprobado-como-skill
description: >-
  Usar cuando la dueña aprueba un proceso (guardarlo como skill) o señala un error
  (pararlo y guardarlo como regla de no hacer).
---
# Guardar lo aprobado y parar lo que está mal

## A. Proceso aprobado
Cuándo: un proceso salió bien y la dueña dio su visto bueno explícito ("perfecto", "así está bien", "ok", "me gusta"). Sin visto bueno, no se guarda.

1. Revisa el catálogo de skills: si ya hay una que cubre este proceso, mejórala en vez de crear otra.
2. Escribe solo los pasos genéricos: qué entra, en qué orden se hace, cómo se comprueba que salió bien y qué no se hace nunca.
3. Escribe la skill en español, con una descripción de una línea que diga cuándo usarla.

## B. Algo salió mal
Cuándo: la dueña dice que algo está mal, o el propio bot descubre un error en su trabajo.

1. Para en ese momento: no sigas haciéndolo ni lo repitas en otras tareas.
2. Escribe la regla de "no hacer" en una frase clara: qué estuvo mal y qué se hace en su lugar.
3. Guárdala en la skill relacionada (sección "No hacer"). Si ninguna skill encaja, guárdala en la memoria del bot; si afecta a todos los bots, en la memoria compartida.
4. Si el error vino de una skill, corrige la skill para que el paso equivocado desaparezca.

## Siempre
- Nada de datos de clientes (CURP, RFC, residencias, documentos de identidad), contraseñas, conversaciones ni nombres de archivos concretos.
- Respeta las reglas fijas de la dueña (precios en orden documentación, tiempo y precio; reglas de plataformas chinas; nada se envía, publica, paga ni borra sin su ok).
- Avísale a la dueña en una frase qué guardaste. La copia a GitHub se hace en la revisión semanal del viernes.
