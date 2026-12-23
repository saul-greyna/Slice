# FoodPOS — instrucciones para OpenCode

## Contexto del producto
FoodPOS es un sistema de punto de venta y gestión para una pizzería específica. No es un SaaS ni una plataforma de registro abierto para múltiples restaurantes. Se contempla como posibilidad futura la operación de varias sucursales pertenecientes al mismo negocio, pero no se debe implementar esa complejidad ahora sin aprobación.

El producto contempla:
- Menú digital público, mobile-first, en Blazor Web.
- Pedidos digitales y pedidos presenciales por medio del POS.
- Administración desde navegador web y, en una etapa posterior, desde .NET MAUI Blazor Hybrid.
- Gestión de pedidos, cocina, catálogo, pagos, caja, reportes e inventario en etapas.
- C#, .NET 10, SQL Server y Entity Framework Core.
- Una API ASP.NET Core como límite de comunicación entre clientes y servicios de backend.

## Forma de trabajar
- Trabaja por etapas pequeñas, verificables y aprobadas por el usuario.
- Antes de codificar una fase, resume el objetivo, los archivos que planeas tocar y los criterios de aceptación.
- No avances a fases posteriores ni implementes funcionalidades no solicitadas.
- Si una decisión de producto o arquitectura no está documentada, pregunta antes de asumir.
- No diseñes ni programes toda la interfaz de usuario de golpe. UI/UX se definirá mediante etapas específicas.
- No generes proyectos ni código mientras el usuario esté en análisis funcional o diseño conceptual.
- No uses scaffolding masivo ni añadas dependencias sin explicar su utilidad.
- Mantén las soluciones simples, legibles, mantenibles y testeables.

## Arquitectura objetivo
La arquitectura prevista se documenta en `docs/architecture/architecture-overview.md`. Los proyectos objetivo son:
- `FoodPOS.Web`: Blazor Web App; menú digital y administración web.
- `FoodPOS.Api`: ASP.NET Core Web API; endpoints y composición de servicios para clientes.
- `FoodPOS.SharedUI`: Razor Class Library para componentes Razor reutilizables entre Web y MAUI cuando sean apropiados.
- `FoodPOS.Contracts`: DTOs y contratos de comunicación.
- `FoodPOS.Domain`: entidades y reglas de negocio centrales.
- `FoodPOS.Application`: casos de uso, servicios de aplicación y puertos/interfaces.
- `FoodPOS.Infrastructure`: EF Core, SQL Server y adaptadores de persistencia.
- `FoodPOS.Maui`: cliente administrativo nativo futuro; no crearlo hasta que el usuario lo solicite.

## Reglas de dependencias
- `Domain` no depende de los demás proyectos.
- `Application` puede depender de `Domain` y contratos necesarios.
- `Infrastructure` implementa puertos definidos por Application y depende de Domain/Application.
- `Api` compone y expone Application; no contiene reglas de negocio.
- `Web` y `Maui` consumen API para operaciones de backend; no conectan directamente a SQL Server.
- `SharedUI` debe evitar dependencias exclusivas del servidor y no contener acceso directo a la base de datos.
- Evita ciclos de dependencias.
- No compartas entidades de persistencia directamente como DTOs públicos.

## Convenciones técnicas
- Usar C# con nullable reference types habilitados.
- Preferir async/await para operaciones de I/O.
- Aplicar validación explícita y manejo de errores consistente.
- Mantener reglas de negocio fuera de componentes Razor, controladores/minimal endpoints y DbContext.
- Mantener secretos fuera del repositorio; usar User Secrets en desarrollo y variables/secret store en despliegue.
- No asumir autenticación, autorización, facturación fiscal, proveedor de pagos o estrategia de despliegue sin decisión registrada.
- No ejecutar migraciones, cambios destructivos de base de datos, despliegues o comandos con efectos externos sin confirmación expresa.

## Verificación
- Después de cambios de código, ejecutar las pruebas pertinentes y `dotnet build` sobre la solución o proyecto afectado, cuando exista solución compilable.
- Si no se pueden ejecutar pruebas/build, informar claramente la razón.
- No ejecutar validaciones visuales automatizadas con navegador headless (por ejemplo Chrome, Playwright o CDP). La validación visual/UI la realiza el usuario.
- No declarar una tarea completada si no se verificó.
- Mantener documentación de decisiones arquitectónicas en `docs/architecture/decisions/`.

## Entrega de cada etapa
Informar:
1. Qué se implementó.
2. Archivos creados/modificados.
3. Verificaciones realizadas y resultados.
4. Pendientes, limitaciones o decisiones requeridas.
5. Proponer un siguiente paso único, sin ejecutarlo automáticamente.
