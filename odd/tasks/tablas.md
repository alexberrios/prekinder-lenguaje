# Feature: sección de multiplicación (Tablas)

Tercer juego del menú inicial (`index.html`, un solo archivo sin build). Idioma de UI, comentarios y commits: español neutro (tú, sin voseo), contexto Chile.
Reutiliza paleta, tipografías, perrito, voz (`say`), estrellas, resumen final, `guard()` de 400 ms y el panel "Para el adulto: mantén presionado".

## Specs

- **S1** Menú: tercera tarjeta `✖️ Tablas` junto a Sílabas y Números. Título del header "Tablas"; "Volver al menú" y parlante (sonido) disponibles.
- **S2** Sesión diaria de 10 ejercicios (10 estrellas). Final: `Al primer intento`, `Repasadas`, "Mañana habrá ejercicios nuevos." y "Practicar otra vez hoy".
- **S3** Ajustes del adulto: tablas activas (chips múltiples `0 y 1`, `2`…`10`; por defecto 2, 5 y 10; no se puede quitar la última y se muestra un aviso) y modo (`Con dibujos`, `Mixto` por defecto, `Solo memoria`). Los cambios rigen desde el próximo ejercicio y el avance del día se mantiene.
- **S4** Ejercicio `A × B = ?`, con A = tabla activa (A grupos de B objetos). Visual: grupos de objetos + voz "Hay {A} grupos con {B} en cada uno. ¿Cuántos hay en total?". Directo: solo la operación + voz "¿Cuánto es {A} por {B}?".
- **S5** 6 opciones en orden aleatorio: la correcta y 5 distractores únicos, enteros ≥ 0 (A+B, tabla vecina, cercanos al resultado). La posición correcta no se repite seguida.
- **S6** Errores: 1.º apaga la opción y permite reintentar (en directo revela los grupos como puente mental); 2.º resalta la correcta, cuenta como repasada y habilita Siguiente.
- **S7** Repetición espaciada: se guardan las operaciones falladas (`"AxB"`); al armar la sesión entran hasta 4 falladas de los últimos 14 días que pertenezcan a tablas activas.

## Decisiones (mejoras al prompt original)

- **D1** Tablas 2 a 10 cubren ×1 a ×10 (sin ×0, trivial); el chip `0 y 1` cubre A = 0 y A = 1 con ×0 a ×10. Las 10 operaciones del día son únicas y repartidas entre las tablas activas.
- **D2** Presupuesto visual: hasta 30 objetos se dibujan grandes (26 px), hasta 60 medianos y sobre eso pequeños (12 px) para que 10 × 10 quepa a 320 px. 0 grupos muestra "No hay grupos"; ×0 muestra grupos "vacío".
- **D3** `Mixto` = 5 con dibujos y 5 solo operación por sesión, en orden aleatorio.
- **D4** Voz en palabras ("tres por cuatro es doce"), con singular ("un grupo") y "cero"/"uno"; nunca adelanta la respuesta. Tocar el perrito o "Escuchar otra vez" repite el enunciado vigente.
- **D5** Falladas: se limpian tras 2 aciertos al primer intento; tope de 60 entradas; las de más de 14 días se descartan.
- **D6** El plan del día se guarda en `localStorage` (`tablas-v1`) para que un cambio de tablas o modo a mitad del día no repita ni reordene lo ya hecho. Claves: `tablas-v1`, `tablas-ajustes-v1`, `tablas-falladas-v1`.
- **D7** Pantallas horizontales anchas: Números y Tablas usan una sola columna centrada (antes la escena de Números quedaba a un cuarto del ancho).

## Verificación

- Lógica pura (extraída de `index.html` entre `tablas:pure:start/end`): 4.840 combinaciones A, B de 0 a 10 con 6 opciones únicas, enteros entre 0 y 110; planes únicos y de tablas activas.
- Navegador (Playwright): menú, flujo completo de 10 ejercicios, errores 1.º y 2.º, anti doble toque, panel del adulto, cambio de tablas a mitad del día, persistencia en `http://`, 320 / 360 / 412 / 768 / 1024 / 1280 px en claro y oscuro, regresión de Sílabas y Números.
