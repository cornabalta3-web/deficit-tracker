# Déficit Tracker — Despliegue en Netlify

## Qué incluye esta carpeta
- `index.html` — la app de déficit (frontend). No necesita nada externo, salvo la tipografía Outfit de Google Fonts.
- `nutrientes.js` — catálogo de nutrientes y referencias diarias que usan las dos apps. Tiene que viajar junto a `index.html`.
- `mama/` — la versión "Nutrientes": solo calorías, macros, vitaminas y minerales (ver abajo).
- `netlify/functions/analyze.js` — función serverless que llama a la API de Anthropic protegiendo tu clave. La comparten las dos apps.
- `netlify/functions/datos.js` — la nube de la app de déficit: guarda y devuelve tus datos con un código (Netlify Blobs).
- `package.json` — la única dependencia, `@netlify/blobs`. Netlify la instala sola al publicar; no hay paso de build.
- `netlify.toml` — configuración de Netlify.
- `manifest.json` + `icons/` — para que al agregarla a la pantalla de inicio tenga ícono y nombre propios.

## Novedades de la v29 (app de déficit)

- **Análisis más rápido.** El análisis de una comida pide solo calorías, proteína, carbohidratos y grasas (ya no las ~30 vitaminas y minerales) y el modelo razona menos (`effort: "low"`). La pantalla Nutrientes sigue mostrando los macros; los micronutrientes quedan solo para las comidas cargadas antes. La app de mamá no cambia.

## Novedades de la v28 (app de déficit)

- **Gimnasio vuelve a Ejercicio.** En el + → Ejercicio está otra vez "Gimnasio", junto a Caminata, Fútbol y el resto: elegís el tiempo y la intensidad y suma las calorías al gasto.
- **Se sacó la pestaña de rutinas** (series, kilos, entrenamiento en vivo y progreso por ejercicio): no se usaba y complicaba. El + vuelve a tener solo Comida y Ejercicio.

## Novedades de la v27 (app de déficit)

Una versión para que la app sea más simple y que los números cierren.

**Hoy**
- **Anillo doble.** El de adentro es hoy, como siempre: cuánto te queda para comer. El de afuera es la semana: el déficit que llevás contra lo planeado. Si un día te pasaste, ves cómo la semana lo compensa ("Ayer te pasaste 300, pero en la semana vas bien"). Nunca se pone rojo.
- **Lo de todos los días, arriba.** Primero el anillo, después Tus comidas y Macros. "Tu gasto de hoy" y "Tu meta" arrancan cerradas, como una fila.
- **Tu gasto de hoy** dice de dónde sale el número (tu pulsera, o tu base más el ejercicio). La barra y los −/+ quedan en "Ajustar a mano".
- **Sale "Cerrar el día"** y el cartel de días sin registrar. Los días pasados cuentan solos.
- Salen la hora del encabezado, el alfiler y la flechita del anillo, y "Día cheat" del pie de las comidas (sigue en "¿De dónde sale?" y en Historial).

**Números confiables**
- **Un solo "cuánto bajé".** Con dos pesajes o más sale de tu balanza (comparando contra el promedio de los últimos, para que el agua no lo haga saltar); sin pesajes, es un estimado. Es el mismo número en Hoy, en Progreso y en los festejos.
- **La fecha objetivo ya no rompe nada.** El déficit diario tiene un tope de 1.000 kcal, así que tu número nunca queda en 1 kcal. Si la fecha ya pasó, te lo dice y te deja elegir otra.
- **El ajuste sugerido no entra más en bucle.** Necesita 14 días cargados, y "Ahora no" se recuerda.
- **Nutrientes no inventa carencias.** Si casi ninguna comida trae vitaminas, dice "Todavía no hay datos de vitaminas" en vez de "te faltan 24".

**Gimnasio y ejercicio**
- **Las calorías del gimnasio las cuenta tu pulsera.** El entrenamiento queda guardado (rutina, kilos y progreso) pero no suma al gasto. Si querés que sume, se cambia en Ajustes → Gimnasio.
- La duración se corta en la última serie que tildaste (tope 2 h 30), así olvidarte de "Terminar" no inventa horas.
- Si terminás sin tildar, el botón grande guarda las series como hechas. Quitar un ejercicio pide confirmación.
- "Gimnasio" sale de la grilla de Ejercicio, y "Lo de siempre" respeta el número de tu reloj.
- Lo que dictás en Comida ya no toca el gasto del día.

**Barra de abajo, Ajustes y Progreso**
- **La barra ahora es Hoy · Historial · + · Progreso · Ajustes.** Nutrientes se abre desde Progreso, con su flecha para volver. Las ideas de qué comer están al pie de Nutrientes.
- **Ajustes, nuevo y ordenado:** Tu objetivo (peso inicial, meta, fecha, gasto base y proteína), Tu plan (tipo de dieta y tus comidas, que antes estaban en Nutrientes), Gimnasio, Lo que la IA aprendió de vos, Pantalla, Nube y respaldo, y Zona peligrosa. "Peso actual" pasa a llamarse "Peso inicial". Sale "Umbral de superávit" (queda fijo en 300).
- **Progreso, más corto:** Tu semana, Tu meta, Tu peso (con el ajuste sugerido al lado), Gimnasio y el acceso a Nutrientes. Sale "Día por día": Historial ya muestra cada día y deja cargar los vacíos.
- **Historial:** hoy dice "En curso · te quedan N" en vez de pintarse de verde, el día abierto tiene un solo "+ Agregar", y "Borrar todo el día" pregunta antes.
- **Editar tu inicio:** arrastrá para ordenar y apagá lo que no uses. Cada tarjeta recuerda si la dejaste abierta o cerrada.
- Textos más claros: "2.970 kcal de déficit (el plan era 2.229)", "Hoy comé tranquilo: lo que te pases se reparte en los próximos días", "Sin datos de vitaminas", "Una pregunta (opcional)" y "Volver al recomendado".

## Novedades de la v26 (app de déficit)

- **Historial muestra los días que no cargaste.** Aparecen en gris, en su lugar de la lista, con un botón "Cargar" que abre la carga con esa fecha. Van los del último mes, desde tu primer registro.

## Novedades de la v25 (app de déficit)

- **Días vacíos con salida.** En Progreso → Día por día, al tocar un día sin nada cargado ahora aparece "Cargar ese día" (o "Cargar ahora" si es hoy), que abre la carga con esa fecha. En los días con datos, "Sumar algo a ese día".

## Novedades de la v24 (app de déficit)

- **Te dice cuándo subir el peso.** Con la regla de tu rutina: si la vez pasada hiciste todas las series en el tope del rango (por ejemplo 3 × 10 en un 8–10), el entrenamiento arranca con el peso siguiente y las repes al piso del rango, y te lo marca en verde ("⬆ Subí a 24 kg"). Si no llegaste, te dice que mantengas el peso hasta completarlo. Mancuernas suben de a 2 kg; barra, máquina y polea, de a 2,5. Los ejercicios por tiempo, al fallo o sin peso no llevan indicación.
- **Cuánto subiste.** En Progreso, cada ejercicio muestra cuántos kilos subiste desde la primera vez, y desde Gimnasio hay un atajo para verlo.

## Novedades de la v23 (app de déficit)

- **Tu rutina, precargada.** "Full body 3 días — definición" aparece sola en Gimnasio la primera vez que abrís la app: Día A (sentadilla + empuje), Día B (cadera + tirón) y Día C (unilateral + mixto), con sus series × repes y descansos (90–120 s en los grandes, 60 s en los accesorios).
- **Notas en cada ejercicio:** la superserie A1/A2 (el remo no descansa, pasás directo a las elevaciones), empezar con la pierna izquierda en los unilaterales, y el cuidado del isquio izquierdo en hip thrust y curl femoral. Los días A y C recuerdan dejar 48 h antes del fútbol.
- **Te toca:** marca el día que sigue según el último que hiciste (A → B → C → A).
- Se precarga una sola vez: si borrás algún día, no vuelve. Lo podés editar como cualquier rutina.

## Novedades de la v22 (app de déficit)

**Gimnasio**, en el + al lado de Comida y Ejercicio:

- **Tus rutinas.** Armás rutinas con ejercicios de un catálogo (o creás los tuyos), series × repes y descanso, y las ordenás con flechas. Cada una dice cuándo la hiciste por última vez.
- **Entrenando.** Cronómetro, kilos y repes por serie con lo de la vez pasada al lado (y precargado), y un descanso con cuenta regresiva que arranca solo al tildar la serie (con vibración al terminar, donde el celu la soporta). Podés minimizarlo para usar la app y volver con la píldora verde; si recargás o el celu se duerme, el entrenamiento sigue.
- **Al terminar.** Duración, volumen, series, récords nuevos y calorías estimadas (pesas, MET 3,5 a 6 según cuántas series metiste por minuto, con tu peso). Se suman al gasto del día, salvo que tu reloj ya las haya contado.
- **Progreso.** En la pestaña Progreso, cada ejercicio con el gráfico de tu mejor serie, la repetición máxima estimada, el mejor volumen y las últimas veces.

Se guarda en `goal.gym`, así viaja con la nube y con la copia de seguridad.

## Novedades de la v21 (app de déficit)

Tres cambios para que la lectura de calorías sea más precisa:

- **La IA pregunta cuando duda.** Si algo que no se ve en la foto cambia mucho el número (frito o al horno, cuánto aceite o aderezo, el plato entero o la mitad), el resultado trae hasta dos preguntas con botones. Las contestás y tocás "Recalcular con esto", o la guardás así.
- **Gramos opcionales.** Si pesaste la comida, poné los gramos y la IA usa ese peso. Sin balanza, hay un tip para la foto: un tenedor o la mano al lado del plato, sacada un poco de costado.
- **Aprende de tus correcciones.** Si corregís las kcal de una comida que analizó la IA, queda anotado (lo que dijo ella y lo que pusiste vos) y viaja como referencia en los próximos análisis. Se ven y se borran en Ajustes, en "Lo que la IA aprendió de vos". Cambiar la porción (½, 2) no cuenta como corrección.

## Novedades de la v20 (app de déficit)

- **Tu meta, a la vista.** "Tu meta" aparece en Hoy de entrada: kilos bajados, cuánto te falta y el ritmo de los últimos 7 días cerrados. Dice si llegás a tiempo para tu fecha, o cuántos kilos tenés que bajar por semana para llegar.
- **Felicitaciones al abrir el día.** Una pantalla por día, con un toque para seguir, que mira lo que pasó hasta ayer:
  - Si hay un hito de kilos nuevo (1, 2, 3, 5, 10 kg…), te felicita por eso. Los kilos son los de tus pesajes o, si no cargaste pesajes, los estimados con el déficit acumulado (7.700 kcal = 1 kg).
  - Si no hay hito y ayer cumpliste tu número, muestra el déficit de ayer y tu racha.
  - Si no cumpliste, muestra un mensaje neutro, sin festejo ni castigo, con la semana entera.
- Los hitos ya festejados se guardan en `goal.premios`, para no repetirlos.
- Si ya tenías guardada la lista de Editar tu inicio, "Tu meta" vuelve a verse una vez. Si la querés oculta, volvé a ocultarla desde ahí.

## Novedades de la v19 (app de déficit): Pulso

Cambió la identidad: un anillo alrededor de tu número, claro de día y oscuro de noche. El color quiere decir lo mismo en toda la app: verde vas bien, amarillo te pasaste de tu número pero seguís en déficit, rojo comiste más de lo que gastaste, celeste te falta.

- **Tu número en el centro.** El anillo se agranda cuando sube tu gasto. "¿De dónde sale?" muestra la cuenta: gastás − déficit = tu número.
- **Tu gasto de hoy.** Una barra que arranca en tu gasto base y sube con cada ejercicio. Si tu reloj dice otro total, la arrastrás hasta ese número o tocás el número y lo escribís. La diferencia queda como "a mano". Los días pasados se corrigen desde Progreso, sin entrar a Historial.
- **El + con dos pestañas.** Comida: texto, dictado, foto, la comida (desayuno, almuerzo, merienda, cena) y lo de siempre. Ejercicio: lo de siempre, o actividad, minutos e intensidad, con las kcal estimadas según tu peso. Si ya marcaste tu gasto a mano, la app pregunta si tu reloj ya contó ese ejercicio, para no sumarlo dos veces.
- **Tus comidas en línea de tiempo.** Cada comida tiene su anillito y una etiqueta corta ("Mucho sodio", "Buen calcio"). Las que faltan van punteadas, con lo que te queda para ellas.
- **Tus nutrientes.** La sección nueva reemplaza a Dieta en la barra: el promedio de 7 días, 30 días o todo, con lo que te falta, lo que te sobra y el plan de dieta (lo que antes era Dieta).
- **Tu inicio a tu gusto.** Cada parte de Hoy se abre y se cierra con su flecha. En "Editar tu inicio" elegís el orden, ocultás lo que no usás y decidís cómo arranca cada parte: fija abierta, fija cerrada o como la dejaste.
- **Tema según la hora.** Claro de 7 a 20 y oscuro el resto. En Ajustes se puede fijar uno.
- **Logo nuevo** en la app de déficit (el anillo). La app de la mamá conserva el suyo.

Lo que no cambió: el servidor (`analyze.js`, `datos.js`), la nube con código y los datos guardados. Los datos de antes siguen funcionando; lo nuevo se guarda dentro de cada día (`ejercicios`, `ajusteGasto`) y dentro de Ajustes (`tema`, `inicio`, `ejercicios`).

**Sobre las estimaciones de ejercicio:** las kcal salen de METs (cuánto más que en reposo gasta cada actividad) multiplicados por tu peso y el tiempo. Los de caminata a 3,5 mph, fútbol recreativo y bici recreativa salen del Compendio de Actividades Físicas; los demás son estimaciones a revisar. Las cifras de ejercicio son orientativas: si tu reloj tiene un número, usalo escribiéndolo en "¿Tu reloj dice otro número?".

## Novedades de la v18 (app de déficit)

- **Resumen de la semana en tres estados.** Cada día se mide contra su propio límite: lo que gastaste ese día (basal más el ejercicio cargado, o el total de una app) menos la meta de déficit.
  - Verde: cumpliste la meta.
  - Amarillo: quedaste en déficit pero no llegaste a la meta.
  - Rojo con ▲: comiste más de lo que gastaste. Es el único "te pasaste".
  - Cada barra tiene su marca de límite, y el título cuenta las dos cosas ("4 de 5 días en déficit · 3 cumpliendo la meta").
  - Si un día en amarillo o rojo tiene solo el basal, al tocarlo te recuerda cargar el ejercicio en Historial → Editar gasto del día.
- **Tus comidas** (en Dieta): elegís qué comidas hacés. Sin desayuno = ayuno hasta el mediodía, y las sugerencias no proponen nada antes del almuerzo.
  - La app cuenta cuántas ya cargaste hoy; dos cargas a menos de 45 minutos son la misma comida.
  - Sugiere solo las que faltan: con almuerzo, merienda y cena, si ya comiste dos, te propone la cena con lo que te queda del día.
  - Si la cuenta no coincide, tocás "Te falta" y lo corregís para ese día.

## Novedades de la v17 (app de déficit)

- **Dieta** (en la barra de abajo): elegís el tipo de dieta (equilibrada, alta en proteína, baja en carbohidratos, mediterránea o vegetariana). La proteína es siempre tu meta de Ajustes; la dieta reparte el resto de las calorías del día entre carbohidratos y grasas. Muestra **cómo viene el día** (kcal libres y las tres barras contra su meta) y, con **Sugerime**, propone qué comer en lo que queda del día según la hora. Cada opción tiene **Lo comí** (se suma sin otro análisis) y **Otra opción** (cambia solo esa).
- **Lo de siempre**: en la hoja de carga aparecen las comidas que marcaste con ★ (abriendo una comida) y las que cargaste 3 veces o más con el mismo texto. Un toque y se suman, sin gastar análisis.
- **Porciones**: al abrir una comida, ½ / 1 / 1½ / 2 recalcula calorías, macros y nutrientes. Volver a 1 deja el original exacto; si la editás a mano, manda lo que escribiste.
- **Resumen de la semana** arriba de Progreso, que ahora está en la barra: los últimos 7 días contra el límite, cuántos quedaron adentro (sin contar los cheat ni hoy), promedio, proteína y déficit de la semana. Tocando una barra ves los números de ese día.
- **Guardado en la nube** (Ajustes): ver la sección siguiente.

### La nube: cómo funciona y qué tener en cuenta

- No hay cuenta ni contraseña. Cada celular arma un **código al azar** (tres grupos de 4, como `7Q4M-92KD-H3TP`) y sube todo (comidas, días, objetivo, pesajes y Lo de siempre) unos segundos después de cada cambio. Sin señal, reintenta solo cuando vuelve.
- En un celular nuevo: en la bienvenida, "¿Ya la usabas en otro celular?" (o después, en Ajustes → "¿Celular nuevo?") → pegás el código → te muestra qué encontró y recién al confirmar reemplaza lo que hay. Desde ahí ese celular guarda con el mismo código.
- **Quien tenga el código ve tus datos.** Es a propósito, para no tener que manejar cuentas. No lo compartas.
- Se guarda en Netlify Blobs, que viene con el sitio: no hay que configurar nada. El servidor guarda bajo el hash del código, así que ni mirando el almacén aparecen los códigos. Las vistas previas de los PR usan el mismo almacén que el sitio publicado.
- "Borrar todo" no borra la copia de la nube: te muestra el código viejo por si te arrepentís, y al volver a empezar se arma uno nuevo.
- La app de mamá (`/mama/`) no usa la nube.

## Versión "Nutrientes" (para mamá)

Vive en `mama/` y se publica sola con el resto: queda en `https://tu-sitio.netlify.app/mama/`. Usa la misma función y la misma clave, así que no hay que configurar nada más.

- No hay objetivo de peso, déficit ni rachas: cada comida (por foto o dictado) muestra las calorías, de dónde vienen (proteínas, carbohidratos y grasas), y el detalle dividido en **Macronutrientes** (azul) y **Micronutrientes** (verde: 13 vitaminas y 10 minerales), como desplegables que se abren y se cierran.
- Las barras comparan contra lo recomendado por día para su edad y sexo. Son las ingestas de referencia de las Academias Nacionales de EE.UU.
- **Mis datos** (botón arriba a la derecha): peso, altura, cuánto se mueve, su salud y lo que le dijo el médico. Con eso:
  - calcula las calorías que necesita por día (Mifflin-St Jeor por el factor de actividad);
  - calcula la proteína por kilo (0,8 g/kg, 1 g/kg desde los 65);
  - baja el máximo de sodio a 1.500 mg si tiene presión alta;
  - marca "para vos" los nutrientes que importan según su salud;
  - arma en Hoy la tarjeta **Para vos**, con el número de hoy de cada uno, el consejo de actividad de la OMS si se mueve poco y la indicación del médico.
- Pensada para alguien a quien le cuesta el celular: botones grandes con texto, "Volver" visible en cada pantalla, la carga de una comida a pantalla completa (no se cierra por tocar afuera), y el botón de atrás del teléfono vuelve a Hoy en vez de cerrar la app.
- El Historial tiene el promedio de la última semana, que es como conviene mirar vitaminas y minerales, y permite agregar comidas a un día pasado.
- Arranca en modo claro y con letra más grande, y la versión se ve abajo de cada pantalla. Guarda en el celular con otro prefijo (`nutri_`), así que puede convivir con la app de déficit en el mismo teléfono.
- Para el iPhone: abrir `/mama/` en Safari → compartir → "Agregar a pantalla de inicio". Aparece como "Nutrientes".

Biotina, yodo, cromo y molibdeno quedaron afuera a propósito: las tablas de composición casi no los informan, así que cualquier número sería inventado.

## Paso 1 — Conseguir tu clave de API de Anthropic
1. Andá a https://console.anthropic.com
2. Creá una cuenta (o iniciá sesión) y cargá una tarjeta / créditos de facturación.
3. Andá a **Settings > API Keys** y creá una nueva clave.
4. Copiala — la vas a necesitar en el Paso 3. **No la compartas ni la pegues en el código del frontend.**

## Paso 2 — Subir el proyecto a Netlify
Opción más simple (sin usar Git):
1. Andá a https://app.netlify.com y creá una cuenta gratis.
2. En el dashboard, buscá la opción de arrastrar y soltar una carpeta ("Deploy manually" / arrastrar carpeta al área indicada).
3. Arrastrá esta carpeta completa, con todos los archivos y las subcarpetas `netlify/functions` e `icons`.
4. Netlify te va a dar una URL tipo `https://algo-random.netlify.app`.

## Paso 3 — Configurar tu clave de forma segura
1. En el dashboard de Netlify, entrá al sitio que acabás de crear.
2. Andá a **Site configuration > Environment variables**.
3. Agregá una variable nueva:
   - Key: `ANTHROPIC_API_KEY`
   - Value: (pegá la clave que copiaste en el Paso 1)
4. Guardá, y volvé a desplegar el sitio (Netlify suele pedir un "redeploy" para que la variable tome efecto — hay un botón "Trigger deploy").

### Cambiar la clave más adelante

Las dos apps (la de déficit y `/mama/`) usan la misma clave, así que se cambia en un solo lugar:

1. En console.anthropic.com, con la cuenta que vas a usar: cargá crédito en **Billing** y creá la clave en **API Keys → Create Key**. Si usás workspaces, creala dentro del workspace del proyecto: una clave no se puede mover de workspace.
2. En Netlify: **Project configuration → Environment variables → `ANTHROPIC_API_KEY` → Edit**, pegá la nueva y guardá.
3. **Deploys → Trigger deploy → Deploy project**. Sin este paso la función sigue usando la clave vieja: Netlify toma las variables recién en el próximo deploy. Cualquier commit a `main` también dispara uno.
4. Probá un análisis. "Clave rechazada" = la copiaste mal; "sin crédito" = falta saldo en esa cuenta.
5. Cuando la nueva ande, borrá la vieja en la consola.

## Paso 4 — Cerrar el endpoint (importante)

La función `analyze` está publicada en internet. Sin protección, cualquiera que descubra tu URL puede usarla como una API de Claude gratis **facturada a tu tarjeta**.

Ya viene con dos defensas activas por diseño:

- **El prompt vive en el servidor.** El frontend solo manda el dictado y la foto, así que nadie puede reutilizar tu endpoint para otra cosa.
- **Chequeo de origen.** Netlify define `URL` sola, y la función rechaza pedidos que vengan de otro dominio.

Para cerrarlo del todo, agregá una variable de entorno más:

- Key: `APP_SHARED_TOKEN`
- Value: cualquier texto largo y aleatorio que inventes

Si la definís, la función va a exigir ese token en cada pedido. Tené en cuenta que **el frontend también tiene que mandarlo**, así que si la activás hay que agregar el header `x-app-token` en la llamada de `index.html`. Sin esa variable la app funciona igual, apoyada en las dos defensas anteriores.

## Paso 5 — Agregarlo a tu iPhone
1. Abrí la URL de Netlify en Safari.
2. Confirmá que carga bien (deberías ver la pantalla de "Contame sobre vos").
3. Ícono de compartir → "Agregar a pantalla de inicio".
4. Ahora tiene ícono y nombre propios ("Déficit"), y abre en pantalla completa sin la barra de Safari.

## Nota sobre costos

La app usa **`claude-sonnet-5`**: USD 2 por millón de tokens de entrada y USD 10 por millón de salida. El modelo razona antes de contestar (thinking adaptativo), y ese razonamiento se cobra como salida, así que la salida es la mayor parte del costo.

Estimación (no medición; el número real está en console.anthropic.com → Usage):

| Qué | Costo aproximado |
|---|---|
| Analizar una comida (dictado o foto, con nutrientes) | USD 0,01 a 0,03 |
| Pedir sugerencias en Dieta (o "Otra opción") | USD 0,01 a 0,02 |
| Sumar desde Lo de siempre, "Lo comí", porciones, la nube | gratis (no llaman a la API) |

Con ~4 análisis y 1 o 2 pedidos de sugerencias por día da **USD 2,5 a 4 por mes**. Cada comida que sumás desde Lo de siempre en vez de dictarla es un análisis menos.

**Netlify.** En los planes por créditos, el gratis trae 300 créditos por mes y cada deploy a producción (cada merge a `main`) gasta 15; las vistas previas de los PR no gastan. Las funciones y la nube de esta app son poco tráfico. Si los créditos se acaban, Netlify pausa el sitio hasta el mes siguiente, así que conviene juntar cambios y publicar menos veces. Las cuentas viejas pueden seguir en el plan anterior, con otros límites: fijate cuál tenés en Billing / Usage.

Las fotos se redimensionan a 1024px en el navegador antes de mandarlas: para estimar un plato no se pierde nada útil y es lo que más baja el costo por análisis (una foto de iPhone sin tocar cuesta más del doble en tokens de entrada).

La estimación ya cuenta los ~30 nutrientes de detalle (vitaminas, minerales, tipos de grasa) que devuelve cada análisis desde la v15.

Si alguna vez querés máxima precisión en las estimaciones por foto, cambiá `MODEL` en `netlify/functions/analyze.js` a `claude-opus-5-5` (USD 4 / USD 20 por millón): cuesta más o menos el doble.

## Nota sobre los datos

La app trabaja con `localStorage` del navegador y, desde la v17, sube una copia a la nube con tu código (ver arriba): si cambiás de celular o se borran los datos de Safari, los recuperás con el código. El respaldo en archivo ("Descargar respaldo") sigue estando, ahora con Lo de siempre incluido.

La app de mamá guarda solo en su celular.
