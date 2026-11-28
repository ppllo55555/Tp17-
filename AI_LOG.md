# Registro de empleo de IA

**Proyecto:** Icy Tower · Edición IPET Nº 249 "Nicolás Copérnico" – Laboratorio de Programación, 6° G, 2026
**Asistente utilizado durante el desarrollo:** Claude (Anthropic)

> ⚠️ **Antes de la entrega:** rellená los espacios marcados con _COMPLETAR_ detallando tus propias acciones y pruebas.
> La consigna exige validar y comprobar cada aporte de la IA, además de poder justificar todo lo incorporado al proyecto.

| Herramienta | Propósito | Prompt textual | Análisis (4 Reglas: Claridad, Contexto, Fundamentación, Solicitud de ejemplos) | Comprobación / Pruebas |
|---|---|---|---|---|
| Claude (Anthropic) | Averiguar qué archivos del proyecto convenía subirle para recibir asistencia (debido al límite de adjuntos por mensaje en el chat) y comprender por qué no lograba ejecutar el juego. | "quiero hacer este trabajo pero no me deja mandar mas de 20 archivos q archivos te puedo mandar? aparte ns porq no me deja abrirlo" _(se adjuntó el PDF con la consigna y una imagen de la carpeta del proyecto)_ | **Contexto:** sí, proporcioné la consigna entera junto con una captura de los directorios. **Claridad:** intermedia, agrupé dos consultas distintas en un solo texto y la segunda resultó imprecisa ("no me deja abrirlo"). **Fundamentación y ejemplos:** ausentes; hubiera sido más efectivo solicitar una explicación detallada de las causas junto con un caso práctico. | El asistente explicó que el proyecto requiere ejecutarse mediante un servidor local (Live Server) en lugar de abrirse con doble clic. _COMPLETAR: probé iniciar `html/home-page.html` usando Live Server y obtuve…_ |
| Claude (Anthropic) | Adaptar el videojuego a la identidad institucional: ajustar colores de imágenes a la paleta bordó/amarillo/rojo/blanco, incorporar el escudo, traducir la interfaz y actualizar la lógica de `tower.js` (pisos temáticos de Informática y aceleración progresiva). | "pone cualquiera" _(luego de compartir todos los archivos HTML, CSS, JS, recursos gráficos del juego y el escudo institucional)_ | **Contexto:** sí, el modelo disponía de la consigna, el código fuente completo, los gráficos y el escudo. **Claridad / Fundamentación / ejemplos:** no fueron aplicados: di una orden muy genérica sin pedir justificación de las modificaciones. Por ese motivo, en el `README.md` redacté personalmente la comparativa entre el código original y cada ajuste realizado. | El modelo testeó el proyecto en un entorno de navegador automatizado (Chromium): recorrió todas las vistas comprobando ausencia de fallos en JavaScript o enlaces rotos, y simuló una partida completa hasta el Game Over validando pisos, HUD, aceleración y cartel final. _COMPLETAR: testeé personalmente el juego tanto en mi navegador como en GitHub Pages; el resultado fue…_ |
| _COMPLETAR_ | _Ej.: Comprender el funcionamiento de `checkFloor()` y analizar qué ocurre al modificar `FLOOR_SCORE`._ | _COMPLETAR (aplicar las 4 reglas)_ | _COMPLETAR_ | _COMPLETAR: realicé la prueba modificando el parámetro y…_ |

## Síntesis de tareas: IA vs. Trabajo propio

- **La IA:** procesó el recoloreo de imágenes mediante un script, editó los archivos HTML, CSS y JS, desarrolló la nueva lógica en `tower.js`, armó el borrador del `README.md` y ejecutó pruebas automatizadas en navegador.
- **Yo:** _COMPLETAR: qué secciones revisé, qué pruebas ejecuté, qué modificaciones o correcciones hice por cuenta propia y de qué manera solucioné algún problema técnico._
