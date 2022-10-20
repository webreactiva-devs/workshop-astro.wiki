> Desplegar el código de la web en producción.

Astro puede desplegarse en sitios que ofrecen servicios de páginas estáticas o de SSR (renderizado en servidor).

👀 Recuerda que si has activado el SSR necesitarás que el hosting sea compatible con ese método (en la guía de la documentación está bien definido).

Primero vamos a generar una “build” para que veas el resultado de tu proyecto.

Para el servidor local y ejecuta esto en tu carpeta de trabajo: `npm run build`.

👉 Vete a la carpeta `dist` que se habrá generado.

Si quieres ver esta carpeta en marcha no cargues el fichero `index.html` en tu navegador. No funcionará bien, necesita que tengamos un servidor local funcionando.

Si ejecutas `npm run preview` se lanzará un servidor que carga directamente lo que tienes en la carpeta `dist`. 

👀 Este servidor NO responde a los cambios en el código, no hace ‘hot reloading’ ni nada de eso.

Y ahora ¡vamos a desplegar!

|

|

## 💦 Para que lo resuelvas tú

Despliega el código en tu proveedor de alojamiento gratuito o, mejor aún, prueba uno nuevo de la lista de opciones.

|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Guías de despliegue](https://docs.astro.build/es/guides/deploy/) y [Astro preview](https://docs.astro.build/es/reference/cli-reference/#astro-preview)

|

|

## 🏁 Resolución

Puedes verla en la rama `step10`.

⚡️ Ahora solo te queda una cosa, ¡celebrar haber llegado hasta aquí!

![](https://media1.giphy.com/media/o75ajIFH0QnQC3nCeD/giphy.gif)

|

|