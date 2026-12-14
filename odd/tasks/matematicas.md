# Feature: sección de matemáticas (Números)

Agrega a la app de prekínder (`index.html`, un solo archivo sin build) una sección de matemáticas con suma y resta moviendo objetos.
Rama: `feature/matematicas`. Idioma de UI, comentarios y commits: español neutro (tú, sin voseo), contexto Chile.

## Specs

- **S1** (pedido original, L1): "Me gustaria complementarlo con una seccion de matematicas. Me imagino algo como que sea suma y resta simplemente, pero moviendo objetos, por ejemplo, el texto dice "y se escucha" necesito agregar 2 manzanas al canasto o tengo 3 huevos, cuantos necesito para que sean 5, cosas asi. Para niños de prebasica"
  - Cada enunciado se muestra como texto **y** se escucha con la voz ya existente (`say`).
  - Ejemplos literales que deben poder aparecer: "agregar 2 manzanas al canasto" y "tengo 3 huevos, cuantos necesito para que sean 5".
- **S2** Rango: "Configurable por el adulto (5 o 10)". Se elige en el panel del adulto existente (pulsación larga); por defecto 5. Ningún número del ejercicio (inicial, a mover, resultado) supera el rango.
- **S3** Tipos de ejercicio (los cuatro): "Agregar", "Quitar", "Completar hasta N", "Contar y elegir número".
  - Agregar: "\"Agrega 2 manzanas al canasto\": arrastra objetos al canasto".
  - Quitar: "\"Hay 4 huevos, saca 1\": arrastra objetos fuera del canasto".
  - Completar hasta N: "\"Tengo 3 huevos, ¿cuántos faltan para 5?\": agrega hasta llegar".
  - Contar y elegir número: "Cuenta los objetos y toca el número correcto".
- **S4** Respuesta: "Mueve objetos y luego elige el número" — "Refuerza la asociación cantidad-número". (Detalle en L3.)
- **S5** Entrada: "Menú inicial: Sílabas o Números" — "Misma app, misma página, el perrito pregunta qué jugar".
- **S6** Preservar: el juego de sílabas existente sigue funcionando igual (modos Escribir/Elegir, letras, progreso diario guardado, pantalla final, panel del adulto, sonido).

## Tasks

| ID | Specs | Route | Estado | Commit |
|----|-------|-------|--------|--------|
| T1 | S5, S6 | gentle-ai-worker | hecho | 6595ad8 |
| T2 | S1, S3 (Agregar, Quitar, Completar), S4 | gentle-ai-worker | hecho | 9eacc39 |
| T3 | S2, S3 (Contar), S1, S6 | gentle-ai-worker | hecho | 33e74ba + corrección (commit siguiente) |

- **T1** Menú inicial con el perrito ("¿Qué quieres jugar?") y dos botones grandes: Sílabas / Números. Sílabas entra al flujo actual sin cambios de comportamiento. Números entra a una pantalla vacía/placeholder de matemáticas. Debe existir una forma visible de volver al menú desde cada juego. El título del header refleja el juego activo.
- **T2** Juego de Números: plan diario, pantalla con objetos emoji (manzanas, huevos, etc.) y un canasto; arrastrar con dedo/mouse (pointer events) dentro y fuera del canasto; los tipos Agregar, Quitar y Completar hasta N; luego elegir el número; voz, estrellas, confeti, progreso guardado separado del de sílabas; pantalla final.
- **T3** Tipo Contar y elegir número; ajuste del adulto Rango 5/10 (persistido, por defecto 5) con su texto explicativo en el panel del adulto; repaso de regresión de sílabas.

## Log

- **L1** (usuario, 14-12): "Me gustaria complementarlo con una seccion de matematicas. Me imagino algo como que sea suma y resta simplemente, pero moviendo objetos, por ejemplo, el texto dice "y se escucha" necesito agregar 2 manzanas al canasto o tengo 3 huevos, cuantos necesito para que sean 5, cosas asi. Para niños de prebasica"
- **L2** (usuario, respuestas): Rango → "Configurable por el adulto (5 o 10)"; Tipos → "Agregar", "Quitar", "Completar hasta N", "Contar y elegir número"; Respuesta → "Mueve objetos y luego elige el número"; Entrada → "Menú inicial: Sílabas o Números".
- **L3** (decisión del coordinador, interpretación de S4 por tipo):
  - Agregar: "Hay 2 manzanas en el canasto. Agrega 3 manzanas." → arrastra hasta mover 3 → "¿Cuántas manzanas hay ahora?" → elige 5.
  - Quitar: "Hay 4 huevos en el canasto. Saca 1 huevo." → arrastra 1 afuera → "¿Cuántos huevos quedan?" → elige 3.
  - Completar: "Tengo 3 huevos. ¿Cuántos necesito para que sean 5?" → agrega hasta que el canasto tenga 5 → "¿Cuántos agregaste?" → elige 2.
  - Contar: objetos ya en el canasto, sin mover → "¿Cuántas hay?" → elige.
  - La fase de elegir número aparece cuando la cantidad movida es correcta (botón Listo para confirmar el movimiento; si no es correcta, el perrito lo dice con cariño y deja corregir). Las opciones numéricas son botones grandes (cifra), al menos 3 opciones, dentro del rango. Error en el número: la opción se apaga y puede reintentar (como el modo Elegir de sílabas).
- **L6** (verificador independiente, Risk ítems 3 y 6): S1–S6 pasan. Defectos corregidos: (1) el panel del adulto hablaba el prompt de sílabas fuera de ese juego; (2) tras un movimiento incorrecto se perdía la instrucción original. Observación abierta (no pedida): los controles de sílabas siguen visibles en el panel durante Números.
- **L5** (coordinador): corte de slice de revisión tras 9eacc39 (~457 líneas desde main: T1+T2). T3 forma el siguiente slice.
- **L4** (coordinador): sin infraestructura de pruebas en el repo; verificación funcional con el navegador integrado (`gentle-browser`) sobre `index.html` vía file://. No se agregan dependencias.
