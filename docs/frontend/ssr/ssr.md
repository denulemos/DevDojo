# 🖥️ Server Side Rendering

SSR ocurre cuando el HTML es generado en el servidor y no en el cliente. Se usa en frameworks como **Next.Js, Angular Universal, Nuxt** entre otros. 

Es un **patrón de renderizado**, no es un patrón de diseño. No entra en los GoF design patterns, aunque se suele confundir ya que define cómo fluye la responsabilidad, impacta en la performance y la UX, y se aplica a nivel de arquitectura, no solo de código.

### Ventajas

- Mejor SEO, ya que los crawlers pueden leer el HTML
- Mejor performance, ya que el cliente tiene menos carga
- Mejor UX, ya que la pagina carga mas rapido

### Desventajas

- Mayor complejidad, ya que se tiene que manejar el servidor
- Mayor costo, ya que se tiene que pagar por el servidor
- Mayor tiempo de carga, ya que se tiene que esperar a que el servidor genere el HTML

SSR en React se utiliza generalmente con 3 herramientas: 

- NextJs (El mas usado)
- Remix (Orientado a Web Standards)
- Astro (SSR parcial)

El flujo completo de SSR + Hydration seria el siguiente:

`Request → Server (React render) → HTML listo → Browser pinta → JS carga → Hydration → App interactiva`


## Hydration

Hydration es el momento en el que React “cobra vida” sobre un HTML que ya existe, ya que viene del servidor, React solo se encarga de agregarle la interactivilidad.

Antes de Hydration, el navegador recibe lo siguiente

```html
<button>Comprar</button>
```

Es un boton que no hace nada por si mismo. Luego de Hydration, se asocia el HTML con el Virtual DOM y se asocian sus eventos, esto ejecutando `hydrateRoot()`

```html
<button onClick={()=> setCount(count + 1)}>
  Comprar
</button>
```

Este agregado de interactivilidad NO causa el re-render, por eso posee tan buen rendimiento en general.

### Qué rompe la Hydration?

Algo importante es que React espera que el HTML coincida exactamente con lo que renderizaria en el cliente, si esto no sucede, el error de hydration acontece. 

- Usar `window` directamente
- Usar `math.random` en el render
- El uso de `Date.now()`
- El acceso directo a `localStorage`

Esto se soluciona con el uso del `useEffect`

```js
useEffect(() => {
  setTime(new Date().toLocaleTimeString())
}, [])
```

## React Server Components

Los **React Server Components** son una forma de hacer que parte de tu app se arme en el servidor y no en el navegador. Así, el usuario recibe la página ya lista y más liviana, porque no tiene que bajar tanto JavaScript.

- **Más rápido**: la página carga antes porque el servidor hace el trabajo pesado.
- **Menos código en el navegador**: solo se manda lo necesario.
- **Podés pedir datos directamente desde el servidor** (por ejemplo, de una base de datos).

**OJO:** En estos componentes no podés usar hooks como `useState` o `useEffect`, porque solo funcionan en el navegador.

#### Ejemplo:

```jsx
// Componente que corre en el servidor
export default function ServerComponent() {
  const datos = buscarDatosEnLaBase(); // Esto solo lo hace el servidor
  return <div>Datos: {datos}</div>;
}

// Componente que corre en el navegador
export default function ClientComponent() {
  const [contador, setContador] = useState(0);
  return (
    <div>
      <button onClick={() => setContador(contador + 1)}>Sumar</button>
      <p>Clicks: {contador}</p>
    </div>
  );
}
```

