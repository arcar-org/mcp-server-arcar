# ArCar MCP Server

Servidor MCP oficial de [ArCar](https://www.arcar.org), el sitio argentino de avisos de autos antiguos y clásicos, motos y otros vehículos. Permite que un asistente de IA busque entre los avisos publicados. Es público, gratuito, sin clave y de solo lectura: no publica, modifica ni elimina avisos.

[English](#english)

```
https://www.arcar.org/rapi/mcp
```

## Cómo conectarlo

**Claude:** abrí [Conectores](https://claude.ai/customize/connectors), elegí *Add* → *Add custom connector* y pegá la dirección.

**Claude Code:**

```bash
claude mcp add --transport http arcar https://www.arcar.org/rapi/mcp
```

**Otros clientes:** usá la misma dirección, con transporte Streamable HTTP y sin autenticación.

## Qué le podés preguntar

- "Buscá un Ford Falcon de los 70 en Córdoba"
- "Buscá un Ford Falcon de hasta 12.000 dólares"
- "¿Qué motos Honda hay publicadas?"
- "¿A qué precios se ofrecen los Torino?"
- "Mostrame los Torino publicados en el último año"

Y seguir la conversación: "ordenalos por precio en dólares", "contame más del segundo" o "pasame el enlace para contactar al vendedor".

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `buscar_avisos` | Busca por texto, marca, modelo, tipo, provincia, año, precio y antigüedad del aviso. Devuelve 10 avisos por página |
| `ver_aviso` | Devuelve un aviso con su descripción completa, a partir de su id |

Para filtrar u ordenar por precio hay que indicar la moneda (`USD` o `ARS`): no se hacen conversiones.

## Para tener en cuenta

- **Datos:** precio, estado y disponibilidad los declara cada anunciante y cambian a diario. Conviene abrir el aviso antes de citarlos.
- **Año y provincia:** cuando el anunciante no los carga, se deducen del texto del aviso. Si al filtrar quedan avisos afuera por no tener el dato, la respuesta dice cuántos.
- **Avisos nuevos:** pueden tardar hasta 5 minutos en aparecer en la búsqueda.
- **Orden:** ningún aviso paga por su posición. Por defecto van primero los que coinciden en el título y después los más nuevos. También se puede ordenar por fecha o por precio.
- **Contacto:** no hay campos con datos del vendedor. Para contactarlo hay que abrir el aviso.
- **Repuestos:** no están incluidos.
- **Límite:** 120 pedidos por minuto por dirección IP.

Este repositorio contiene la documentación y los datos del registro; el código del servidor no es público.

## Más información

- Registro oficial de MCP: `io.github.arcar-org/arcar-mcp`
- Versión actual: 2.2.0. Las versiones 1.x están fuera de servicio.
- Licencia de este repositorio: MIT

## English

Official MCP server for [ArCar](https://www.arcar.org), an Argentine classifieds site for classic cars, motorcycles and other vehicles. It lets AI assistants search current listings by text, make, model, type, province, year, price and listing age, and read the full description of each one. No listing pays for its position in the results.

Add `https://www.arcar.org/rapi/mcp` to your MCP client as a remote server (Streamable HTTP). It is free, read-only and needs no API key. Listings are in Spanish, with prices in USD or ARS. Rate limit: 120 requests per minute per IP address.
