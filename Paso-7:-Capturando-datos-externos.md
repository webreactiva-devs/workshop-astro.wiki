> Uso de fetch desde componentes de Astro

En el paso anterior vimos el uso de `fetch` para capturar datos de una ruta externa, una API, GraphQL, un Headless CMS… Lo que sea.

También podemos hacer esa captura dentro de los componentes.

|

|

## 💦 Para que lo resuelvas tú

**Primera parte**

Vuelve a `hola.astro` y trata de hacer lo siguiente.

1. Capturar los datos de un usuario aleatorio (en el paso anterior tienes el código)
2. Pasarle el dato del `randomUser.name.first` conseguido de la API al componente `WelcomeMessage`

**Segunda parte**

¿Crees que podríamos hacer una consulta a una API externa desde un componente normal?

Por ejemplo repetir el código de captura de la parte anterior y capturar el `randomUser.name.last` para usarlo directamente como apellido en `WelcomeMessage`.

¡Lo lograste! ¡Fantástico! 🥳

|

🔥 Quieres Más.

- Haz que `WelcomeMessage` tenga un prop opcional que se llama `surname`
- Si el prop no está completado, que utilice el dato de `name.last`de la API para rellenarlo

|

🔥🔥 Quieres Aún Más.

- Utiliza un sistema para evitar los errores si hay fallos en la conexión (por ejemplo `try/catch` o usar  una promesa.

|

🔥🔥🔥 Quieres Aún Todavía Más.

- Refactoriza un poco el código si tienes tiempo para que no haya chiquicientas veces el mismo código del `fetch` repetido por todo el proyecto.

|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Fetching](https://docs.astro.build/es/guides/data-fetching/)

|

|

## 🏁 Resolución

Puedes verla en las ramas que empiezan por `step07`.

⚡️ Ahora ya estás listo para pasar al Paso 08.

|

|