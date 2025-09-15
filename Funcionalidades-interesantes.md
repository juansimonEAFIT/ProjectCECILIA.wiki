A continuación se listan las 2 funcionalidades “no CRUD tradicional”, con archivo y **línea exacta** donde inicia la implementación.  

---

## 1) Filtro de pedidos por su estado para perfil de empresa 
- **Ruta:** `/empresa/pedidos/`
- **Archivo:** `/items/views.py`
- **Función:** `pedidos_empresa(request)`
- **Notas:** Para hacer uso de esta funcionalidad se debe estar logeado con una cuenta de usuario tipo Empresa y tener pedidos asignados.

## 2) Generar PDF de factura
- **Ruta:** `/pedido/<pedido_id>/recibo/`
- **Archivo (helper):** `/items/views.py`
- **Función:** `pedido_recibo_pdf(request, pedido_id)`
- **Notas:** Como prerrequisito estar loggeado con una cuenta tipo Cliente, agregar por lo menos 1 item al carrito y darle comprar, automáticamente se generará el recibo de la compra, para descargar inmediatamente o revisar en el historial de compras.

## 3) Sistema completo de filtración de items
- **Ruta:** `/items/`
- **Archivo:** `/items/views.py`
- **Función:** `item_list(request)`
- **Nota:** Permite a cualquier usuario filtrar los ítems disponibles según diferentes criterios como nombre, categoría, precio, color, entre otros.

