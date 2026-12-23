# Sumaq Connect · ARM de Sumaq Ruru

Prototipo funcional de **Sumaq Connect**, el ARM (*AI Relationship Management*) de **Sumaq Ruru**, emprendimiento de Trujillo que comercializa productos de familias agricultoras asháninka y yánesha de la Reserva de Biosfera Oxapampa-Asháninka-Yánesha (Pasco).

> «Lo mejor de nuestra tierra en tu mesa»

Tecnología base: **CITALIA** (automatización con IA para negocios).

![Logo de Sumaq Ruru](assets/logo/sumaq_ruru_logo_horizontal.png)

## Cómo verlo

- **Versión web (GitHub Pages):** https://rologl21.github.io/sumaq-connect-/ . Funciona de forma autónoma: todos los módulos operan y los cambios se guardan en el navegador de quien lo usa (botón «Restablecer datos de ejemplo» para volver al inicio). El agente de WhatsApp, las campañas y la recomendación de reposición usan un motor de reglas local que responde, recomienda y registra pedidos sin conexión a la IA.
- **Versión completa (base de datos + IA):** la app publicada en Claude. Pide acceso al administrador del proyecto.
- **En tu computadora:** descarga el repositorio y abre `index.html` en el navegador.

## Accesos de demostración

| Rango | Usuario | Contraseña | Secciones |
|---|---|---|---|
| Administrador | `francisco` | `Sumaq2026!` | Todas |
| Ventas | `ventas` | `Ventas2026!` | Tablero, clientes, pedidos, agente y campañas |
| Almacén | `almacen` | `Almacen2026!` | Tablero, pedidos, catálogo, almacén y pasaporte |

El acceso es de prototipo (se valida en el navegador). En producción irá en un servidor con cuentas reales.

## Módulos

| Módulo | Qué hace |
|---|---|
| Tablero | Recompra, ventas del mes, ticket promedio, clientes por recuperar, segmentos y alertas |
| Clientes | Base centralizada con segmentación automática (frecuente, nuevo, por recomprar, en riesgo, dormido, corporativo) y mensajes con IA |
| Pedidos | Registro de ventas; descuenta stock y actualiza el segmento del cliente |
| Agente WhatsApp | Agente con IA que responde, recomienda y registra pedidos |
| Campañas IA | Mensajes personalizados por segmento y motivo |
| Catálogo y stock | Precios, stock, vencimientos, alertas y pronóstico de demanda |
| Almacén IoT | Simulación de sensores de temperatura y humedad con alertas |
| Pasaporte Sumaq | Trazabilidad por lote con QR y registros encadenados (como un blockchain); vista pública para el cliente en `#lote-L-001` |

## Datos

Todos los clientes, pedidos, lotes, precios y teléfonos son **datos de ejemplo**. Antes de cargar datos reales de clientes, revisar la Ley N.º 29733 de Protección de Datos Personales.

## Estructura

```
index.html              App completa (HTML, CSS y JavaScript en un solo archivo)
assets/logo/            Logo de Sumaq Ruru en PNG y SVG
```

## Equipo

Proyecto académico de ADEX Escuela – Administración de Negocios Internacionales (Trujillo, 2026).
Fundador de Sumaq Ruru: Francisco Rolando Gamarra Leiva.
