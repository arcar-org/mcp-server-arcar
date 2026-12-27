# ArCar MCP Server

Servidor MCP oficial de [arcar.org](https://www.arcar.org): busca autos antiguos, motos y otros vehículos publicados en Argentina. Público, sin clave y de solo lectura.

- **Dirección:** `https://www.arcar.org/rapi/mcp` (Streamable HTTP)
- **Registro oficial:** `io.github.arcar-org/arcar-mcp`

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `buscar_avisos` | Busca por texto, marca, modelo, tipo, moneda y precio. 10 avisos por página |
| `ver_aviso` | Devuelve un aviso con su descripción completa, a partir de su id |

Con el orden por relevancia aparecen primero los avisos destacados (promocionados), después agencias y socios. No se entregan datos de contacto: para hablar con el vendedor hay que abrir el aviso.

## Versiones

- 2.0.0: servidor nuevo dentro de arcar.org. Reemplaza la dirección y las herramientas anteriores.
- 1.0.0 a 1.0.4: versión anterior, fuera de servicio.

## Licencia

MIT
