# Políticas de ramas

Este documento define la nomenclatura y el flujo de trabajo de ramas para el repositorio `ventaStock`.

## Ramas de ambiente

El proyecto usa tres ramas principales de ambiente:

- `main`: rama estable. Representa el estado listo para producción/liberación.
- `QA`: rama de validación. Recibe cambios aprobados desde `dev` para pruebas de calidad.
- `dev`: rama de integración de desarrollo. Es la base para integrar el trabajo diario.

## Flujo de promoción

El flujo de cambios entre ambientes es:

1. Las ramas de trabajo se crean desde `dev`.
2. Los cambios se integran a `dev` mediante Pull Request (PR).
3. Cuando `dev` está validado para prueba, se promueve a `QA` mediante PR.
4. Cuando `QA` está aprobado, se promueve a `main` mediante PR.

No se debe hacer commit directo en `main`, `QA` ni `dev`; todo cambio entra por PR.

## Nomenclatura de ramas de trabajo

Formato obligatorio:

`<tipo>/<id>-<descripcion-corta>`

Reglas:

- `<tipo>`: indica el tipo de trabajo. Valores permitidos: `feature`, `task`, `bugfix`, `hotfix`.
- `<id>`: identificador obligatorio del ticket/tarea (ejemplo: `123`, `VS-45`).
- `<descripcion-corta>`: resumen breve en minúsculas, separado por guiones, sin espacios ni caracteres especiales.
- Idioma recomendado para la descripción: español o inglés, pero consistente dentro del mismo ticket/equipo.

### Tipos de rama

| Tipo | Uso | Rama base | Destino del PR |
|---|---|---|---|
| `feature` | Nueva funcionalidad | `dev` | `dev` |
| `task` | Tarea técnica o mejora interna | `dev` | `dev` |
| `bugfix` | Corrección de defecto no urgente | `dev` | `dev` |
| `hotfix` | Corrección urgente en producción | `main` | `main` y luego integrar a `QA` y `dev` |

### Ejemplos

- `feature/VS-12-registro-ventas`
- `task/VS-18-configurar-linter`
- `bugfix/VS-27-corregir-total-carrito`
- `hotfix/VS-31-corregir-error-pago`

## Convenciones de Pull Request

- Título claro con ID: `[VS-12] Registro de ventas`.
- Descripción con contexto, cambios realizados y forma de prueba.
- Relacionar el ticket/issue correspondiente.
- Solicitar revisión antes de fusionar.
- Eliminar la rama de trabajo después de fusionar.

## Excepciones y notas

- Los IDs son obligatorios para toda rama de trabajo.
- Si se requiere una convención adicional (por ejemplo `release/`), debe documentarse en este archivo antes de usarse.
- La protección de ramas en GitHub (reglas de aprobación, checks obligatorios, bloqueo de force-push) se configura en el repositorio remoto y complementa esta política.
