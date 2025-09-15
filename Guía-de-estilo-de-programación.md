# Guía de estilo de programación

**Guía adoptada:** PEP 8 + convenciones del ecosistema Django  
**Herramientas recomendadas:** `black`, `isort`, `flake8`, `pytest` (opcional), Conventional Commits

---

## Nomenclatura
- **Clases:** `PascalCase` (`OrderItem`, `DesignRequest`)
- **Funciones y variables:** `snake_case` (`get_top_sellers`, `unit_price`)
- **Constantes:** `UPPER_SNAKE`
- **Archivos y módulos:** `snake_case.py`
- **Ramas Git:** `feat/<area>-<issue>`, `fix/<area>-<issue>`

## Estilo de código
- Máx. línea: **100** caracteres
- Imports: `isort` (stdlib → terceros → locales); no comodines (`from x import *`)
- Comillas: simples `'...'` (consistencia), triples `"""..."""` para docstrings
- **Docstrings** (formato Google) en clases y funciones públicas
- **Typing** recomendado (`list[str]`, `dict[str, Any]`)
- Evita lógica compleja en templates; usa filtros/context processors

## Commits (Conventional Commits)
- Prefijos: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`, `ci:`
- Mensaje en **imperativo** corto + descripción
- Ej.: `feat(orders): generate PDF invoice for order`

## PRs (Pull Requests)
- 1 review obligatorio (Arquitecto o revisor asignado)
- Incluye: _qué cambia_, _por qué_, _cómo probar_, _capturas_ (si UI)
- Sube el issue asociado y marca checklist de QA
- No mezclar refactors grandes con features
