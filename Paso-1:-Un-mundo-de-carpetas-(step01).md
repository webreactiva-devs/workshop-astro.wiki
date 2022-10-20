> Entender la estructura de carpetas de Astro

Si ya conoces Nuxt, Next, eleventy y otros sistemas de creación de webs verás similitudes.

Si no es así, no pasa nada, porque es sencillo.

👉 Para ver todo esto en detalle, está explicado en la documentación de Astro en castellano: [Estructura del proyecto](https://docs.astro.build/es/core-concepts/project-structure/)

📂 `src`

Todo el código fuente de tu proyecto

📂 `src/components`

Los componentes son las mínimas partes de código reutilizabas.

📂 `src/layouts`

Componentes especiales con superpopderes que sirven como “envoltorios” de las páginas

📂 `src/pages`

Componentes especiales con superpoderes que sirven para crear las páginas del proyecto. Es el ❤️ de Astro.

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


|

|

## 💦 Para que lo resuelvas tú

Toca sudar un poquito. El primer ejercicio es muy sencillo.

> Recuerda haber ejecutado `npm install` y `npm run dev` en tu directorio de trabajo.

Crea un fichero en la carpeta `src/pages` con el nombre `hola.astro`

Escribe dentro un saludo dentro de una etiqueta `<h1>Hola malandriner!</h1>`.

Carga la página `https://localhost:3000/hola` o `http://127.0.0.1:3000/hola`

¡Has logrado el primer componente! 🥳

👀 ¿Te salen caracteres raros en la pantalla al cargar la página de `/hola`? No te preocupes, luego veremos cómo solucionarlo.


|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Páginas de Astro](https://docs.astro.build/es/core-concepts/astro-pages/#p%C3%A1ginas-de-astro)


|

|

## 🏁 Resolución

Puedes verla en la rama `step01`.

⚡️ Ahora ya estás listo para pasar al Paso 02.
