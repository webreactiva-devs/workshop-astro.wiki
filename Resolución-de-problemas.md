## Tengo bajado el código y veo que tengo todos los pasos resueltos

Si, es un error mío :)

La rama `main` (la que viene marcada por defecto) contiene todas las soluciones a cada paso.

Para evitarlo tienes varias opciones, puedes elegir la que quieras

1) Saltar a la rama `start`con `git checkout start`
2) Descargar el código fuente de la versión inicial: [descarga el zip](https://github.com/webreactiva-devs/workshop-astro/releases/tag/start-workshop)
3) Eliminar todo el código sobrante

- Que te quede así el árbol de carpetas de `/src`

![image](https://user-images.githubusercontent.com/1122071/196966015-010d965a-f418-42f1-abaf-570c7785ed02.png)

- El contenido de `astro.config.mjs` así:
````
import { defineConfig } from 'astro/config';

// https://astro.build/config
export default defineConfig({});
````

- Las dependencias de `package.json` así:

````
  "dependencies": {
    "astro": "^1.4.7"
  }
````