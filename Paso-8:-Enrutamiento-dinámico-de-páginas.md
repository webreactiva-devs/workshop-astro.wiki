> Crea rutas a través de parámetros

Cuanto más avanzamos más dinámica queremos que sea nuestra web. Que captura datos, parámetros y que sea capaz de adaptar la salida de datos a esos inputs cambiantes.

Vete a `src/pages` y crea una carpeta llamada `gatos`. Dentro crea un nuevo fichero llamado `pol.astro` y pega esto dentro:

```js
---
import CustomLayout from "../../layouts/CustomLayout.astro";
---
<CustomLayout title="Mi gato se llama Pol">
  <h1>Mi gato se llama Pol</h1>
</CustomLayout>
```

|

Si ahora cargas `/gatos/pol` en tu servidor local verás como aparece la página. 

Para 1 gato bien. 2, tal vez. ¿Qué pasa si tienes un refugio para gatos?

Vamos a solucionarlo con `getStaticPaths`.

|

|

## 💦 Para que lo resuelvas tú

Crea un fichero en la carpeta `gatos` con el nombre `[nick].astro`.

Intenta cargar la ruta `/gatos/mimi`. Verás que no funciona.

Ahora, usando la función `getStaticPaths ` genera la existencia de las páginas para los siguientes nombre de gatos.

```js
['mimi', 'garfield', 'misifu', 'anacleto']
```

|

**Segunda parte para nota**

- Intenta cambiar también el `title` que se envía a `CustomLayout` para que capture el parámetro usando `template strings`
- La primera letra del nombre propio, del nick, aunque sea un gato, merece estar en mayúscula, ¿verdad?

|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Enrutamiento y getStaticPaths](https://docs.astro.build/es/core-concepts/routing/)

|

|

## 🏁 Resolución

Puedes verla en las ramas que empiezan por `step08`.

⚡️ Ahora ya estás listo para pasar al Paso 09.

|

|