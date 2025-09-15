> Si un push viola estas reglas, el Arquitecto puede revertir a una versión estable y solicitar cambios.  
> Las reglas se agrupan por categoría.

---

## 1. URLs / Rutas
- **R1.1** Toda ruta debe estar asociada a una **view** (función o class-based).
- **R1.2** Usa **namespaces por app**: `app_name = 'catalog'` y `path(..., name='home')`.
- **R1.3** No mezclar rutas del **usuario** (`/`) con **admin propio** (`/dashboard/`).
- **R1.4** No exponer endpoints de administración en la sección usuario.
- **R1.5** Redirecciones coherentes tras login/logout (ver settings).

## 2. Vistas (Views / Controladores)
- **R2.1** Separar vistas de **usuario** y **admin** (layout distintos).
- **R2.2** Manejar errores con `try/except` y `messages` para feedback.
- **R2.3** Paginación en listados (>20 ítems).
- **R2.4** Usar `login_required` y/o `permission_required` donde aplique.
- **R2.5** Optimizar consultas con `select_related/prefetch_related`.

## 3. Templates (Presentación)
- **R3.1** Toda vista **extiende** `templates/base.html` (usuario) o `templates/dashboard/base.html` (admin).
- **R3.2** Todos los templates son **.html** y usan `{% load static %}` para assets.
- **R3.3** Prohibido lógica compleja; solo control de flujo y filtros.
- **R3.4** Textos UI obtenidos desde `resources/lang/*` (i18n).

## 4. Modelos (Datos)
- **R4.1** Toda relación del diagrama se refleja con FKs y `related_name` (dos accesores).
- **R4.2** Propiedades calculadas como `@property` (sin acceso a red externa).
- **R4.3** Validaciones de dominio en `clean()` o `ModelForm`.
- **R4.4** Indexar campos usados en filtros/búsquedas (slugs, status, FK).
- **R4.5** Migrations obligatorias por cambio de esquema.

## 5. Seguridad
- **R5.1** CSRF activo en formularios; usar `{% csrf_token %}`.
- **R5.2** Permisos por rol para `/dashboard/*`.
- **R5.3** No confiar en datos del cliente; validar todo en servidor.
- **R5.4** Subidas de archivos: limitar tipos/size y almacenar fuera de webroot si es posible.

## 6. Internacionalización
- **R6.1** Todos los textos en `resources/lang/en.json` y `resources/lang/es.json`.
- **R6.2** Exponer traducciones con un `context_processor` (`t['clave']`).
- **R6.3** No hardcodear textos en templates ni vistas.

## 7. Testing y QA
- **R7.1** Tests mínimos de modelo (cálculos y constraints) y vistas críticas.
- **R7.2** PRs deben pasar linters (`black --check`, `flake8`) y tests básicos.
- **R7.3** Pantallazos para cambios de UI.

## 8. Git & Flujo de trabajo
- **R8.1** Issues con criterios de aceptación y responsable.
- **R8.2** Branch por feature y PR hacia `dev`; merge a `main` solo tras revisión.
- **R8.3** Commits semánticos (Conventional Commits).
- **R8.4** Revert inmediato si `main` queda inestable.

---
**Ejemplos esenciales**
- _Top sellers_ debe usar agregaciones en DB (no sumar en Python).
- Toda subida de diseño valida extensión/MIME y tamaño.
- El PDF de factura se genera desde una vista dedicada y no bloquea el request principal si se hace pesado (cola futura).
