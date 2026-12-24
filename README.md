![OneRing](https://res.cloudinary.com/gljko2zb/image/upload/b_rgb:0d1117,f_jpg,q_auto,w_1200/v1798113298/tech/onering/titulo.png)

# OneRing

**[Ver la presentación interactiva de OneRing ↗](https://djaan-onering.vercel.app/)**

**Diseño de producto · NFC · Estrategia de negocio · Planificación financiera**

¿Usarías un anillo para pagar si ya llevas el móvil encima? En OneRing partimos de la idea de reunir las funciones de la cartera en un anillo. Durante el proyecto decidimos que la primera versión serviría para **pagar acercando la mano al lector**.

## Proceso del proyecto

```mermaid
flowchart TD
    A["¿Qué llevaríamos de la cartera al anillo?"] --> B["Perfil de usuario y mapa de empatía"]
    B --> C["Producto mínimo viable de pago por NFC"]
    C --> D["Diseño de la prueba de uso"]
    C --> E["Análisis de competencia y precios"]
    D --> F["Propuesta de valor y modelo de negocio"]
    E --> F
    F --> G["Fabricación, distribución y soporte"]
    G --> H["Previsión financiera y análisis de riesgos"]
```

### Del problema a la primera prueba

El mapa de empatía describía a una persona con poco tiempo, familiarizada con la tecnología y preocupada por la privacidad. Valoramos incluir identificación, localización y control de accesos. Para la primera versión elegimos un anillo sencillo con pago sin contacto mediante NFC. Así podíamos comprobar si el gesto de pagar con el anillo llegaba a convertirse en un hábito.

> **¿Cómo mediríamos la utilidad del anillo?**
>
> Propusimos ofrecer una prueba gratuita de un mes y contar los pagos de cada participante. La hipótesis era que cada persona lo usaría **al menos 20 veces al mes**. La documentación recoge el diseño de la prueba y deja pendiente la medición.

### Identidad visual

El nombre **OneRing** nace de la expresión *all in one*. Queríamos que la marca transmitiera la idea de reunir varias funciones en una sola pieza. Elegimos una estética sencilla y futurista, adaptamos la tipografía y planteamos una vista 3D para que el cliente pudiera ver su diseño antes de pedir el anillo.

### Decisiones de diseño y negocio

| Pregunta | Trabajo del equipo | Decisión propuesta |
| --- | --- | --- |
| ¿Qué distinguiría a OneRing? | Comparamos el enfoque de Rikki en pagos con el de Oura y Ultrahuman en salud y bienestar. | Combinar el pago cotidiano con un diseño personalizable. |
| ¿Qué funciones podían esperar? | Con la técnica SCAMPER exploramos otros materiales, estilos y usos del anillo. | Reservar para futuras versiones usos como abrir la puerta de casa o de la oficina. |
| ¿Qué compraría el cliente? | Separamos la compra del anillo de los servicios recurrentes. | Ofrecer una versión básica y otra personalizada, con planes Plata y Oro para configuración, actualizaciones y soporte. |
| ¿Cómo ajustar la producción a la demanda? | Estudiamos la fabricación externa, la personalización y el control de calidad. | Limitar las primeras tandas a 250 unidades cada seis meses y revisar el inventario según las ventas y las opiniones de los clientes. |

## Resultado y límites

El equipo preparó un **plan de negocio** con una estrategia de lanzamiento, un plan de operaciones y previsiones de inversión, ventas y tesorería. El análisis DAFO identificó la personalización como una ventaja y el precio de entrada como una dificultad frente a marcas ya establecidas.

La siguiente decisión dependería de dos pruebas distintas. La primera sería comprobar que el anillo permite pagar de forma segura con lectores reales. La segunda, medir si los participantes siguen eligiéndolo después de las primeras compras. El proyecto académico dejó ambas cuestiones abiertas.

<details>
<summary>Anexo económico · Inversión y previsión de ventas</summary>

El escenario de ventas directas del plan de negocio prevé vender **465 de 500 anillos**. Eso supone un 93 % de las unidades previstas y deja 35 en inventario.

- [Inversión inicial](inversion.csv) desglosa siete partidas que suman **109.870 €**. La mayor es investigación y desarrollo, con 58.000 €.
- [Ventas directas](ventas.csv) recoge las cantidades y los precios de las dos variantes. El modelo estima **24.850 €** de ingresos brutos por la venta de anillos, sin incluir suscripciones ni descontar costes.

Ambos archivos contienen estimaciones académicas. El escenario de ventas procede de la diapositiva «Ventas directas» de la presentación del plan de negocio.

</details>
