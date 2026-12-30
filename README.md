# Radar de UX Research e IA

Cada viernes este repositorio lee tus fuentes (Substack, Medium y webs con RSS), puntúa los artículos,
detecta señales nuevas, actualiza el panel y te envía un resumen por correo.
El panel usa la línea de marca corporativa (crema y burdeos, Season Mix y Arial).

## Puesta en marcha (unos 20 minutos, una sola vez)

### 1. Crear el repositorio en GitHub
1. Entra en github.com, pulsa **New repository**.
2. Nombre: `radar-ux`. Visibilidad: **Public** (GitHub Pages gratuito lo exige; el panel solo contiene enlaces y resúmenes).
3. Pulsa **Create repository**.

### 2. Subir los archivos
1. Descomprime `radar-ux.zip` y abre la carpeta resultante.
2. Dentro verás: `docs`, `radar.py`, `requirements.txt`, `sources.yml`, `README.md` y `workflow-radar.yml`.
3. Selecciona los cinco primeros (todo menos `workflow-radar.yml`) y arrástralos de una vez a
   **Add file → Upload files** en GitHub. Pulsa **Commit changes**.
4. La automatización va en una carpeta oculta (`.github`) que la subida por arrastre rechaza.
   Créala a mano: **Add file → Create new file**, escribe como nombre `.github/workflows/radar.yml`
   (al teclear cada `/` se crea la carpeta), pega el contenido de `workflow-radar.yml` y pulsa **Commit changes**.
5. Comprueba en la página principal que se ven `.github`, `docs`, `radar.py`, `requirements.txt`, `sources.yml`
   y `README.md`, y que dentro de `docs` están `index.html`, `curated.json`, `competencies.json` y `workshop.json`.

### 3. Conseguir la clave del correo (gratis)
1. Entra en resend.com y regístrate **con tu correo del trabajo**. Confirma el correo que te envían.
2. Ve a **API Keys → Create API Key**, permiso de envío (*Sending access*). Copia la clave: solo se muestra una vez.
   Sin dominio propio verificado, Resend solo permite enviar al correo con el que te registraste,
   que es justo el que queremos. Comprueba sus límites gratuitos actuales.

### 4. Guardar los secretos
En el repositorio: **Settings → Secrets and variables → Actions → New repository secret**. Crea dos:
- `RESEND_API_KEY`: la clave del paso 3.
- `EMAIL_TO`: tu correo del trabajo.

No crees `ANTHROPIC_API_KEY`: sin ella, el radar funciona en **modo gratuito sin IA**.

### 5. Activar el panel
**Settings → Pages → Build and deployment → Source: GitHub Actions**. No elijas "Deploy from a branch":
esa opción usa Jekyll y falla con un error `dir_chdir0`. Con GitHub Actions, el panel se publica como página estática
desde la propia automatización, cada vez que se ejecuta el radar.

### 6. Primera ejecución
**Actions → Radar semanal → Run workflow → Run workflow**. Tarda 2 o 3 minutos: primero el radar (correo y datos) y después la publicación del panel.
Al terminar, abre el enlace que aparece en el trabajo *deploy* o entra en `https://TU-USUARIO.github.io/radar-ux/` (recarga con Ctrl+F5).
Si algo falla, abre la ejecución, copia el mensaje de error y envíamelo.

A partir de ahí se ejecuta solo cada viernes (06:00 UTC, es decir, 07:00 o 08:00 en España peninsular).

## Si el correo no llega
Revisa spam. Pide a IT que permita el remitente `onboarding@resend.dev`.
Si Actions falla en el paso del correo, el panel se actualiza igualmente.

## Marca y tipografías
Los titulares usan Season Mix SemiBold y el cuerpo Arial. Season Mix es una fuente de prueba cuya licencia
no permite redistribuirla: **no la subas al repositorio**. El panel la usa si está instalada en el equipo
(en equipos con la plantilla corporativa lo estará) y, si no, cae a Calibri, como la propia plantilla.
Colores: crema `F6F1EB`, marrón `310501`, burdeos `6B022B`, naranja `E4471D`, panel `EFE6DD`.
El modo oscuro usa la variante oscura de la plantilla.

## Modo sin IA frente a modo con IA
| | Sin IA (gratis) | Con IA (API de pago) |
|---|---|---|
| Relevancia | Palabras clave de `sources.yml` | La juzga Claude |
| Resumen | Extracto original, en inglés | Resumen en español con "por qué importa" |
| Novedad | Conceptos no vistos antes | La juzga Claude |
| Etiquetas de competencia | Por palabras clave | Solo si hay orientación concreta |

Para pasar al modo con IA, crea el secreto `ANTHROPIC_API_KEY`. Si la clave falla (por ejemplo, sin saldo),
el radar vuelve solo al modo sin IA.

## Puntuación (0 a 100)
Relevancia 45 %, autoridad 20 %, eco en Hacker News 20 % y novedad 15 %. Se cambia en `sources.yml`.
Medium y Substack no publican aplausos ni me gusta en el RSS, por eso el eco sale de Hacker News.

## Pestañas
- **Señales**: conceptos nuevos o al alza. Las 2 primeras semanas son línea base.
- **Metodología con IA**: 15 puntos en 4 bloques con una luna de cobertura (de vacía a llena según el número de fuentes).
- **Taller**: genera prompts, skills y especificaciones de agente. En iteración.
- **Comunidad**: artículos de Substack, Medium y webs, con filtros.
- **Fuentes de referencia**: 56 entradas curadas, fuentes para vigilar y lecturas.

## Personalizar
Edita `sources.yml` desde GitHub (icono del lápiz): añade tus Substacks (`https://nombre.substack.com/feed`),
cambia pesos o el número de artículos. `docs/curated.json`, `docs/competencies.json` y `docs/workshop.json`
se editan igual.

## Limitaciones
- LinkedIn no está incluido: no ofrece RSS ni API pública y rasparlo incumple sus condiciones.
- El script no se ha probado contra los feeds reales: revisa la primera ejecución.
- Si el repositorio queda sin actividad, GitHub puede pausar las tareas programadas. Se reactivan en Actions.
- Hacker News está sesgado hacia lo técnico: un buen artículo puede tener eco cero.
