<div align="center">

<img src="docs/img/banner.jpg" width="100%" alt="DataSquad Explorer">

# DataSquad Explorer

**Junta muchas tablas y explóralas con clics.**
Selecciona un valor y al instante ves qué se relaciona y qué queda fuera, aun con miles de millones de filas.

![Versión](https://img.shields.io/badge/versión-1.0-0e7490)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11-0f172a)
![Rust](https://img.shields.io/badge/hecho%20en-Rust-b7410e)
![IA](https://img.shields.io/badge/IA-Ollama%20·%20Claude%20·%20OpenAI%20·%20Gemini-22d3ee)
![Licencia](https://img.shields.io/badge/licencia-propietaria-6b7280)

[**Sitio web**](https://datasquad.pages.dev/explorer/) ·
[**Descargar**](https://datasquad.pages.dev/suite/) ·
[**Contacto**](mailto:datasquadoficial@gmail.com) ·
[**English**](README.en.md)

</div>

> [!NOTE]
> Este repositorio es la **ficha pública** de DataSquad Explorer: explica qué es, cómo funciona y cómo obtenerlo.
> El código fuente es privado.

<p align="center"><img src="docs/img/dia.jpg" width="900" alt="DataSquad Explorer con México y 2024 seleccionados"></p>

---

## ¿Qué es?

DataSquad Explorer es una **aplicación de escritorio para explorar datos con clics**. Cargas tablas
de Excel, CSV, bases de datos o APIs, las relacionas arrastrando un campo sobre otro y armas hojas
con listas, gráficos, tablas e indicadores. Cada clic filtra todo al mismo tiempo: lo relacionado
se ilumina y lo demás queda en gris.

## Por qué DataSquad Explorer

| | |
|---|---|
| 🖱️ **Explora con clics** | Selecciona un valor y todas las listas, gráficos y tablas se filtran al instante. |
| 🔗 **Relaciona arrastrando** | Suelta un campo sobre el de otra tabla y quedan unidas; cada relación es una línea de color. |
| 🚀 **Datos enormes** | Formato propio .dsx en columnas: filtra mil millones de filas en segundos en una PC normal. |
| 💬 **Asistente IA** | Calcula, filtra y crea gráficos por ti. Gratis en tu PC con Ollama, o con Claude, OpenAI y Gemini. |
| 🔌 **MCP en los dos sentidos** | El asistente usa servidores MCP y Explorer es un servidor MCP: Claude Desktop o Claude Code consultan tus datos. |
| 🖥️ **Local** | Todo corre en tu equipo. Tus datos no salen de tu computadora salvo que tú lo pidas. |

## Cómo funciona

```mermaid
flowchart LR
    A([Datos<br/>Excel · CSV · JSON · SQL · Web/FTP]) --> B[Cargar<br/>script SQL]
    B --> C[Relacionar<br/>arrastrando campos]
    C --> D[Explorar<br/>clics que filtran todo]
    D --> E([Exportar<br/>Excel · CSV · Parquet · DSX])
```

1. **Trae tus datos**: el asistente *Extraer Datos* escribe la carga por ti (Excel, CSV, JSON, carpetas, PostgreSQL, MySQL, SQL Server, web y FTP).
2. **Relaciona** las tablas en el *Mapa de tablas* arrastrando un campo sobre otro.
3. **Explora**: listas de valores, gráficos, tablas, indicadores y filtros activos en una o varias hojas.
4. **Exporta** lo que filtraste, o el modelo completo, a Excel, CSV, Parquet, JSON o DSX.

## Capturas

<table>
  <tr>
    <td width="50%"><img src="docs/img/visor.jpg" alt="Mapa de tablas"><br><sub><b>Mapa de tablas</b> — relaciona arrastrando; clic en la x para quitar una relación.</sub></td>
    <td width="50%"><img src="docs/img/ia.jpg" alt="Asistente IA"><br><sub><b>Asistente IA</b> — calcula con tus datos reales y crea el gráfico en la hoja.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/noche.jpg" alt="Modo noche"><br><sub><b>Modo noche</b> — tema grafito y turquesa, día o noche en un clic.</sub></td>
    <td><img src="docs/img/guia.jpg" alt="Guía de inicio"><br><sub><b>Guía de inicio</b> — te lleva paso a paso la primera vez.</sub></td>
  </tr>
</table>

## Funciones

- **Datos**: Excel, CSV, JSON y XML, carpetas completas, PostgreSQL, MySQL, SQL Server, web y FTP. Las contraseñas se guardan protegidas, nunca en el script.
- **Script**: carga en SQL sencillo, con variables y recarga rápida.
- **Objetos**: listas de valores, filtros múltiples, gráficos, tablas, tablas cruzadas, indicadores, buscador, texto y marcadores.
- **Datos enormes**: formato .dsx en columnas y archivos de ejemplo de hasta miles de millones de filas.
- **IA**: asistente con Ollama (local), Claude, OpenAI, Gemini o LM Studio; cliente y servidor MCP.
- **Exportar**: Excel, CSV, Parquet, JSON y DSX, de una tabla o de todo el modelo.
- **Temas** día y noche y guía de inicio integrada.

## Casos de uso

| Área | Ejemplo |
|---|---|
| **Retail y farmacias** | Ventas por tienda, producto y mes: un clic en una región muestra qué tiendas y productos le corresponden. |
| **Finanzas** | Cartera y morosidad cruzando clientes, créditos y pagos de varias tablas a la vez. |
| **Operaciones** | Inventario y pedidos de varias fuentes en un solo modelo, con lo que falta resaltado en gris. |
| **Auditoría** | Encontrar en segundos registros sin relación: clientes sin pedidos, productos sin ventas. |

## Para técnicos y no técnicos

| Si eres… | Lo que usas |
|---|---|
| **Usuario de negocio** | Clics en listas y gráficos, marcadores, exportar a Excel. Sin código. |
| **Analista** | Varias hojas, tablas cruzadas, indicadores, variables y el Mapa de tablas. |
| **Científico de datos** | Script SQL, datos enormes en .dsx, exportar a Parquet y el servidor MCP para tus agentes. |

## Arquitectura (resumen)

| Componente | Rol |
|---|---|
| **Aplicación** | Escritorio en Rust: hojas, objetos, selección y presentación. |
| **Motor** | Tablas en memoria por columnas; cada clic recalcula al instante qué valores siguen relacionados. |
| **Formato .dsx** | Carpeta en columnas para miles de millones de filas, leída directo de disco. |
| **Asistente** | Ollama local o un proveedor en la nube que el usuario elige; cliente y servidor MCP. |
| **Documento .dse** | Un solo archivo con el script, las hojas y las selecciones, fácil de compartir. |

## Requisitos

- Windows 10 u 11, 64 bits.
- Se instala desde el **lanzador DataSquad** ([descargar](https://datasquad.pages.dev/suite/)).
- Opcional: [Ollama](https://ollama.com) para el asistente IA gratis y local.

## Hoja de ruta

| Etapa | Contenido | Estado |
|---|---|---|
| Exploración | Listas, gráficos, tablas, indicadores, marcadores y varias hojas | ✅ Entregado |
| Datos | Extraer Datos, bases SQL, web, FTP y relaciones arrastrando | ✅ Entregado |
| Datos enormes | Formato .dsx y exportación a Excel, CSV, Parquet, JSON y DSX | ✅ Entregado |
| IA | Asistente multi-proveedor, MCP en los dos sentidos y guía de inicio | ✅ Entregado |

## Preguntas frecuentes

<details>
<summary><b>¿Necesito saber programar?</b></summary>
No. El asistente Extraer Datos escribe la carga por ti y todo lo demás es con clics.
</details>

<details>
<summary><b>¿Mis datos salen de mi computadora?</b></summary>
No. Todo corre localmente. El asistente IA es opcional; con Ollama también es local.
</details>

<details>
<summary><b>¿Puedo usarlo en mi empresa?</b></summary>
Escríbenos a <a href="mailto:datasquadoficial@gmail.com">datasquadoficial@gmail.com</a> y te contamos las opciones.
</details>

## Colabora

¿Tienes una idea o encontraste un error? Las propuestas se revisan y las que encajan entran en
las próximas versiones, con crédito para quien las propuso.

- 💡 [Proponer una idea](../../issues/new)
- 🐞 [Reportar un error](../../issues/new)
- 📧 [datasquadoficial@gmail.com](mailto:datasquadoficial@gmail.com) para pruebas, alianzas o acceso al código.

Lee la [guía para colaborar](CONTRIBUTING.md).

### Colaboradores

<a href="https://github.com/DataSquadOficial/Explorer/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=DataSquadOficial/Explorer" alt="Colaboradores">
</a>

<sub>Hecho con <a href="https://contrib.rocks">contrib.rocks</a>.</sub>

## Licencia

© 2026 DataSquad. Todos los derechos reservados. DataSquad Explorer es software propietario;
este repositorio contiene solo documentación e imágenes del producto. Consulta [LICENSE](LICENSE).

<div align="center">
<sub>Hecho en México por <a href="https://datasquad.pages.dev">DataSquad</a> · ¡El futuro se predice, con DataSquad se aprende!</sub>
</div>
