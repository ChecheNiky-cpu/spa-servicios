# Servicios React — Semana 8 (useEffect + React Router)

SPA construida con **Vite + React + React Router**, tema oscuro, con menú
hamburguesa que permite cambiar entre 8 servicios: 4 ejercicios de
`useEffect` y 4 ejercicios de `React Router`, tal como pide el material de
la semana 8.

## Cómo correrlo

```bash
npm install
npm run dev
```

Abre la URL que muestra la terminal (por defecto `http://localhost:5173`).

Para generar la build de producción:

```bash
npm run build
npm run preview
```

## Estructura

```
src/
  components/    Sidebar y Topbar (menú hamburguesa)
  lib/services.js  Catálogo central de los 8 servicios
  services/
    Clima/       useEffect — API Open-Meteo (clima + geocoding, sin key)
    Chat/        useEffect — chat simulado (mensajes automáticos)
    Pomodoro/    useEffect — temporizador con sesiones en localStorage
    Noticias/    useEffect — RSS reales de Linux/ciberseguridad (rss2json)
    Blog/        React Router — rutas anidadas y dinámicas (/articulos/:id)
    Tienda/      React Router — Fake Store API + carrito + checkout
    Dashboard/   React Router — layout con subrutas y /perfil/:id
    Reserva/     React Router — wizard multi-paso con progreso guardado
```

## APIs reales usadas (todas gratuitas, sin necesidad de API key)

| Servicio  | API                                                              |
|-----------|-------------------------------------------------------------------|
| Clima     | [Open-Meteo](https://open-meteo.com) (forecast + geocoding)        |
| Noticias  | [rss2json](https://rss2json.com) sobre feeds RSS de The Hacker News, It's FOSS y BleepingComputer |
| Tienda    | [Fake Store API](https://fakestoreapi.com)                        |
| Dashboard | [JSONPlaceholder](https://jsonplaceholder.typicode.com) (sección Reportes) |

> El feed de noticias se refresca solo cada 5 minutos con `setInterval`, y
> rss2json tiene un límite de uso compartido gratuito: si en algún momento
> un feed no responde, el intento se ignora y se muestran los otros.

## Notas de diseño

- Tema oscuro con dos acentos heredados del material original: **teal**
  para los ejercicios de `useEffect` y **violeta** para los de
  `React Router`, tanto en el menú lateral como en cada badge.
- El menú hamburguesa se convierte en sidebar fijo en pantallas anchas y en
  panel deslizante (overlay) en móvil.
