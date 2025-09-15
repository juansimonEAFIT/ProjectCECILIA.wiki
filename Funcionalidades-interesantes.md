# Funcionalidades interesantes (4)

A continuación se listan las 4 funcionalidades “no CRUD tradicional”, con archivo y **línea exacta** donde inicia la implementación.  
> Tras mergear a `main`, actualiza el enlace permanente (permalink) al archivo en GitHub y la línea.

---

## 1) Búsqueda de productos por nombre
- **Ruta:** `/search/?q=<texto>`
- **Archivo:** `catalog/views.py`
- **Función:** `search(request)`
- **Desde la línea:** `L<NUMERO_LINEA>`  
- **Permalink:** <URL_PERMALINK_VIEWS_PY#LNUM>
- **Notas:** usa `Product.objects.filter(name__icontains=q)` y paginación.

## 2) Top 3 productos más vendidos
- **Ruta:** `/top-sellers/`
- **Archivo:** `catalog/views.py`
- **Función:** `top_sellers(request)`
- **Desde la línea:** `L<NUMERO_LINEA>`
- **Permalink:** <URL_PERMALINK_VIEWS_PY#LNUM>
- **Notas:** agrega por `OrderItem.quantity` y ordena desc, `[:3]`.

## 3) Generar PDF de factura
- **Ruta:** `/orders/<id>/invoice/`
- **Archivo (helper):** `orders/invoices.py`
- **Función:** `render_invoice_pdf(order_id)`
- **Desde la línea:** `L<NUMERO_LINEA>`
- **Permalink:** <URL_PERMALINK_INVOICES_PY#LNUM>
- **Notas:** librería sugerida `weasyprint` o `xhtml2pdf`.

## 4) Top 4 productos más comentados
- **Ruta:** `/top-commented/`
- **Archivo:** `catalog/views.py`
- **Función:** `top_commented(request)`
- **Desde la línea:** `L<NUMERO_LINEA>`
- **Permalink:** <URL_PERMALINK_VIEWS_PY#LNUM>
- **Notas:** requiere `Review` y `annotate(count=Count('review'))`.
