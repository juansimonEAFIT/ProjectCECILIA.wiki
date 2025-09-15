# Cecilia – E-commerce de camisetas y hoodies personalizados

**Framework:** Django 4 (Python) – Arquitectura MVT  
**BD:** SQLite3 (migrations activas)  
**Áreas clave:** catálogo, personalización (upload/IA), carrito/pedidos, integración manufacturera, panel admin propio

---

## Descripción breve
**Cecilia** es un e-commerce donde el usuario final puede comprar camisetas y hoodies personalizados:
- Subiendo su propio diseño (archivo).
- Generando un diseño con **IA** desde la app.
Cuando se confirma la compra, el pedido se envía automáticamente a una **empresa manufacturera** para producción y despacho.

---

## Integrantes del equipo
> Actualiza con los nombres reales y usuarios de GitHub.

| Rol         | Nombre                     | Usuario GitHub     |
|-------------|-----------------------------|--------------------|
| Arquitecto  | Juan Simón Ospina Martinez                | @juansimonEAFIT        |
| Desarrollador        | Thomas Buitrago Uribe                   | @thomasSC0607        |
| Desarrollador      | Sebastian Durán Fernandez                    | @sduranf         |

---

## Navegación del Wiki
- ➤ **[Entregable](Entregable)**  
- ➤ **[Diagramas](Diagramas)**
- ➤ **[Guía de estilo de programación](Guía-de-estilo-de-programación)**  
- ➤ **[Reglas de programación](Reglas-de-programación)**  
- ➤ **[Funcionalidades interesantes](Funcionalidades-interesantes)**  
- ➤ **[Pantallazos](Pantallazos)**

---

## Repositorio
- **Repositorio:** (https://github.com/juansimonEAFIT/ProjectCECILIA.git)  

---

## Secciones de la app (rutas)
- **Usuario final:** `/` (catálogo, búsqueda, carrito, checkout, seguimiento)  
- **Autenticación:** `/accounts/login/`, `/accounts/register/`, `/accounts/logout/`  
- **Panel Admin (propio):** `/dashboard/`  
- **Admin Django:** `/admin/`

---

## Estado actual (resumen)
- [ ] Repo creado y proyecto Django publicado  
- [ ] Login funcional  
- [ ] Apps base creadas (accounts, catalog, designs, orders, dashboard, manufacturer, core)  
- [ ] Migrations ejecutadas / datos ficticios cargados  
- [ ] 4 funcionalidades interesantes implementadas
