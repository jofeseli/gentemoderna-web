# Gente Moderna — Web

Sitio estático de Gente Moderna: newsletter editorial sobre dinero, decisiones, Bitcoin, IA y libertad personal.

## Estructura de archivos

```
gentemoderna-web/
├── index.html        Página principal (Home)
├── sobre-mi.html     Página personal
├── pala.html         Historia del desierto + metáfora de la pala
├── cartas.html       Página de suscripción (sin enlace en nav, existe como landing)
├── legal.html        Política de privacidad y aviso legal
├── styles.css        Estilos globales (tokens, componentes, responsive)
├── script.js         Dark mode + integración Systeme.io + banner no-cookies
└── assets/
    ├── logo-negro.png
    ├── logo-blanco.png
    └── hombre-pala.jpg   ← PENDIENTE: copiar manualmente
```

## Navegación activa

Tres pestañas: **Home** (logo) | **Sobre mí** | **Pala**

Tela de araña: Home → Sobre mí ("¿Quién escribe esto? →") → Pala ("¿ya, pero quién eres tú? →") → formulario email

## Stack

HTML estático + CSS vanilla + JS mínimo. Sin frameworks, sin build step. Desplegable en cualquier hosting estático (Netlify, Vercel, GitHub Pages).

## Sistema de diseño

Tokens definidos en `:root` dentro de `styles.css`:

- `--bg`, `--text`, `--muted`, `--soft`, `--line` — superficies y texto
- `--accent`, `--accent-light`, `--accent-ink` — color de énfasis (magenta #c501e2 en claro, magenta suave #e08af0 en oscuro; ver DESIGN.md)
- `--field` — fondo de inputs
- `--sans`, `--serif` — familias tipográficas
- `--max` (700px), `--wide` (960px) — anchos de columna

## Dark mode

Aplicado vía `data-theme` en `<html>`. El script en `<head>` lo inicializa antes del primer paint para evitar flash. Preferencia guardada en `localStorage` bajo la clave `gm-theme`.

## Formulario de suscripción

Usa `data-letters-form` + `data-systeme-endpoint` para integrarse con Systeme.io. Mientras el endpoint no esté configurado, el formulario apunta a `https://www.gentemoderna.com`. El método es POST. Ver `script.js` para la lógica.

## Despliegue

- Repositorio: https://github.com/jofeseli/gentemoderna-web (rama `main`)
- Hosting: Vercel — conectado al repo, despliega automáticamente en cada push
- URL provisional: `gentemoderna-web.vercel.app` (dominio propio pendiente)
- DNS: **no tocados todavía** — el dominio `gentemoderna.com` sigue apuntando al sistema actual

## Sesión 2026-06-03

- Corregidos bugs técnicos: flash de tema, method GET→POST en form, inline style, nota de desarrollo eliminada
- Rediseño CSS: grid de pilares con bordes compartidos, lista de escritos editorial con categoría fija, transiciones, tokens consolidados, breakpoint móvil ajustado a 640px
- Documentación creada: CLAUDE.md, TODO.md, LOG.md
- Repositorio GitHub creado: github.com/jofeseli/gentemoderna-web
- Desplegado en Vercel — pipeline automático desde GitHub activo

## Sesión 2026-06-04

- Reescritura completa del copy en index.html, cartas.html, escritos.html y sobre-mi.html
- Voz más segura, directa y con humor seco puntual — sin sarcasmo, sin disculparse por existir
- Corregidos bugs restantes en cartas.html: method GET→POST, nota de dev eliminada, enlace de privacidad apunta a legal.html local
- Subida de cambios a GitHub vía API (workaround por conflicto de locks de git en sandbox)

## Sesión 2026-06-08

- Investigación integración formulario Systeme.io
- Confirmado: Systeme.io usa doble opt-in, gestiona el formulario por JS (no hay endpoint HTML estático)
- sa del formulario identificado: sa01933177488b6f2031679d2041bd54a2be659078
- Decisión: integrar vía API de Systeme.io + Vercel Function (no iframe)
- Pendiente: obtener API Key de Systeme.io para completar la integración

## Sesión 2026-06-10

- Checkbox de privacidad arreglado: separado label/input con for+id, corregido `appearance:none` en CSS que impedía marcar el checkbox
- Vercel Function `/api/subscribe.js` creada y desplegada
- API Key de Systeme.io configurada como variable de entorno en Vercel (`SYSTEME_API_KEY`)
- Copy pilar Claridad actualizado: "grupo de WhatsApp de los padres"
- Función corregida a CommonJS (`module.exports`) — el formulario sigue dando error al enviar, pendiente depurar con logs de Vercel

## Sesión 2026-06-11

- Formulario funcionando: causa del error era que Systeme.io devuelve 422 para emails ya registrados — corregido tratándolo como éxito
- Embed de Systeme.io probado y descartado: iframe con estilos propios, branding ajeno, visualmente inaceptable
- Decisión: single opt-in con checkbox — válido bajo RGPD, funciona hoy
- Tag `Suscriptor-home` (ID: 1157284) asignado automáticamente en cada suscripción vía `POST /api/contacts/{id}/tags` con `{ tagId: 1157284 }`
- Mensaje de éxito actualizado: "Hecho. Ya recibirás las próximas cartas."
- `sobre-mi.html` reescrito: máximo aire, frases como párrafos individuales, clase `.gap` para respiros extra
- Añadido `.section p + p { margin-top: 1.1em }` y `.gap { margin-top: 2.8em }` a styles.css
- Quote actualizada: "No quiero una vida diferente. Quiero afinar la que ya tengo."

## Sesión 2026-06-12

- Leída Masterclass "Tela de araña" (Isra Bravo, 14 páginas) — principios aplicados a la web
- `index.html` reescrito: formulario en el hero, sección burla del mercado, sección autoridad por experiencia, h1 definitivo, lede sin "sin recetas ni gurús"
- H1 definitivo: "Todo el mundo tiene un método. Pero, ¿tienen criterio?"
- Lede: "Para quien ya tiene suficiente información y todavía no tiene claro qué hacer con ella."
- `sobre-mi.html` reescrito: apertura con historia del desierto (Melilla→Sáhara, coches encallados, hombre con pala), metáfora de la pala como autoridad, cero credentials profesionales
- `<img class="prose-img" src="assets/hombre-pala.jpg">` añadida al final de la historia — **pendiente: copiar el archivo a assets/**
- CSS `.prose-img`: grayscale(60%), opacity 0.88, editorial treatment
- `cartas.html` y `escritos.html`: lede y secciones mejoradas, formulario en escritos
- `legal.html` reescrito con datos reales (José Félix Martínez Moratinos, NIF, dirección, email, tel)
- Banner no-cookies en `script.js` + estilos en `styles.css`
- Prohibiciones de copy confirmadas: NUNCA "no soy un gurú", "no vendo humo", "sin recetas ni gurús"
- Lead magnet audio: buena idea, pendiente de grabar. No añadir promesa sin contenido real.
- Todos los cambios subidos a GitHub vía API REST

## Sesión 2026-06-13 (primera parte)

- `escritos.html` eliminada de la navegación — página huérfana, sin enlaces activos
- Creada `pala.html`: historia completa del desierto (Melilla→Sáhara, hombre con pala) + "por qué te cuento esto" + formulario. Esta es la historia que antes abría sobre-mi.html
- `sobre-mi.html` reescrito: abre con "Soy Jof." + teaser "¿No te convence? Normal. Acabamos de conocernos. / ¿ya, pero quién eres tú? →" enlazando a pala.html. Sección de historia del desierto eliminada de aquí
- Sección "Últimos escritos" eliminada de `index.html` (tenía placeholders sin contenido real)
- Link "O leer los escritos primero →" en hero cambiado a "¿Quién escribe esto? →" apuntando a sobre-mi.html
- Nav unificado en todas las páginas: Sobre mí | Pala | toggle tema
- Footers actualizados: sin referencias a escritos ni cartas
- Estructura final: 3 pestañas activas — Home (logo) | Sobre mí | Pala
- Tela de araña completa: Home → Sobre mí → Pala → email

## Sesión 2026-06-13 (segunda parte — reescritura home completa)

### Estructura final de `index.html`

**Fase 1 (siempre visible):**
- Eyebrow: "Claridad, dinero, decisiones, libertad" (4 pilares — NUNCA quitar ninguno)
- H1: "Las personas que disfrutan de cada instante de su vida, ¿cómo lo hacen?"
- "Reciben mis cartas los miércoles y los domingos."
- "Es coña."
- "Pero igual cuela..."
- Formulario (cajetilla primera)
- "Te aseguro que a esas personas no las ves enganchadas 24/7 al p*to móvil. Más bien, se sientan contigo y te miran a los ojos."
- "Tampoco revisan la cuenta bancaria cada cinco minutos."
- "Ni tampoco están pensando a qué bar ir para ahorrarse 1,50€ la caña."
- "Son personas que han cultivado su propio criterio."
- "Haciéndose una única pregunta."
- **Botón `<details>/<summary>`: "¿Cómo puedo mejorar lo que ya tengo?"** → despliega la fase 2

**Fase 2 (oculta, se despliega al hacer clic en el botón):**
- Sección "burlarse del mercado": jungla digital desde 2019, Jim Carrey quote (.quote), cursos de parque de bolas, 2.000€
- Sección "autoridad": mi método solo me vale a mí, mi hija de tres años, mi propia vida, mi cuerpo
- Cajetilla final: testimonios con guiones (sin cursiva) + frase puente "Si no te convencen los amigos que he sobornado..." + 3 balas + contraste "permiso de rodillas" + micro + formulario + "¿Quién escribe esto? →"

### CSS añadido en `styles.css`
- `.collapsible` / `.collapsible-body` — para el toggle de ¿Cómo? (quedó en CSS aunque el elemento se eliminó del HTML; no rompe nada)
- `.phase-toggle` / `.phase-btn` — botón negro tipo `.button` que actúa como `<summary>` del `<details>` de fase 2

### Copy prohibido (permanente)
- NUNCA: "no soy un gurú", "no vendo humo", "sin recetas ni gurús"
- NUNCA: "sin ruido" como CTA o descriptor
- NUNCA quitar uno de los 4 pilares del eyebrow sin instrucción explícita

### Jim Carrey quote
Texto exacto usado: "Ojalá todos pudieran ser ricos y famosos para darse cuenta de que eso no es la respuesta."
Estilo: clase `.quote` (borde izquierdo accent, sin cursiva)

## Sesión 2026-06-16

### Cambios realizados

- `sobre-mi.html` reescrito completamente:
  - Eyebrow: "Sobre mí raro." / H1: "Banana Men." / lede: "No hables demasiado de ti."
  - Estructura: estoico + diálogo con el padre → historia Sri Lanka → foto Banana Men → 3 clases sociales → formulario
  - Nav y footer actualizados: "Sobre mí" → "Banana" en todas las páginas
  - Foto: `assets/banana-men.jpg` (convertida de Banana_men.tif subida por el usuario)
  - Link final: "ya, pero cuéntame otra historia o algo, ¿no? →" → pala.html
- `pala.html` reescrito con copy nuevo:
  - H1: "Otro hombre." / lede: "Esta vez con una pala en lugar de una banana." + segunda lede sobre por qué existen las cartas
  - Copy más aireado: ¡Noooo!, "empanzao", "Yo cavo. Tú aceleras. Y vas viendo."
- `styles.css`: `.prose-img` limitada a `max-width: 420px` en desktop
- Nav global: "Sobre mí" → "Banana" (href sigue apuntando a sobre-mi.html)

### Estado del proyecto al cierre de sesión

**La web está prácticamente terminada.** Copy pulido en todas las páginas, tela de araña funcionando, formulario operativo con Systeme.io, deploy automático en Vercel.

## Sesión 2026-06-17

### Cambios realizados

- `legal.html` reescrito: más claro y directo, 4 secciones (Cookies · Qué dato tengo de ti · Qué puedes pedirme · Quién está detrás). Sin jerga RGPD innecesaria, mismo cumplimiento legal.
- `sobre-mi.html`: copy final pulido — eyebrow "Sobre mí raro.", h1 "Banana Men.", múltiples ajustes de detalle (clases sociales, "eres libre", "Ojo con esto." como h2, pregunta final corregida)
- `pala.html`: h1 → "Otro hombre." / lede → "Esta vez con una pala en lugar de una banana."
- **DNS migrado en Raíola (cPanel):**
  - Registro A `gentemoderna.com` → `76.76.21.21` (Vercel)
  - CNAME `www.gentemoderna.com` → `cname.vercel-dns.com`
  - Registros MX y email intactos
- Email de bienvenida en Systeme.io: ya estaba configurado — tag `Suscriptor-home` dispara el envío automáticamente. **La web está operativa.**

### Estado al cierre

**La web está lanzada.** DNS apuntando a Vercel, propagación en curso (15-30 min). Cuando `gentemoderna.com` cargue la web nueva, el proyecto está completo. Vercel emite el SSL automáticamente al detectar el DNS.

## Sesión 2026-06-18

### Cambios realizados

- **DNS resuelto:** el dominio usaba nameservers de Cloudflare (no Raíola). Los cambios en Raíola no tenían efecto. Solucionado con "Auto configure" en Vercel → Cloudflare actualizó los registros automáticamente.
- **`gentemoderna.com` movido al proyecto correcto:** estaba asociado al proyecto "home" en Vercel, no a `gentemoderna-web`. Corregido desde Settings → Domains.
- **Open Graph tags** añadidas en las 4 páginas: `index.html`, `sobre-mi.html`, `pala.html`, `legal.html` — `og:title`, `og:description`, `og:url`, `og:image` + equivalentes Twitter Card.
- **`sitemap.xml`** creado con las 4 URLs del sitio.
- **`robots.txt`** creado apuntando al sitemap.
- **`legal.html`** reescrito: 4 secciones claras, sin jerga RGPD innecesaria.

### Estado al cierre

**El proyecto está terminado.** Web live en `gentemoderna.com`, formulario operativo, email de bienvenida automático, DNS correcto, SEO básico completo.

## Sesión 2026-06-30

### Cambios realizados

- **Honeypot antispam** — Campo oculto `name="website"` añadido a todos los formularios (index, sobre-mi, pala, cartas). La función `api/subscribe.js` rechaza silenciosamente cualquier envío que lo rellene. Soluciona la entrada masiva de bots detectada.
- **Systeme.io DNS** — Descartado. Los CNAME que pide Systeme.io son para usar `www.gentemoderna.com` como landing page en su plataforma, lo cual rompería la web. Los emails funcionan correctamente sin esa configuración. No hay que tocar nada.

### Estado al cierre

Web operativa en `gentemoderna.com`. Formulario con protección antispam activa. Emails funcionando.

## Sesión 2026-07-07

### Cambios realizados

- **Timestamp anti-bot** — Campo `<input type="hidden" name="ts">` añadido a todos los formularios. `script.js` lo rellena con `Date.now()` al cargar. `subscribe.js` rechaza envíos con menos de 3 segundos de antigüedad.
- **Cloudflare Turnstile** — Integración completa anti-bot criptográfica:
  - Widget invisible (`cf-turnstile`, modo Managed) añadido en los 6 formularios
  - Site Key: `0x4AAAAAADxPsR2mXrzimtHQ`
  - Secret Key guardada en Vercel como `TURNSTILE_SECRET_KEY`
  - `subscribe.js` verifica el token contra la API de Cloudflare antes de procesar cualquier suscripción — rechazo silencioso si falta o es inválido
  - Script Turnstile añadido al `<head>` de las 4 páginas con formulario

### Por qué funciona
Los bots atacaban directamente al endpoint `/api/subscribe` sin pasar por el HTML. Turnstile exige un token criptográfico que solo genera Cloudflare para navegadores reales — los bots no pueden fabricarlo.

### Estado al cierre

**Bots bloqueados definitivamente.** Web operativa en `gentemoderna.com`, formulario con protección Turnstile activa.

## Sesión 2026-09-14 — Apagón de dos meses en las suscripciones

### Qué había pasado

Desde el **7 de julio hasta el 14 de septiembre no entró ni una sola suscripción**. La causa: la **clave de API de Systeme.io caducó**. El log de Vercel lo decía literal: `Systeme.io error: "API Key has expired."` → 500 → el visitante veía "Algo ha fallado".

### Resuelto

- **Clave nueva de Systeme.io** generada (sin caducidad, decisión deliberada: con caducidad y sin alertas, la avería está programada). Actualizada en la variable `systemeapykey` de Vercel + redeploy.
- **Verificado de punta a punta**: alta real desde el formulario → contacto creado en Systeme.io a las 10:52:11 con tag `Suscriptor-home` → email de bienvenida recibido.

### La avalancha de bots: era list-bombing, no spam corriente

Análisis de los 100 contactos por ventana temporal:

| Periodo | Altas | Patrón |
|---|---|---|
| abr 2025 – 22 jun 2026 | 23 | Orgánico, 1–2/día, dominios españoles (`.es`, `ugr.es`) |
| **29 jun – 6 jul 2026** | **77** | **Ataque**, pico de 22 en un día, dominios US |
| 7 jul – 13 sep 2026 | 0 | Turnstile activo + clave caducada |

**77 de 100 contactos eran del ataque.** Y no eran emails falsos: había direcciones reales de personas reales (`susan.casola@ralphlauren.com`, `rtomlin@cityofsacramento.org`, `dstott@ohio.edu`, `vineet.thuvara@fluke.com`). Fue **list-bombing**: un bot metió correos robados en el formulario. Esa gente recibió un email de bienvenida en español que no pidió — riesgo de quejas de spam contra el dominio.

Lista completa y revisable en `limpieza-contactos.md`. Único posible falso positivo dentro de la ventana: `roys18martinez@hotmail.com`.

No se pudo etiquetar para borrado en bloque: **el plan gratuito de Systeme.io solo permite 1 etiqueta**. Hay que borrarlos filtrando por fecha en la UI.

### Turnstile: diagnóstico corregido

Durante la sesión se concluyó por error que el widget fallaba por un hostname mal configurado (`gentemoderna.com` sin `www`). **Era falso.** El test decisivo, con las claves oficiales de Cloudflare en la misma página:

| Clave | Comportamiento | Resultado |
|---|---|---|
| `1x...AA` | Pasa sin desafío real | Token OK |
| `2x...AB` | Bloquea siempre | Error 600010 |
| `3x...FF` | Fuerza desafío interactivo | Silencio |
| La real | Desafío real | Silencio |

`3x...FF` es oficial y no tiene restricción de dominio. Que también diera silencio demuestra que **el navegador de pruebas no puede renderizar desafíos reales de Turnstile**. El silencio era del entorno, no de la configuración. Turnstile funciona bien para visitantes reales.

**Lección: no diagnosticar desde el navegador sandbox sin un control.** Se añadió `www.gentemoderna.com` al widget igualmente (no sobra).

Corolario: el POST directo sin token que devolvía `{ok:true}` sin crear contacto **no era un fallo** — es la protección anti-bot funcionando contra un script. Se interpretó como avería.

### Fallo del éxito falso — CORREGIDO Y DESPLEGADO

Si Turnstile no generaba token por causas legítimas (adblocker, mala conexión), `subscribe.js` devolvía `{ok:true}` y el visitante veía *"Hecho. Ya recibirás las próximas cartas."* **sin haberse suscrito**. Éxito falso silencioso.

Corregido en `api/subscribe.js` + `script.js` (commits `a74c132` y `f15eb64`, desplegado en `dpl_7pzqBozg`):
- Token ausente o inválido → **400 con mensaje visible**, nunca `ok:true`
- Si Cloudflare está caído (excepción de red) → no bloquea al usuario, sigue con las otras capas
- El frontend muestra el error real del servidor y resetea el widget (los tokens Turnstile son de un solo uso)
- El honeypot **sigue rechazando en silencio** con `{ok:true}`: a un bot detectado no se le informa

Verificado en producción:

| Prueba | Resultado |
|---|---|
| POST sin token Turnstile | 400 + mensaje visible |
| POST con honeypot relleno | 200 `{ok:true}` silencioso |
| Las 5 páginas | 200 |

### Otros arreglos

- **`.gitignore` creado.** No existía y el repo es **público**. `clavesCF.md` (con la clave secreta de Turnstile) estaba sin proteger — verificado que NO llegó a subirse (404 en GitHub), pero un `git add .` la habría expuesto.
- **Chequeo semanal automático** configurado: revisa cada lunes los logs de Vercel en busca de 5xx en `/api/subscribe` y avisa. Es lo que habría detectado este apagón en una semana en vez de en dos meses.

## Sesión 2026-10-14 — Medición de tráfico y altas

- **Vercel Web Analytics activado** (plan Hobby: 50.000 eventos/mes, 30 días de historial, sin eventos personalizados).
- Script `<script defer src="/_vercel/insights/script.js">` en el `<head>` de las 6 páginas; cola `window.va` definida al inicio de `script.js`. Verificado en producción: script 200 y `POST /_vercel/insights/view` 200.
- **Cada alta cuenta como visita virtual** a `/alta/<página>/<origen>` (ej. `/alta/pala/instagram`, `/alta/home/directo`), lanzada en `script.js` solo cuando `/api/subscribe` responde ok. En el panel: filtrar páginas por `/alta` → altas por página y canal. Conversión = visitas a `/alta/*` ÷ visitantes.
- La cifra fiable de altas sigue siendo Systeme.io (tag `Suscriptor-home`); Analytics puede no contar a quien bloquea scripts.
- **`api/stats.js`**: `GET /api/stats?since=AAAA-MM-DD&until=AAAA-MM-DD` cuenta altas en Systeme.io por rango (solo números, nunca emails). Sin parámetros = última semana completa.
- **Panel semanal** (artifact Dashboard "Tráfico y altas — Gente Moderna", https://claude.ai/artifact/EYGcAe9PwD6ZvzdXPk6qjb) + tarea programada los lunes 9:10 (Madrid) que añade la semana anterior. Altas rellenadas desde el 31/08/2026.
- Ojo: la API de consulta de Web Analytics de Vercel devuelve "Web Analytics not found" (posible límite del plan Hobby). Si sigue así, visitas solo en el panel de Vercel.
- Acceso a GitHub ahora vía la app de Claude en GitHub (ya no hace falta token personal).

## Pendientes

### Acceso (ojo al empezar la próxima sesión)
0. **No hay token de GitHub válido.** El clásico caducó (401) y el fine-grained que se usó el 14/09 se revocó al terminar. Para volver a tocar el repo hay que generar uno nuevo: GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained** → *Only select repositories* = `gentemoderna-web`, permiso **Contents: Read and write**, caducidad 30 días. Tarda ~1 min en propagar (un 404 inicial es normal, reintentar). Revocarlo al acabar.

### Contenido
1. **Audio lead magnet** — Jof graba nota de voz. Añadir al email de bienvenida cuando esté listo. No añadir promesa en la web hasta que exista.

### Limpieza
2. ~~Borrar los contactos del ataque~~ — **HECHO el 09/11/2026**: quedaban 50 (los otros 27 ya habían desaparecido); cruzados uno a uno con `limpieza-contactos.md`, todos bots, borrados. Lista: **410 contactos** tras la limpieza.
3. **Basura en `assets/`** — 604 MB en `Banana_men.tif` + 8 copias sueltas `banana-men-0..7.jpg` que no usa ninguna página. Ya están en `.gitignore`, pero conviene borrarlas del disco.

### Antispam (opcional, no urgente)
4. **Rate limiting por IP** — Si vuelven bots que pasan Turnstile, añadir rate limiting con Vercel KV o Upstash Redis: máx. 3 intentos por IP por hora.

### Notas operativas
- **La web sirve SOLO en `www.gentemoderna.com`** — el apex redirige con 307.
- **Cambiar una variable de entorno en Vercel no surte efecto hasta redesplegar.**
- **Systeme.io plan gratuito: máximo 1 etiqueta.** No se pueden crear etiquetas nuevas vía API.
- **Nunca diagnosticar Turnstile desde el navegador sandbox** sin comparar con las claves de prueba de Cloudflare (`1x...AA` pasa, `3x...FF` fuerza desafío real).

### Notas permanentes de copy
- NUNCA: "no soy un gurú", "no vendo humo", "sin recetas ni gurús", "sin ruido"
- NUNCA quitar ninguno de los 4 pilares del eyebrow: Claridad, dinero, decisiones, libertad
- Estilo: frases cortas, párrafos individuales, humor seco puntual, sin disculparse por existir

## Sesión 2026-11-10 — Identidad visual, paso 1

- Paleta de la identidad de los reels: fondo #fbfbfa, tinta #121212, magenta #c501e2 como único acento (verde y dorado fuera). Solo cambia `styles.css` (tokens) y `theme-color`.
- Siguientes pasos, uno cada vez y con vista previa: 2) Roboto Condensed en la interfaz, 3) firma de cierre (logo + rayita magenta + gentemoderna.com), 4) «libre» en magenta, 5) imágenes para compartir.

## Sesión 2026-11-25 — Identidad visual, paso 3 (firma) + fix banner móvil

- **Firma de cierre** en el pie de las 7 páginas con footer: el texto gris «Gente Moderna» se sustituye por el logotipo escrito a mano + rayita magenta (`var(--accent)`) + `gentemoderna.com`, en línea. Clase `.footer-sign` + `.footer-logo .light/.dark` (blanco automático en modo oscuro) + `.sign-rule`. La página de ventas Mapa de Fugas no lleva pie, a propósito. Publicado.
- **Fix banner no-cookies en móvil**: los dos botones iban en fila y el segundo se salía de pantalla. El `<div>` inline pasa a clase `.cookie-actions`; en móvil (≤640px) botones apilados a ancho completo; en escritorio siguen en fila. Publicado.
- Identidad: pasos hechos 1 (paleta) y 3 (firma). Paso 2 (Roboto Condensed) descartado: mantiene la letra actual. Panda rojo sigue sin usar (reservado para un sitio con gancho: Banana, 404 o email de bienvenida).

## Sesión 2026-11-30 — VSL en la página de ventas del Mapa de Fugas

- Vídeo de ventas (1:55, 1920×1080, 7,4 MB) encima del primer botón de compra: `assets/mapa-de-fugas-vsl.mp4` con portada `assets/mapa-de-fugas-vsl-portada.png`. Etiqueta `<video controls playsinline preload="metadata">`, sin reproducción automática. Clase `.vsl` en el `<style>` de la propia página. Publicado.
