![OneRing](https://res.cloudinary.com/gljko2zb/image/upload/b_rgb:0d1117,f_jpg,q_auto,w_1200/v1798113298/tech/onering/titulo.png)

# OneRing

**[Ver la presentación interactiva de OneRing ↗](https://onering-eight.vercel.app/)**

**Diseño de producto · NFC · Servicios digitales · Modelización financiera**

OneRing estudia si un anillo con comunicación de campo cercano (NFC) podría sustituir varias tarjetas de uso cotidiano. Este proyecto académico en equipo combina la definición del producto con un plan de operaciones y un escenario de ventas.

## Problema

Una persona que utiliza distintas tarjetas de acceso necesita llevarlas consigo, encontrar la adecuada y saber qué hacer si la pierde. Reunir varias funciones en un anillo simplificaría el gesto de uso, pero concentraría en un solo objeto las consecuencias de una pérdida.

## Solución propuesta

El equipo planteó un anillo vinculado a una plataforma de configuración. El acceso a un recinto permite explicar el recorrido de una credencial.

| Momento | Acción del usuario | Condición para que funcione |
| --- | --- | --- |
| Alta | Vincula el anillo y elige un servicio. | El proveedor admite el alta de esa credencial. |
| Uso | Acerca el anillo al lector de acceso. | El lector y el sistema del recinto reconocen la credencial. |
| Pérdida | Solicita suspender el acceso. | El proveedor puede revocar la credencial y comunicar el cambio a los lectores. |

El plan también contempló pagos y un aviso de separación respecto al móvil. Son hipótesis de producto pendientes de validación técnica. El estudio no acredita integración bancaria, detección de distancia ni pruebas con lectores reales.

## Resultado

El resultado es un plan de negocio para dos variantes del anillo y un servicio de suscripción. El escenario inicial contempla **500 unidades** y un presupuesto de **109.870 €**, de los que 58.000 € corresponden a investigación y desarrollo.

| Variante | Unidades previstas | Precio unitario | Venta prevista |
| --- | ---: | ---: | ---: |
| Básica | 385 | 50 € | 19.250 € |
| Personalizada | 80 | 70 € | 5.600 € |
| **Total** | **465** | | **24.850 €** |

Con estas hipótesis quedarían 35 unidades en inventario. Los 24.850 € representan ingresos brutos estimados por la venta de anillos. Para evaluar la rentabilidad habría que incorporar los ingresos recurrentes, los costes por variante y el calendario de gastos.

## Cómo revisar las cifras

El [desglose de inversión](inversion.csv) y el [escenario de ventas](ventas.csv) se pueden abrir directamente en GitHub o en una hoja de cálculo. Los importes están expresados en euros, sin separadores de miles.

1. Suma la columna `importe_eur` de la inversión.
2. Multiplica las unidades de cada variante por su precio de venta.
3. Divide la suma de unidades previstas entre el lote inicial. El escenario supone vender el 93 % del lote.

Los importes proceden del plan de negocio elaborado durante el proyecto. Son previsiones académicas. Este repositorio recoge el análisis de producto y sus supuestos, sin software de control ni firmware.
