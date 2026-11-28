# 🧗 Icy Tower · Edición IPET Nº 249 "Nicolás Copérnico"

| | |
|---|---|
| **Institución** | IPET Nº 249 "Nicolás Copérnico" – Córdoba capital |
| **Orientación** | Informática |
| **Materia** | Laboratorio de Programación |
| **Curso** | 6° G |
| **Año** | 2026 |
| **Estudiante** | _Kevin Romero_ |
| **Actividad** | Trabajo Práctico Recuperatorio: Adaptación y Publicación de *Icy Tower* |

▶️ **Probar en línea (GitHub Pages):** _COMPLETAR: https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/_

---

## 📌 Créditos y proyecto base

Este desarrollo consiste en una versión adaptada del juego **Icy Tower** (construido en HTML, CSS y JavaScript) tomada del repositorio
[chavi362/Icy-Tower](https://github.com/chavi362/Icy-Tower), distribuido bajo licencia MIT.
Tanto la mecánica principal del juego como el manejo de cuentas y la arquitectura base corresponden al trabajo original y sus autores.
El emblema del IPET Nº 249 es propiedad de la institución educativa.

## 🎨 Detalles de la personalización

**Identidad estética institucional**
- Colores oficiales: **bordó `#7B1E3A`**, **amarillo `#F2C200`**, **rojo `#C8102E`** y **blanco**. Estas variables se encuentran declaradas en `css/school-theme.css`.
- Cielo celeste con nieve → fondo degradado en tono bordó; bloques naranjas → ladrillos en bordó; encabezados azul metálico → amarillo metálico.
- Escalones con los colores institucionales: amarillo (al comienzo), blanco y rojo conforme se sube en la torre.
- Personajes vestidos con indumentaria en bordó y amarillo.
- **Escudo del IPET Nº 249** junto a la información del colegio y la orientación presentes en todas las vistas (inicio, menús y partida).
- Toda la interfaz fue pasada al español (opciones de menú, registros y avisos dentro del juego).

**Ambientación de Informática (programación en JavaScript)**
- **Niveles temáticos:** cada 10 escalones (30 puntos) se avanza de nivel: *Hardware → Sistemas operativos → Redes → Programación → Bases de datos → Ciberseguridad → Inteligencia artificial → Nivel Copérnico 249*.
- **Incremento gradual de dificultad:** a mayor altura alcanzada, mayor es la velocidad de ascenso de la torre.
- **Frases personalizadas** al iniciar (“¡A LA TORRE!”) y al finalizar la partida (“Segmentation fault (core dumped)”, “Error 404: plataforma no encontrada”…).

**Ajustes técnicos (compatibilidad con GitHub Pages)**
- `icy-tower-home.html` intentaba cargar `../JS_GAME/score.js`, un directorio inexistente → se quitó esa llamada rota.
- Se cambió el nombre de `high scores.png` a `high_scores.png` (los espacios en nombres de archivos generan inconvenientes en direcciones web).
- Se incorporó `<meta charset>` en `game-scores.html` porque las tildes se visualizaban de forma incorrecta.
- Se comprobó que **todas las rutas sean relativas** y coincidan exactamente en mayúsculas y minúsculas (ya que GitHub Pages diferencia `Home.html` de `home.html`).

## 🔧 Archivos editados y modificaciones realizadas (Etapa 3)

### `js/tower.js` (funcionamiento del juego)

| Comportamiento en el código base | Funcionamiento actual |
|---|---|
| `movingScreen()` desplazaba los escalones hacia abajo a un **ritmo constante**: `blocks[i].y + gameConf.velocity[1]`. | Implementa la nueva función `currentSpeed()`: `velocidad_base + piso × 0.04`, con un límite máximo del **doble** de la velocidad inicial. A medida que subís, la torre acelera. |
| El único avance visible eran los "steps" (al llegar a 25 y 50 puntos se modifica el diseño de los escalones y comienzan a desplazarse). | Se **conservan** dichos steps y se incorporan los **pisos**: `checkFloor()` obtiene `piso = Math.floor(puntaje / 30)`. Cuando se supera un piso, actualiza el registro y prepara un aviso visual. |
| No existía notificación alguna al subir de etapa. | `drawFloorBanner()` muestra un letrero dentro del canvas (“PISO 2 · Redes”) por 2,5 segundos, mientras que `updateFloorHud()` refresca el indicador “Piso N” al lado de la pantalla de juego. |
| Al arrancar mostraba “LET'S START” y al terminar “your score is …”. Los textos usaban degradados en magenta, verde, rojo y azul. | Ahora muestra “¡A LA TORRE!” y “puntaje: …”. Los degradados emplean tonos amarillo y blanco. |
| En la derrota únicamente se veía “GAME OVER”. | `showGameOverMessage()` selecciona aleatoriamente una frase relacionada con programación e indica el piso máximo alcanzado. |

Cada intervención en el código está señalizada mediante comentarios `[IPET 249]` (detallando su estado previo).

### Resto de los archivos

| Archivo | Modificación |
|---|---|
| `css/school-theme.css` (**nuevo**) | Definición de colores institucionales, estilos para el escudo, indicador lateral de piso, tabla de puntuación y cartel de fin de partida. |
| `css/*.css` (8 archivos) | Sustitución de los tonos originales (dorado, azul, magenta) por las variables cromáticas del colegio. |
| `html/*.html` (8 archivos) | Vinculación de `school-theme.css`, inserción del escudo, traducción de contenidos y arreglo de rutas. `tower.html` incorpora además el indicador de piso y el aviso de Game Over. |
| `js/login-sign-in.js`, `js/iframe-hello-user.js`, `js/game-scores.js` | Únicamente adaptación de mensajes al español (sin alterar su funcionamiento). |
| `image/*` | Gráficos adaptados a la paleta institucional (escenario, muros, escalones, carteles, personajes, logotipo, íconos) y agregado de `escudo-ipet249.png` (nuevo). |
| `index.html` (**nuevo**) | Redirecciona automáticamente hacia `html/home-page.html` para iniciar el juego directamente desde el enlace principal de GitHub Pages. |

## 🎮 Guía de juego

1. Ingresá al juego (usando el enlace de GitHub Pages situado arriba).
2. **Creá tu cuenta** ingresando tu nombre, un email y una clave (de al menos 8 caracteres, combinando letras y números). La información queda almacenada localmente en tu navegador (`localStorage`).
3. Presioná la imagen del centro → **Nuevo juego** → seleccioná un personaje → definí la dificultad.
4. Indicá si deseás activar el sonido de fondo y ¡empezá a subir!

**Dificultades:** *Principiante*, *Avanzado* y *Campeones* modifican tanto la rapidez de la torre como la separación entre escalones.

### Mandos

| Tecla / acción táctil | Función |
|---|---|
| ⬅️ / ➡️ | Desplazarse hacia la izquierda / derecha |
| ⬆️ (sostener) | Saltar (a mayor tiempo presionada, mayor altura de salto) |
| Dispositivos móviles: pulsar la pantalla / deslizar hacia los lados | Saltar / desplazarse |

**Sistema de puntos:** se suman 3 puntos por cada escalón alcanzado. Caer al fondo luego de haber superado las plataformas iniciales finaliza la partida.

## 💻 Ejecución en computadora local

El juego **no inicia** si se abre el archivo HTML directamente con doble clic (por bloqueos de seguridad del navegador). Es necesario levantar un servidor local:

- En VS Code → complemento **Live Server** → clic derecho sobre `html/home-page.html` → *Open with Live Server*, o bien
- Ejecutar `python -m http.server` dentro del directorio del proyecto e ingresar a `http://localhost:8000/html/home-page.html`.

## 🤖 Empleo de Inteligencia Artificial

El registro detallado de uso se encuentra disponible en [`AI_LOG.md`](AI_LOG.md).
