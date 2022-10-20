>  Astro tiene soporte directo para ficheros MD y MDX

Markdown y MDX son dos formatos de marcado muy populares y con muchas posibilidades.

MDX soporta más funciones de las que necesitamos ahora, así que este paso se lo dedicaremos a Markdown.

Lo primero es que Astro te permite crear páginas directamente con este formato, sin necesidad de utilizar el `.astro` .

Crea en la carpeta `src/pages` un fichero llamado `markdown-rocks.md`. Pega esto dentro

```md
---
title: Markdown es el futuro
author: Atanasia Pérez
---

> Aquí un blockquote para citas

## Un título h2

Algo de texto jander. Algo de texto jander. Algo de texto jander. Algo de texto jander. Algo de texto jander. 

[Un enlace reactivo](https://t.me/webreactiva)

---

![Gatitos](https://placekitten.com/200/300)
```

|

👀 Si es la primera vez que ves Markdown no te asustes, no hay que pasar un examen.

Fíjate como el `.md` y el `.astro` se parecen un poco, ¿verdad? Lo que pasa es que con Markdown no podemos introducir expresiones de Javascript en la parte de arriba que está entre `---`.

Aquí se llama **Frontmatter**. Y ves como hemos definido algunas variables como `title` y `author`. Astro va a ser capaz de trabajar con ellas.

Carga en tu local `/markdown-rocks` y verás como aparece un texto con formato y una imagen de un gatito. Pero, aquí faltan cosas ;)

|

|

## 💦 Para que lo resuelvas tú

**Primera parte**

Tenemos un precioso `CustomLayout.astro` para aplicar como “plantilla de página” y envolver este `markdown-rocks`.

Incorpora en el frontmatter de `markdown-rocks.md` la variable que hace que Astro sepa con qué layout tiene que envolver la página.

|

**Segunda parte**

Te habrás dado cuenta que al cargar la página el `title` del HTML no aparece (en la pestaña del navegador no sale “Markdown es el futuro”

Incorpora en los props de `CustomLayout.astro` la posibilidad de cargar desde el frontmatter de un markdown el `title` de la página.

👀 Esta es complicada, échale un ojo a la documentación enlazada más abajo para salir de dudas.

|

**Tercera parte**

Incorpora también el `author` como prop en `CustomLayout` y haz que aparezca justo encima del `<FooterBlock>`.

🔝 ¿Te imaginas que pudieras incluir JSX en el `CustomLayout.astro` para que el `author` solo saliera si está definido?


|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Markdown](https://docs.astro.build/es/guides/markdown-content/#p%C3%A1ginas-de-markdown-y-mdx), [Ejemplo utilizando una plantilla para markdown y Astro](https://docs.astro.build/es/guides/markdown-content/#ejemplo-utilizando-una-plantilla-para-archivos-md-mdx-y-astro)

|

|

## 🏁 Resolución

Puedes verla en la rama `step05`.

⚡️ Ahora ya estás listo para pasar al Paso 06.

|

|
