

> Usar la Islands Architecture para integrar componentes de otros frameworks

Astro defiende la arquitectura de “islas” o “Islands Architecture”: cada parte de una web puede estar creada con una tecnología diferente.

Esto le da un poder inusitado a este framework ya que se pone en línea con lo que muchos equipos necesitan.

Tenemos que hacer varios pasos previos:

### 1.  Instalar la integración con Vue

Sigue las[ instrucciones de la documentación](https://docs.astro.build/es/guides/integrations-guide/vue/).

El método más rápido es ejecutar `npx astro add vue` y decir a todo _Yes_.

Esto añadirá las librerías necesarias (las propias de Vue y las que integran Astro con Vue).

### 2. Instalar la integración con React

Sigue las [instrucciones de la documentación](https://docs.astro.build/es/guides/integrations-guide/react/).

El método más rápido es ejecutar `npx astro add react` y decir a todo _Yes_.

|

### 3. Copiar el código de los componentes

Vamos a trabajar con unos componentes muy sencillos.

Puedes copiarlos [desde este repositorio](https://github.com/webreactiva-devs/workshop-astro/tree/step09-first/src/components), fíjate en la carpeta `src/components`.

Necesitas crear  [ReactCounter.jsx](https://raw.githubusercontent.com/webreactiva-devs/workshop-astro/step09-first/src/components/react/ReactCounter.jsx),  [styles.module.css](https://raw.githubusercontent.com/webreactiva-devs/workshop-astro/step09-first/src/components/react/styles.module.css) y [VueCounter.vue](https://raw.githubusercontent.com/webreactiva-devs/workshop-astro/step09-first/src/components/vue/VueCounter.vue). 

Al final te tiene que quedar así:

```bash
├── src/
│   ├── components/
│   │   ├── react/
│   │   │   ├── ReactCounter.jsx
│   │   │   └-─ styles.module.css
│   │   ├── vue/
│   │   │   └-─ VueCounter.vue
```

👀 Usamos las subcarpetas `react`y `vue` solo para tener organizados los componentes, no es necesario para que Astro los reconozca.

|

### 4. Página que integra ambos componentes

En `src/pages` crea el fichero `bodorrio.astro` y copia esto dentro:

```js
---
import CustomLayout from "../layouts/CustomLayout.astro";
---
<CustomLayout title="React y Vue se casan">
  <div class="container-bodorrio">
    Aquí van los componentes de Vue y React
  </div>
</CustomLayout>

<style is:inline>
  .container-bodorrio {
    display: flex; 
    justify-content: center; 
    align-items: start; 
    height: 200vh
  }
</style>
```

|

Si cargas `/bodorrio` y todo funciona ya puedes pasar al siguiente punto y a _sudar_ un poquito..


|

|

## 💦 Para que lo resuelvas tú

Importa y muestra los componentes `ReactCounter` y `VueCounter`directamente en `bodorrio.astro`.

😅 ¿Qué pasa por qué no funcionan los contadores?

Necesitas algo más: Hidratar los componentes.

|

**Segunda parte**

Ahora que ya sabes hidratar los componentes te propongo que utilices una de las directivas de `client` que hace que los componentes solo se carguen cuando sean visibles.

Para forzar que los componentes desaparezcan y queden en la parte de abajo del scroll, cambia el estilo en línea que tienes en `bodorrio.astro`.

```js
 
    align-items: flex-end;  

```

👀 Abre la pestaña “Network” del navegador y observa como se produce la magia.

|

**Tercera parte**

Si te manejas con React o Vue o cualquier otro sistema parecido te estarás preguntado que pasa con los props.

La gente de Astro pensó que si los props pueden estar en sus componentes, ¿cómo no iban a estar disponibles para otros componentes?

Intenta inicializar el contador en un número cualquiera.


¡Guau! 👏 👏 👏

|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Guía de integraciones](https://docs.astro.build/es/guides/integrations-guide/), [Componentes de otros frameworks](https://docs.astro.build/es/core-concepts/framework-components/), [Mezclando frameworks](https://docs.astro.build/es/core-concepts/framework-components/#mezclando-frameworks), [Directivas de client](https://docs.astro.build/es/reference/directives-reference/#directivas-del-cliente)

|

|

## 🏁 Resolución

Puedes verla en las ramas que empiezan por `step09`.

⚡️ Ahora ya estás listo para pasar al Paso 10.

|

|