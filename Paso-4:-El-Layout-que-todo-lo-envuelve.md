> Aplicar un Layout para insertar nuestro contenido dentro

Layout en Astro se traduce como “plantilla de página” pero más bien es un envoltorio.

Es lo que rodea a cada página (como `hola.astro`) y puede contener todo el `<head>`, estilos globales o llamadas a otros componentes.

😱 Si en el `WelcomeMessage` utilizas como `name` el nombre `Íñigo` fíjate lo que pasa. Queda terrible. Ahora mismo lo vamos a solucionar.

En el proyecto tenemos uno creado por defecto llamado `src/layouts/Layout.astro`. 

Échale un vistazo y verás que se parece mucho a los componentes que ya hemos creado pero con una etiqueta especial: `<slot />`

“Slot” en inglés significa “ranura”. Ese es el hueco donde entrará nuestra página si está usando el componente.

Vamos a crear nuestro propio layout en `src/layouts/CustomLayout.astro`.

Dentro pega este código:

```html
---

---

<!DOCTYPE html>
<html lang="es">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width" />
		<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
		<title>Este es mi Custom Layout</title>
	</head>
	<body>
		<main class="main-content">
			<slot />
		</main>
	</body>
</html>
<style is:global>
	html {
		font-family: system-ui, sans-serif;
	}
	.main-content {
		text-align: center;
	}
</style>

```

|

👀 El atributo `is:global` en `<style>` se utiliza para decirle a Astro que esos estilos se aplican de forma global a toda la web y no solo al componente.


|

|

## 💦 Para que lo resuelvas tú

**Primera parte**

Aplica el layout `CustomLayout` para envolver la página `hola.astro`.

**Segunda parte**

Haz que el valor de `<title>` del `CustomLayout.astro` sea un prop con nombre `title`. Haz que el prop sea obligatorio.

Pasa desde `hola.astro` el valor de `title` para que todo funcione correctamente.

**Tercera parte**

Crea un nuevo componente normal llamado `FooterBlock.astro` y copia este código allí.

```html
<footer>
  Astro lo mola todo
</footer>

<style>
  footer {
    position: absolute;
    bottom: 0;
    border-top: 2px dotted olive;
    height: 100px;
    width: 100%;
    padding-top: 20px;
    text-align: center;
  }
</style>
```

Haz que aparezca en todas las páginas que utilicen el layout `CustomLayout.astro`.

|

¡Crack! El tema de componentes empieza a estar dominadísimo…

|

|

## 🔍 Pistas para resolverlo

- Documentación oficial: [Plantillas de página](https://docs.astro.build/es/core-concepts/layouts/)
- Para algunas de las tareas puedes consultar las secciones a las que ya hemos hecho referencia antes.

|

|

## 🏁 Resolución

Puedes verla en la rama `step04`.

⚡️ Ahora ya estás listo para pasar al Paso 5.

|

|
