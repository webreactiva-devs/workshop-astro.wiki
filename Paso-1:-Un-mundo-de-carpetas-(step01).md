> Entender la estructura de carpetas de Astro

Si ya conoces Nuxt, Next, eleventy y otros sistemas de creación de webs verás similitudes.

Si no es así, no pasa nada, porque es sencillo.

👉 Para ver todo esto en detalle, está explicado en la documentación de Astro en castellano: [Estructura del proyecto]

📂 `src`

Todo el código fuente de tu proyecto

📂 `src/components`

Los componentes son las mínimas partes de código reutilizabas.

📂 `src/layouts`

Componentes especiales que sirven como “envoltorios” de las páginas

📂 `src/pages`

Componentes especiales que sirven para crear las páginas del proyecto. Es el ❤️ de Astro.

📂 `src/styles`

Estilos en CSS o en Sass.

📂 `public`

Hay archivos que no necesitan ser procesados, no son parte de tu código fuente. Se colocan en esta carpeta (ejemplo: favicon.ico).

📂 `package.json`

Todo lo que el gestor de paquetes `npm` necesita para funcionar.

📂 `astro.config.mjs`

Incluye la configuración del proyecto. Por defecto todo funciona pero hay algunos extras que se activan desde aquí.

📂 `tsconfig.json`

Contiene las especificaciones de Typescript. No lo usaremos en este taller.


&nbsp;

&nbsp;


## 💦 Para que lo resuelvas tú

Toca sudar un poquito. El primer ejercicio es muy sencillo.

> Recuerda haber ejecutado `npm install` y `npm run dev` en tu directorio de trabajo.

Crea un fichero en la carpeta `src/pages` con el nombre `hola.astro`

Escribe dentro un saludo dentro de una etiqueta `<h1>`.

Carga la página `https://localhost:3000/hola`

¡Has logrado el primer componente! 🥳


&nbsp;

&nbsp;



## 🔍 Pistas para resolverlo

- Documentación oficial: [Páginas de Astro]


&nbsp;

&nbsp;



## 🏁 Resolución

Puedes verla en la rama `step01`.

⚡️ Ahora ya estás listo para pasar al Paso 02.