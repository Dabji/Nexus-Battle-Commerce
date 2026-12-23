<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🛒 Nexus Battles VI — Commerce

**La tienda: carrito, lista de deseos, pedidos y un pago simulado que entrega de verdad.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/Pruebas-27%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 27 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Compra completa: de la tienda al carrito, el formulario de pago y la confirmación" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [🔁 La saga](#-la-compra-como-saga) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Commerce lleva una compra desde el carrito hasta el inventario del jugador. **El dinero es simulado; la entrega no**: al terminar, el producto está en el inventario y el correo en camino.

|                        |                                                   |
| ---------------------- | ------------------------------------------------- |
| 🛍️ **Carrito**         | Se guarda en la cuenta y se puede retomar         |
| 💜 **Lista de deseos** | Productos guardados para después                  |
| 💳 **Pago simulado**   | Valida el formulario y nunca mueve dinero         |
| 📦 **Entrega**         | Reserva en el catálogo y entrega en el inventario |
| 📧 **Confirmación**    | Correo con el resumen, con reintentos             |
| 🧾 **Pedidos**         | Historial con el precio congelado al comprar      |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/tienda.webp" alt="Tienda en tema oscuro" /><br /><sub>Tienda</sub></td>
<td align="center" width="50%"><img src="docs/media/tienda-claro.webp" alt="Tienda en tema claro" /><br /><sub>También en tema claro</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  subgraph srv["🛒 Commerce"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>pedido, precio, pago"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]
  salida -->|"precio y reserva"| cat["📚 Catalog"]
  salida -->|"entrega"| inv["🎒 Player-Inventory"]
  salida -->|"correo"| notif["🔔 Notifications"]
```

- El precio se **congela en cada línea** al comprar: cambiar el catálogo no altera un pedido pasado.
- El total **se calcula**, no se guarda: no puede contradecir a sus líneas.
- Un pedido confirmado **no se modifica**.
- De la tarjeta solo se conservan el número enmascarado y una referencia simulada.

## 🔁 La compra como saga

Una compra toca tres servicios y ninguna transacción los cubre a todos. Por eso avanza por pasos que se pueden **reanudar o deshacer**:

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Reservando
  Reservando --> Reservado: hay existencias
  Reservado --> Entregado: llega al inventario
  Entregado --> Completado: pedido confirmado
  Completado --> [*]
  Reservando --> Fallido: sin existencias
  Reservado --> Liberando: entrega rechazada
  Liberando --> Fallido: reserva devuelta
  Fallido --> [*]
```

Un proceso revisa cada dos segundos las compras a medias. Que una llamada no responda **no demuestra que no ocurrió**: se repite la misma operación con el mismo identificador.

## 🔧 Cómo se hizo

A cargo de **Team Beta**. Empezó calculando pedidos y se convirtió en el mejor ejemplo del proyecto de cómo coordinar varios servicios sin una transacción común.

**Lo que se complicó**

- **Un correo imposible, cinco veces por segundo.** Diez confirmaciones iban a direcciones que el proveedor no aceptaba, y el servicio insistía cada dos segundos durante días. Ahora la espera se duplica en cada fallo, hasta cinco minutos.
- **Reiniciar la base mataba el servicio.** Una conexión ociosa cortada por PostgreSQL lanzaba un error que nadie escuchaba, y Node terminaba el proceso. El arreglo fue pequeño; encontrarlo exigió apagar la base a propósito.
- **Un reintento que llega tarde.** Reservar, entregar y compensar suena simple hasta que una petición vieja aparece después de haber devuelto la reserva. Catalog e Inventory guardan también los rechazos, para no entregar algo que ya se devolvió.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Commerce.git
cd Nexus-Battle-Commerce
npm ci
npm run build
npm start
```

|                             |                                          |
| --------------------------- | ---------------------------------------- |
| Documentación de la API     | <http://localhost:3005/api/docs>         |
| Estado del servicio         | <http://localhost:3005/api/health/ready> |
| Pedidos (vacíos al empezar) | <http://localhost:3005/api/orders>       |

Para completar una compra necesita también [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog) y [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory).

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # PostgreSQL real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Pedido, dinero y estados de la compra, sin dependencias
├── application/     Casos de uso, saga y puertos
├── adapters/        HTTP, PostgreSQL y clientes de otros servicios
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura y saga de compra](docs/architecture.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | **Commerce** ← estás aquí                                                  | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/MEDINAX-JUAN"><img src="https://github.com/MEDINAX-JUAN.png?size=120" width="64" alt="MEDINAX-JUAN" /><br /><sub><b>MEDINAX-JUAN</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Commerce** takes a purchase from the cart to the player's inventory. The payment is simulated; the delivery is real.

- **A resumable saga:** reserve in Catalog, deliver in Player-Inventory, confirm, and compensate when a step is refused.
- **Frozen prices:** every line keeps the price paid; totals are computed, never stored.
- **No card data:** only a masked number and a simulated reference are kept.
- **Backoff on email:** retries double their wait, up to five minutes.
- **Clean + Hexagonal**, 27 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3005/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | **Commerce** ← you are here                                                | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
