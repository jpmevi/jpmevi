<p><img src="images/banner-es.webp" alt="Juan Pablo Meza, desarrollador fullstack en Guatemala, UTC−6. Cinco franjas de sus proyectos: un mapa de entregas, un flujo de trabajo, un calendario de citas, una cabaña en 3D de noche y un barrilete de papel." width="100%"></p>

Construyo productos web completos: la interfaz que la gente toca, el servidor que hay detrás y la base de datos que mantiene todo en orden. Los cinco proyectos de abajo están en línea, así que podés probarlos antes de leer una línea de código.

[Read in English](README.md)

## Proyectos

<p><a href="https://despacho-live-operations.vercel.app"><img src="images/despacho.webp" alt="Despacho: mapa de la Ciudad de Guatemala con repartidores, rutas recalculadas y nuevas horas de llegada" width="100%"></a></p>

### Despacho, entregas en vivo

Cuarenta repartidores se mueven por las calles reales de la Ciudad de Guatemala. Cerrá una calle y mirá cómo se recalculan las rutas, los pedidos cambian de manos y las horas de llegada se ajustan.

- Búsqueda de rutas y asignación de pedidos escritas desde cero, comprobadas en las pruebas contra una búsqueda exhaustiva.
- El cliente sigue la entrega desde su teléfono, sincronizado con el panel, y solo ve su pedido.

**[Abrir la demo](https://despacho-live-operations.vercel.app)** · [Código](https://github.com/jpmevi/despacho-live-operations) · Next.js, TypeScript, PostgreSQL, MapLibre

<br>

<p><a href="https://antesala-desk.vercel.app/es"><img src="images/antesala.webp" alt="Antesala: la conversación con un cliente junto a un calendario con los horarios ofrecidos" width="100%"></a></p>

### Antesala, una recepcionista que agenda citas

El cliente escribe o habla, y recibe una respuesta, un horario libre y su cita. El dueño ve cómo se llena el calendario y puede entrar a la conversación cuando quiera.

- La propia base de datos rechaza las citas dobles. Una prueba manda 20 solicitudes para el mismo horario y solo una gana.
- Los recordatorios salen desde AWS Lambda, una sola vez cada uno y con reintentos.

**[Abrir la demo](https://antesala-desk.vercel.app/es)** · [Código](https://github.com/jpmevi/antesala-virtual-receptionist) · Next.js, NestJS, PostgreSQL, AWS Lambda

<br>

<p><a href="https://relevo-workflow-builder.vercel.app"><img src="images/relevo.webp" alt="Relevo: un pedido recorre bloques conectados mientras uno de ellos reintenta" width="100%"></a></p>

### Relevo, un constructor visual de flujos

Conectá bloques sobre una línea y mirá cómo viajan los datos: entra un pedido, se crea la factura, se guarda la fila y se avisa al equipo.

- Las ejecuciones sobreviven a una caída del servidor. Cada paso se guarda y otro proceso sigue donde quedó el anterior.
- Los pasos que fallan se reintentan solos, y repetir uno nunca crea dos veces el mismo documento.

**[Abrir la demo](https://relevo-workflow-builder.vercel.app)** · [Código](https://github.com/jpmevi/relevo-workflow-builder) · Next.js, TypeScript, PostgreSQL, React Flow

<br>

<p><a href="https://ocote-cabins.vercel.app/es"><img src="images/ocote.webp" alt="Ocote: una cabaña de madera oscura de noche en 3D, con opciones de tamaño, madera y ventanas" width="100%"></a></p>

### Ocote, un configurador de producto en 3D con pago

Diseñá una cabaña de madera en 3D, de día o de noche, y mirá cómo el precio sigue cada decisión. Después podés compartirla, descargar la cotización en PDF y reservarla con un depósito de prueba.

- 2,592 cabañas posibles construidas con código, sin archivos de modelos 3D.
- Los precios se deciden en el servidor. Stripe funciona en modo de prueba, con webhooks verificados y un panel de pedidos.

**[Abrir la demo](https://ocote-cabins.vercel.app/es)** · [Código](https://github.com/jpmevi/ocote-cabin-configurator) · Next.js, Three.js, PostgreSQL, Stripe

<br>

<p><a href="https://barlovento-landing.vercel.app"><img src="images/barlovento.webp" alt="Barlovento: un barrilete de papel enorme sobre una página amarilla" width="100%"></a></p>

### Barlovento, una landing page con un barrilete que vuela

Un barrilete de papel vuela con física de viento, se desarma en sus piezas, se arma con el scroll y toma los colores que elegís.

- WebGL propio, sin librerías 3D y fuera del hilo principal.
- Lighthouse en el sitio publicado: de 96 a 99 en celular, 100 en computadora, y 100 en accesibilidad, buenas prácticas y SEO.

**[Abrir la demo](https://barlovento-landing.vercel.app)** · [Código](https://github.com/jpmevi/barlovento-landing) · Next.js, TypeScript, WebGL

<p><sub>Son proyectos de demostración. Sus marcas, personas y datos son inventados.</sub></p>

## Lo que necesitás y dónde verlo

| Si necesitás | Mirá |
| --- | --- |
| Un panel en vivo, con mapas o seguimiento | [Despacho](https://github.com/jpmevi/despacho-live-operations) |
| Citas en línea, chat o recordatorios | [Antesala](https://github.com/jpmevi/antesala-virtual-receptionist) |
| Automatizar formularios, documentos y APIs | [Relevo](https://github.com/jpmevi/relevo-workflow-builder) |
| Un personalizador de productos, cotizaciones o pagos | [Ocote](https://github.com/jpmevi/ocote-cabin-configurator) |
| Una landing page que se recuerde | [Barlovento](https://github.com/jpmevi/barlovento-landing) |

## Lo que trae cada proyecto

- **Pruebas en un navegador real**, en computadora y celular, con cada cambio.
- **Español e inglés**, con un diseño hecho para celular.
- **Uso con teclado** y respeto por el movimiento reducido.
- **Seguridad desde el inicio:** datos validados, políticas de contenido estrictas y ningún secreto en el código.

## Herramientas

**Interfaz:** TypeScript, React, Next.js, Three.js, WebGL, MapLibre, React Flow<br>
**Servidor:** Node.js, NestJS, PostgreSQL, Drizzle, Zod, Stripe, AWS Lambda<br>
**Calidad y entrega:** Playwright, Vitest, GitHub Actions, Docker, Vercel, Neon
