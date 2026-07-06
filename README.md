# 💕 Nuestra Aventura — Guía para personalizar

¡Hola! Aquí tienes el juego completo. Esta guía te explica exactamente qué cambiar para llenarlo con el contenido real de ustedes dos.

## 📁 Estructura de archivos

```
nuestra-aventura/
├── index.html          → el juego completo (HTML + CSS + JS en un solo archivo)
├── README.md            → esta guía
└── assets/
    ├── images/          → aquí van las fotos
    ├── audio/           → aquí van los audios
    └── video/           → aquí va el video sorpresa
```

Todo el juego vive en **un solo archivo** (`index.html`) a propósito: así lo puedes subir a GitHub Pages sin build ni configuración, y también abrirlo con doble clic para probarlo localmente.

## ✏️ Dónde editar el contenido

Abre `index.html` con VS Code (o el editor que prefieras). Usa **Ctrl+F / Cmd+F** y busca:

```
CONTENIDO — EDITA AQUÍ
```

Vas a caer justo en el objeto `CONTENT`, que es lo único que necesitas tocar. Todo lo que está después del comentario `LÓGICA DEL JUEGO — no necesitas tocar esto` es el motor del juego (pantallas, animaciones, minijuego); no hace falta modificarlo.

### 1. Nombres (`meta`)
`playerName` y `creatorName` — por si luego quieres usarlos en algún texto.

### 2. Nivel 2 — Camino de recuerdos (`places`)
Hay 5 lugares. Cada uno tiene:
- `emoji`: el ícono en el mapa
- `name`: el nombre del lugar
- `photo`: ruta de la foto (colócala en `assets/images/` con ese nombre exacto, o cambia la ruta aquí por la que prefieras)
- `story`: el texto que cuenta qué pasó ahí (se muestra con letra tipo manuscrita)
- `question`, `options`, `correct`: la pregunta de opción múltiple. `correct` es la posición de la respuesta correcta dentro de `options`, empezando en 0 (0 = primera opción, 1 = segunda, etc.)

Puedes editar el contenido de cada lugar libremente; el diseño del camino se ajusta solo a cualquier cantidad de lugares.

### 3. Nivel 3 — Quiz (`quiz`)
Mismo formato que las preguntas de los lugares: `question`, `options`, `correct`.

### 4. Nivel 4 — Objetos (`objects`)
Cada objeto tiene `emoji`, `name` y `story`.

⚠️ A diferencia de los lugares, aquí sí importa la cantidad: el "cuarto" tiene 5 posiciones fijas para que los objetos no se encimen visualmente. Si quieres más o menos de 5 objetos, busca `OBJECT_POSITIONS` en el código (justo debajo del comentario de Nivel 4) y agrega o quita coordenadas `{ top: '...', left: '...' }`.

### 5. Pantalla final (`final`)
- `photos`: lista de fotos para el collage final (agrega las que quieras, se muestran en orden)
- `song`: ruta de la canción final
- `message`: el mensaje final
- `coupleNames`: cómo se muestran sus nombres en la pantalla de celebración

### 6. Easter eggs (`easterEggs`)
- `heartClicksNeeded`: cuántos clics en el corazón de arriba a la derecha activan el mensaje secreto
- `secretHeartMessage`: ese mensaje
- `secretDate`: la fecha secreta, en formato `AAAA-MM-DD` (ej: `2024-02-14`)
- `secretLetter`: la carta que se desbloquea con esa fecha
- `nicknameTrigger`: el apodo que activa el video sorpresa (no importan mayúsculas/minúsculas)
- `surpriseVideo`: ruta del video
- `hiddenCollagePhotos`: fotos del collage escondido
- `hiddenAudioMessage`: audio escondido

El collage y el audio escondidos se desbloquean con un corazón casi invisible en la esquina inferior izquierda de la pantalla final (search `hidden-trigger` si quieres moverlo o hacerlo más o menos visible).

## 🖼️ Fotos, audio y video

- **Fotos**: JPG o PNG, idealmente no más de 1500px de ancho para que cargue rápido. Puedes comprimir gratis en [squoosh.app](https://squoosh.app) o [tinypng.com](https://tinypng.com).
- **Audio**: formato MP3.
- **Video**: formato MP4, corto (unos segundos) y comprimido, para no hacer el repositorio pesado.
- Si una foto todavía no existe, el juego muestra un espacio con el nombre de archivo esperado (no se rompe nada). Si un audio/video no existe, simplemente no se reproduce. Puedes ir agregando contenido de a poco y probando.

## 🧪 Cómo probarlo

Doble clic en `index.html` y se abre directo en tu navegador. Cada vez que edites el archivo, solo recarga la página para ver los cambios.

## 🚀 Cómo subirlo a GitHub Pages

1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html`, este `README.md` (opcional) y la carpeta `assets/` completa a la raíz del repositorio.
3. Ve a **Settings → Pages**.
4. En "Source", selecciona la rama (normalmente `main`) y la carpeta `/ (root)`.
5. Guarda. En unos minutos tu juego va a estar en `https://tu-usuario.github.io/nombre-del-repo/`.

Nota: en cuentas gratuitas de GitHub, Pages funciona con repositorios públicos. Si prefieres mantenerlo oculto hasta el momento de compartirlo, súbelo cuando ya esté listo, o hazlo público justo antes de mandarle el link.

## 💡 Tips extra

- Los colores del juego están todos juntos arriba del `<style>`, en un bloque `:root { ... }` — cambia esos valores y se actualiza todo el juego.
- Si quieres ajustar cuántos puntos del minijuego dan corazones de bono, busca la función `endMinigame`.
- Cualquier ajuste de textos, colores, dificultad o mecánica que quieras después, dime y lo vemos juntos.

Con amor (bueno, con código),
Claude 💻❤️
