# Slice — FoodPOS

Sistema FoodPOS, solución `Slice`. Actualmente implementa el módulo de gestión de productos y categorías (backend, API y administración web), el menú público del cliente con carrito local y el alta de pedidos persistidos con su checkout.

## Estructura

```
Slice.slnx
src/
  Slice.Domain/          Entidades y reglas de negocio
  Slice.Contracts/       DTOs y contratos
  Slice.Application/     Casos de uso y puertos
  Slice.Infrastructure/  EF Core, SQL Server y repositorios
  Slice.Api/             Minimal API
  Slice.Web/             Blazor Web App
tests/
  Slice.Tests/           Pruebas unitarias
docs/architecture/       Arquitectura y ADRs
```

La documentación detallada está en [`docs/architecture/architecture-overview.md`](docs/architecture/architecture-overview.md).

## Requisitos

- .NET 10
- SQL Server LocalDB en Windows
- SDK de .NET 10 o superior

## Compilar y probar

```powershell
& "C:\Program Files\dotnet\dotnet.exe" build Slice.slnx
& "C:\Program Files\dotnet\dotnet.exe" test Slice.slnx
```

## Ejecutar la aplicación

La UI web consume la API por HTTP, por lo que se deben iniciar ambos proyectos.

Terminal 1 — API (`http://localhost:5240`):

```powershell
& "C:\Program Files\dotnet\dotnet.exe" run --project src/Slice.Api
```

Terminal 2 — Web (`http://localhost:5235`):

```powershell
& "C:\Program Files\dotnet\dotnet.exe" run --project src/Slice.Web
```

Abrir <http://localhost:5235>. La URL de la API se configura en `src/Slice.Web/appsettings.json`:

```json
"SliceApi": {
  "BaseUrl": "http://localhost:5240"
}
```

### Páginas

| Ruta | Descripción |
|---|---|
| `/` | Menú público del cliente, carrito y checkout del pedido |
| `/admin` | Panel con accesos a los módulos de administración |
| `/admin/products` | Alta, edición, filtros y activación/desactivación de productos |
| `/admin/categories` | Listado, alta, edición y activación/desactivación de categorías |

El menú público muestra solo categorías activas con productos disponibles y oculta las categorías que se quedan sin productos visibles. La administración vive bajo `/admin`.

El checkout permite confirmar el pedido con nombre, teléfono, notas opcionales y pago en efectivo o por transferencia. El total se recalcula en el servidor con los precios vigentes.

La interfaz usa la paleta **thunderbird** (`#ea1f18` como color principal), definida como variables CSS en `src/Slice.Web/wwwroot/app.css`.

## Base de datos

La cadena de conexión de desarrollo está en `src/Slice.Api/appsettings.json`:

```
Server=(localdb)\MSSQLLocalDB;Database=Slice;Trusted_Connection=True;TrustServerCertificate=True
```

Las migraciones `InitialCreate` y `AddOrders` están creadas en `src/Slice.Infrastructure/Persistence/Migrations` y fueron aplicadas manualmente a la base de datos local. La aplicación **no** ejecuta `Migrate()` ni `EnsureCreated()` al iniciar. Para aplicar migraciones, con confirmación expresa:

```powershell
& "C:\Program Files\dotnet\dotnet.exe" tool restore
& "C:\Program Files\dotnet\dotnet.exe" tool run dotnet-ef database update `
    --project src/Slice.Infrastructure `
    --startup-project src/Slice.Api
```

## API

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/products` | Lista paginada de productos |
| `GET` | `/api/products/{id}` | Consulta un producto |
| `POST` | `/api/products` | Crea un producto |
| `PUT` | `/api/products/{id}` | Actualiza un producto |
| `PATCH` | `/api/products/{id}/availability` | Activa o desactiva un producto |
| `GET` | `/api/categories` | Lista categorías |
| `POST` | `/api/categories` | Crea una categoría |
| `PUT` | `/api/categories/{id}` | Actualiza nombre y orden de una categoría |
| `PATCH` | `/api/categories/{id}/active` | Activa o desactiva una categoría |
| `GET` | `/api/menu` | Menú público: categorías activas con productos disponibles |
| `GET` | `/api/orders` | Lista paginada de pedidos con filtro opcional `status` |
| `GET` | `/api/orders/{id}` | Consulta un pedido con sus líneas |
| `POST` | `/api/orders` | Crea un pedido y recalcula precios y disponibilidad |
| `PATCH` | `/api/orders/{id}/status` | Cambia el estado de un pedido |

## Estado y alcance

- Módulo de productos y categorías: implementado en backend y UI web.
- Menú público del cliente: implementado con categorías activas, productos disponibles y carrito respaldado en `localStorage`.
- Pedidos: dominio, persistencia, API y checkout del cliente implementados. La migración `AddOrders` está aplicada en la base local.
- Pagos: efectivo y transferencia disponibles; tarjeta con Stripe pendiente.
- Administración de pedidos en la UI: pendiente.
- Migración inicial: creada y aplicada en la base local de desarrollo.
- Autenticación/autorización: pendiente de decisión; `/admin` es público por ahora.
- UI de administración: primera versión funcional; el diseño se puede refinar en etapas posteriores.
- Sin pruebas de integración contra SQL Server; las pruebas actuales usan fakes.
- El carrito se validó con Chrome headless mediante el protocolo DevTools, sin dependencias de automatización.
