
> Pasar atributos de un componente a otro

Los props son ya casi un estándar en el mundo del desarrollo web en frontend.

Con ellos conseguimos replicar los atributos de HTML pero con nuestros propios componentes.

👀 Un atributo en HTML sería por ejemplo el `href` :  `<a href="/una-url">`

Esto hará que nuestros componentes sean más fáciles de reutilizar. Los props al final son como los parámetros de una función.

|

|

## 💦 Para que lo resuelvas tú

Volvamos a nuestro `WelcomeMessage`.

Haz que `name` no sea una variable que tengas que cambiar dentro del componente sino que pueda alterarse desde fuera.

En `hola.astro` sería algo así:

`<WelcomeMessage name="Ataulfo"></WelcomeMessage> `

¡Los props lo molan todo!

|

**Segunda parte para nota 🔝**

A los aficionados al tapado de datos les estará saliendo espuma por la boca pensando que ese `name` puede ser un `string` o cualquier otra mandanga.

Tienen razón.

👉 Lo primero, podemos asignar un valor por defecto al prop.

Pero además podemos forzar el tipo y la obligatoriedad del propio usando una `interface` al más puro estilo TypeScript.

👉 Añade una `interface` en `WelcomeMessage` para marcar `name` como obligatorio y de tipo `string`.

Prueba a intentar pasar al prop un valor que no sea un storing a ver que pasa ;)

👀 ¿Te salen caracteres raros en la pantalla al cargar la página de `/hola`? No te preocupes, luego veremos cómo solucionarlo.

|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Props de componentes](https://docs.astro.build/es/core-concepts/astro-components/#props-de-componentes)

|

|

## 🏁 Resolución

Puedes verla en la rama `step03`.

⚡️ Ahora ya estás listo para pasar al Paso 04.

|

|
