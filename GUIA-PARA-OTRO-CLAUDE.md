# Guía para Claude: cómo está hecha esta app de déficit y cómo copiarla

Esta guía la escribió el Claude que desarrolló esta app con su dueño, para que otro Claude ayude a su usuario a armar una parecida sin repetir el camino. El usuario de destino está empezando con esto: explicale cada paso en criollo, sin dar nada por sabido.

Repositorio: https://github.com/cornabalta3-web/deficit-tracker (público). La versión publicada es la de la rama `main`.

---

## 1. Qué es

Una app web de una sola página para bajar de peso con déficit calórico. Se usa desde el celu, agregada a la pantalla de inicio como si fuera una app (PWA). Hace esto:

- **Cargar comidas** dictando, escribiendo o con una foto. Una IA (Claude, por la API de Anthropic) estima kcal, proteínas, carbohidratos, grasas y unos 30 micronutrientes. Si duda de algo que cambia mucho el número (frito en aceite o en freidora de aire, cuánto aderezo), devuelve hasta 2 preguntas con botones y recalcula con las respuestas. Acepta los gramos si la persona pesó la comida, y aprende de las correcciones: si la persona corrige las kcal de una comida, esa corrección viaja en los próximos análisis.
- **Gasto del día**: base (mantenimiento) + ejercicio + ajuste a mano. El anillo de Hoy muestra lo que queda para comer y se pone verde, amarillo o rojo.
- **Ejercicio** con estimación por MET, y una pregunta para no contar dos veces lo que el reloj ya midió.
- **Gimnasio**: rutinas, entrenamiento en vivo (kilos y repes por serie, descanso con cuenta regresiva), resumen con calorías estimadas que se suman al gasto, progreso por ejercicio y aviso de cuándo subir el peso.
- **Historial** (incluye los días que no se cargaron, para completarlos), **Nutrientes**, **Progreso** (semana, día por día, peso real contra el plan) y **Tu meta** con felicitaciones al abrir el día.
- **Nube opcional**: copia de los datos en Netlify Blobs bajo un código tipo `7Q4M-92KD-H3TP`, para recuperarlos en otro celu.

## 2. Arquitectura

No hay framework, no hay paso de build y no hay tests en el repo. Es todo HTML, CSS y JavaScript a mano.

| Archivo | Qué hace |
|---|---|
| `index.html` (~4.900 líneas) | **Toda la app**: un `<style>` y un `<script>` (una IIFE). Estado en variables globales del script (`meals`, `dayMeta`, `goal`, `weighIns`, `frecuentes`). `render()` rearma `#root` entero con template strings; los handlers son `window.algo = function…`. |
| `nutrientes.js` | Catálogo compartido de nutrientes: nombres, unidades y referencias diarias por edad y sexo. |
| `netlify/functions/analyze.js` | Función serverless que llama a la API de Anthropic. **El prompt y el esquema viven acá, nunca en el frontend**: si viajaran desde el cliente, cualquiera usaría el endpoint como API de Claude gratis, pagada por el dueño. Usa *structured outputs* (`output_config.format` con un JSON Schema), así la respuesta siempre es un JSON válido. Usa `fetch` nativo, sin SDK. Tiene perfiles (`deficit`, `nutrientes`, `sugerencias`): el cliente elige uno por nombre y nunca manda prompt. |
| `netlify/functions/datos.js` | La nube: `{accion: "guardar", codigo, datos}` y `{accion: "leer", codigo}` sobre Netlify Blobs. Guarda bajo el SHA-256 del código. |
| `netlify.toml` | `publish = "."`, `functions = "netlify/functions"`, Node 22 (lo pide `@netlify/blobs`). |
| `package.json` | Una sola dependencia, `@netlify/blobs`. Netlify la instala sola. |
| `manifest.json`, `icons/` | La PWA: nombre, ícono y colores. |
| `mama/` | Una segunda app, más simple, solo de nutrientes, para la mamá del dueño. **Tu usuario no la necesita.** |

### Datos

- Viven en el `localStorage` del celu con prefijo `deficit_` (`deficit_meals`, `deficit_dayMeta`, `deficit_goal`, `deficit_weighIns`, `deficit_frecuentes`, `deficit_nube`), a través de un envoltorio `window.storage`.
- Toda escritura pasa por `window.storage.set`, que además programa la subida a la nube a los 3 segundos. Así cualquier dato nuevo viaja solo.
- `goal` lleva la configuración y también lo más nuevo: `goal.gym` (rutinas, sesiones, entrenamiento en curso), `goal.correcciones` (lo que la IA aprendió), `goal.premios`, `goal.inicio` (cómo se ve Hoy). Meter cosas nuevas en `goal` evita tocar la carga, el respaldo y la nube.
- **Forkear el repo no copia los datos del dueño.** Esos datos están en su celu y en el Blobs de *su* sitio de Netlify. El sitio nuevo arranca vacío.

## 3. Cómo se trabajó (el flujo que conviene copiar)

1. Para cada idea, primero un **mockup** (pantallas estáticas) y recién después el código.
2. Se trabaja en una **rama**, nunca directo en `main`.
3. Se abre un **Pull Request**. Netlify crea una **vista previa** del PR, gratis, para probar en el celu.
4. Recién cuando el dueño dice "publicalo", se **mergea a `main`** (squash). Eso dispara el deploy de producción.
5. Cada cambio visible suma una línea en "Novedades" del README y sube `APP_VERSION` (se ve en el pie: "versión 26").

**Por qué así:** en el plan gratis de Netlify (por créditos) cada deploy a producción gasta 15 de 300 créditos por mes, y las vistas previas de PR no gastan. Conviene juntar cambios y publicar pocas veces. Ojo: un commit directo a `main`, aunque solo toque el README, también es un deploy.

**Cómo se probaba:** con Playwright, sirviendo la carpeta con `http-server`, simulando las funciones de Netlify (`page.route("**/.netlify/functions/analyze", …)`) y cargando datos de ejemplo en `localStorage`. Para cosas con tiempo (descansos, cambio de día) se usaba `page.clock`. Así nada pega contra la IA real ni gasta.

## 4. Pasos para tu usuario

### Paso 1 — Copiar el proyecto (fork)
1. Cuenta en GitHub, si no tiene.
2. Abrir https://github.com/cornabalta3-web/deficit-tracker y tocar **Fork**. Queda una copia en su cuenta, que puede cambiar libremente.

### Paso 2 — La clave de la IA
1. Entrar a https://console.anthropic.com, crear cuenta y cargar crédito en **Billing** (con 5 USD sobra para arrancar).
2. **API Keys → Create Key** y copiarla.
3. **No pegarla nunca** en el código, en un chat ni en GitHub. Va solo en Netlify (paso 3).

### Paso 3 — Publicarlo en Netlify, conectado a GitHub
1. Cuenta gratis en https://app.netlify.com.
2. **Add new project → Import an existing project → GitHub**, y elegir su fork.
3. En la configuración de build no hay que tocar nada: el `netlify.toml` ya dice qué publicar y dónde están las funciones. Deploy.
4. **Project configuration → Environment variables → Add**: key `ANTHROPIC_API_KEY`, valor = la clave del paso 2.
5. **Deploys → Trigger deploy**: Netlify toma la variable recién en el próximo deploy.
6. Netlify le da una URL tipo `https://nombre.netlify.app` (el nombre se cambia en la configuración del proyecto).

Conviene conectarlo con GitHub y no usar "arrastrar la carpeta": así cada merge a `main` publica solo y cada PR tiene su vista previa.

No hay que configurar Netlify Blobs: viene con el sitio.

**No definir `APP_SHARED_TOKEN`.** El README lo menciona como protección extra, pero el frontend todavía no manda ese token, así que con la variable puesta la app deja de analizar. Las defensas activas son el prompt en el servidor y el chequeo de origen.

### Paso 4 — En el celu
1. Abrir la URL en Safari (iPhone) o Chrome (Android).
2. Completar la bienvenida: peso, altura, edad, objetivo y fecha.
3. **Compartir → Agregar a pantalla de inicio.**

### Paso 5 — Sacarle lo personal del dueño
Antes de usarla como propia, cambiar esto:
- **`GYM_PRECARGA` en `index.html`**: es la rutina de gimnasio del dueño, con notas personales. Se precarga sola una vez. Hay que vaciarla (`[]`) o reemplazarla por la rutina de tu usuario.
- **`mama/`**: se puede borrar entera, y con ella el perfil `nutrientes` de `analyze.js` si no se usa.
- **Nombre e íconos**: `manifest.json`, `<title>` en `index.html` e `icons/pulso-*.png`.
- **Las secciones "Novedades" del README** son el historial del dueño. Se pueden borrar.

### Paso 6 — Cómo modificarla de ahí en adelante
- **Con Claude Code (recomendado):** abrir el fork en Claude Code (claude.ai/code o la app de escritorio) y pedir cambios en castellano. Claude trabaja en una rama, prueba, abre un PR con vista previa, y se mergea cuando el usuario lo ve bien.
- **A mano desde GitHub:** abrir el archivo, tocar el lápiz, editar y hacer *commit*. Si es en `main`, Netlify publica solo en un minuto.
- **Desde Netlify:** no se edita código. Ahí están las variables (la clave), los deploys (volver a uno anterior si algo se rompe: **Deploys → elegir uno viejo → Publish deploy**) y el uso de créditos.

## 5. Costos aproximados

- **IA:** el modelo es `claude-sonnet-5` (constante `MODEL` en `analyze.js`). Cada análisis de comida sale alrededor de 1 a 3 centavos de dólar; con 4 o 5 por día, unos 2 a 4 USD por mes. Sumar desde "Lo de siempre" no usa la IA. El gasto real se ve en console.anthropic.com → Usage.
- **Netlify:** gratis mientras no pase los 300 créditos por mes (cada publicación a producción gasta 15).

## 6. Trampas en las que ya caímos (para que tu Claude no las repita)

- **Fechas:** nunca `toISOString()` para la fecha del día: devuelve UTC, y en Argentina, pasadas las 21 h, da el día siguiente. Usar `todayISO()` (fecha local).
- **Re-render y foco:** `render()` reemplaza todo `#root`. Lo que se está tipeando se rescata antes (`saveDictationDraft`), y los campos que se escriben en vivo (kilos del gimnasio, buscador) guardan el estado sin redibujar, para no perder el foco.
- **Escapar texto:** todo lo que escribe la persona entra al HTML por template strings. Siempre pasarlo por `esc()`. En los `onclick` usar índices, no textos (un apóstrofo en "McDonald's" rompía el handler).
- **La respuesta de la IA trae bloques de "thinking"** además del texto: hay que buscar el bloque `type: "text"`, no asumir que es el primero. Y revisar `stop_reason` (`refusal`, `max_tokens`) antes de parsear.
- **Fotos:** se achican a 1024 px en el navegador antes de mandarlas. Baja mucho el costo, y de paso convierte los HEIC del iPhone a JPEG, que la API sí acepta.
- **Lo que solo se calcula al abrir la app** (como la felicitación del día) no aparece si el celu retoma la app de memoria al día siguiente. Por eso se recalcula también en `visibilitychange`.
- **Squash merge y la rama:** después de mergear con squash, la rama y `main` tienen el mismo código pero distinto historial, y el próximo PR choca. Se resuelve mergeando `main` en la rama (con `-s ours` cuando el árbol es idéntico, verificándolo antes con `git rev-parse <rama>^{tree}`).
