<div align="center">

# 📝 GEO Blog Publisher

**Publica artículos de blog en piloto automático — optimizados para Google *y* para los motores de IA (ChatGPT, Perplexity, Gemini).**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/gpt--image--1-412991?style=flat-square&logo=openai&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress%20REST-21759B?style=flat-square&logo=wordpress&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-0F9D58?style=flat-square&logo=googlesheets&logoColor=white)
![Schema.org](https://img.shields.io/badge/JSON--LD%20Schema.org-FF7A59?style=flat-square&logo=schemadotorg&logoColor=white)

</div>

---

![Pipeline](assets/pipeline.svg)

## Qué es

Un sistema que toma un **calendario de contenido** (una hoja con los artículos ya escritos) y los **publica solo** en WordPress: genera la imagen de portada con IA, la optimiza, maqueta el artículo con la identidad visual de la marca, le inyecta **datos estructurados JSON-LD** y lo deja publicado — recorriendo tema por tema y marcando cada uno como hecho.

Pensado para mantener un blog **activo y bien posicionado sin trabajo manual repetitivo**.

## Por qué "GEO" y no solo SEO

**GEO** = *Generative Engine Optimization*: optimizar para que los **motores de IA** (ChatGPT, Perplexity, Gemini, Google AI Overviews) **entiendan, confíen y citen** tu contenido — no solo los buscadores tradicionales.

La pieza clave es el **JSON-LD (schema.org/Article)** que cada post lleva embebido: declara de forma legible para máquinas el título, la descripción, el autor, el editor, las fechas, la imagen y las *keywords*. Eso ayuda a:

- Aparecer con **resultados enriquecidos** (rich results) en Google.
- Que los **motores generativos** identifiquen la fuente y la **citen** correctamente.
- Reforzar autoría y *E-E-A-T* (experiencia, *expertise*, autoridad, confianza).

## Cómo funciona

1. **Calendario de contenido** — una hoja de cálculo con los artículos pre-escritos (título, HTML, slug, meta, prompt de imagen, tags, estado).
2. **Filtra pendientes** — toma solo los que aún no se publican y ya tienen el contenido listo.
3. **Loop idempotente** — por cada tema pendiente:
   - **Genera la imagen** de portada con IA (`gpt-image-1`).
   - **La optimiza** (1200px, JPEG calidad 82) para no penalizar los *Core Web Vitals*.
   - **La sube** a la biblioteca de WordPress.
   - **Maqueta el post**: aplica estilo *dark* de marca por CSS y construye el **JSON-LD**.
   - **Publica** vía la API REST de WordPress.
   - **Marca el tema como publicado** de vuelta en el calendario (con su URL y fecha).
4. **Fin** cuando no quedan pendientes.

Como el estado vive en el calendario, el flujo es **idempotente**: si se corre de nuevo, no republica lo ya hecho.

## Características

- ⚙️ **Publicación por lotes** desde un calendario editorial — escala a decenas de posts.
- 🔁 **Idempotente** — nunca duplica; retoma donde quedó.
- 🖼️ **Imágenes con IA + optimizadas** — buenas para *page speed* y SEO.
- 🎨 **Identidad de marca consistente** — maquetado automático con estilo propio.
- 🧠 **GEO-ready** — JSON-LD schema.org en cada artículo.
- 🔌 **Directo a WordPress** — vía API REST, sin plugins frágiles.

## Estructura del calendario

El formato de entrada es una hoja simple. Ver **[`examples/content-calendar-template.csv`](examples/content-calendar-template.csv)** y un ejemplo del JSON-LD que se inyecta en **[`examples/article-schema.example.json`](examples/article-schema.example.json)**.

## Stack

**n8n** (orquestación) · **Google Sheets** (calendario) · **OpenAI gpt-image-1** (imágenes) · **GraphicsMagick** (optimización) · **WordPress REST API** (publicación) · **JSON-LD / schema.org** (datos estructurados).

## Sobre Intelify

Construido por [**Intelify**](https://intelify.cl) — IA, automatización y *performance marketing*. ¿Quieres un blog que se posicione solo? → **[intelify.cl](https://intelify.cl)**

---

<div align="center">
<sub>Repositorio de demostración · arquitectura de alto nivel · el código de producción es privado.</sub>
</div>
