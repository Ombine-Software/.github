# Convenciones del Equipo — Ombine Software

Estas reglas aplican a todos los repositorios de la organización salvo que un repo indique lo contrario en su propio `CONTRIBUTING.md`.

---

## Workflow General

### Un issue = una branch = un PR
1. Todo trabajo empieza con un **issue** en el repo correspondiente.
2. Se trabaja en **un solo issue a la vez** por persona.
3. La branch se crea **desde GitHub** usando el botón "Create a branch" del issue → esto linkea automáticamente issue ↔ branch ↔ PR.
4. La branch se crea desde `develop` (o la branch indicada en el issue).
5. Al terminar, se abre PR hacia la branch de la que salió.
6. No se empieza otro issue hasta que el PR del actual esté en review o mergeado.

### Branching Strategy

| Prefijo | Uso | Ejemplo |
|---|---|---|
| `feature/` | Nueva funcionalidad | `feature/cooking-system` |
| `fix/` | Corrección de bug | `fix/hotkey-not-switching` |
| `refactor/` | Reestructura sin cambio funcional | `refactor/inventory-cleanup` |
| `docs/` | Solo documentación | `docs/adr-012` |
| `test/` | Solo tests | `test/cooking-unit-tests` |

**Prohibido:**
- Push directo a `main` o `develop`.
- Branches sin issue asociado (salvo hotfixes críticos con justificación).

### Pull Requests
- Requiere **al menos 1 review** aprobado antes de mergear.
- El autor del PR **no mergea su propio PR** (salvo acuerdo explícito del equipo).
- Título: conciso, < 70 caracteres, en inglés.
- Descripción debe incluir:
  - Resumen de qué se hizo y por qué.
  - Qué se testeó (manual y/o automatizado).
  - `Closes #N` para auto-cerrar el issue.
- Preferir **squash merge** para mantener historial limpio en develop/main.
- Si el PR toca arquitectura, debe haber un ADR asociado.

---

## Commits

Formato: **Conventional Commits** (en inglés).

```
tipo(scope opcional): descripción breve en imperativo

[cuerpo opcional — explica el "por qué", no el "qué"]

[footer opcional — Breaking changes, refs a issues]
```

### Tipos permitidos

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `refactor` | Cambio interno sin efecto externo |
| `docs` | Documentación |
| `test` | Agregar o corregir tests |
| `ci` | Cambios en CI/workflows |
| `chore` | Mantenimiento (deps, configs, limpieza) |
| `perf` | Mejora de performance |

### Reglas
- Descripción en **imperativo** ("add", no "added" ni "adding").
- Primera línea ≤ 72 caracteres.
- Un commit por cambio lógico. No commits gigantes tipo "fix everything".
- No commits vacíos ni WIP en branches que van a PR (hacer squash local antes).

---

## Código

### Idioma
- **Código** (variables, funciones, clases, enums): **inglés** siempre.
- **Documentación** (ADRs, README, comments de contexto, PR descriptions): español o inglés, lo que fluya mejor al autor.
- **Nombres de archivos**: inglés, `snake_case` para scripts, `PascalCase` para scenes/resources si Godot lo requiere.

### GDScript — Estilo

#### Naming
| Elemento | Convención | Ejemplo |
|---|---|---|
| Variables, funciones | `snake_case` | `throw_dir`, `get_potion()` |
| Clases, nodos | `PascalCase` | `PlayerInventory`, `CookingSystem` |
| Constantes | `SCREAMING_CASE` | `THROW_SPEED`, `MAX_POTIONS` |
| Señales | `snake_case`, `sustantivo_verbo_pasado` | `potion_added`, `cook_failed` |
| Exports de config | `snake_case` (Godot convention) | `max_potions`, `throw_speed` |
| Privado | Prefijo `_` | `_cooking_system`, `_cancel_aim()` |

#### Tipado
- Tipado estático **siempre** que sea posible.
- Return types explícitos en todas las funciones.
- Arrays tipados: `Array[Tipo]`.

```gdscript
# ✅ Bien
func get_potion(slot: int) -> PreparedPotion:
var potions: Array[PreparedPotion] = []

# ❌ Mal
func get_potion(slot):
var potions = []
```

#### Estructura de un script
1. `class_name` + `extends`
2. Docstring (##)
3. `signal` declarations
4. `@export` variables (agrupadas con `@export_group`)
5. `@onready` variables
6. `var` (estado interno)
7. `_ready()`, `_process()`, lifecycle
8. Funciones públicas
9. Funciones privadas (`_`)

#### Exports
- `@export` para todo lo configurable desde el inspector.
- `@export_group("Nombre")` para agrupar lógicamente.
- `@onready` para referencias a nodos hermanos/hijos.
- No hardcodear valores que podrían necesitar ajuste — exportarlos.

### Señales — Reglas
- Toda mutación de estado observable **emite señal** (no pollear estado).
- Regla: si necesitás *reaccionar* a un cambio → signal. Si necesitás *leer* un valor en un loop → referencia directa (`@onready`).
- No emitir señales dentro de `_process` salvo que sea estrictamente necesario.
- Conectar señales en `_ready()`.

### Arquitectura de nodos
- Cada nodo tiene **una responsabilidad** (SRP).
- Lógica pura sin side effects → `RefCounted` o `Resource`.
- Lógica que necesita vivir en el tree, emitir señales, o referenciar hermanos → `Node`.
- Nodos de debug se auto-eliminan en producción con:
```gdscript
func _ready() -> void:
    if not OS.is_debug_build():
        queue_free()
        return
```

---

## Testing

### Obligatorio
- Todo feature nuevo incluye tests unitarios (GUT).
- Todo bug fix incluye un test que reproduce el bug antes del fix.
- Los tests corren en CI. Un PR no se mergea con tests rotos.

### Convenciones
- Archivos en `tests/unit/test_<nombre>.gd`.
- Heredar de `GutTest`.
- Naming: `test_<que_describe_el_comportamiento>`.
- Un assert por concepto (no meter 10 asserts que testean cosas distintas en un solo test).
- Usar `before_each()` para setup, `add_child_autofree()` para nodos.
- Para señales usar `watch_signals()` + `assert_signal_emitted_with_parameters()`.

```gdscript
# ✅ Bien
func test_cook_low_skill_reduces_potency():
    ...

# ❌ Mal
func test_cooking():  # demasiado genérico
    ...
```

---

## ADRs (Architecture Decision Records)

### Cuándo crear uno
- Se elige un patrón de diseño no obvio.
- Se descarta una alternativa que alguien podría proponer después.
- Se toma una decisión que afecta múltiples archivos o el futuro del sistema.
- Se introduce una dependencia o herramienta nueva.

### Formato
- Archivo: `docs/architecture/adrs/adr-NNN-nombre-corto.md`
- Estructura obligatoria:
  1. **Estado** (Aceptado / Deprecado / Propuesto)
  2. **Contexto** — por qué surge la decisión
  3. **Alternativas consideradas** — tabla con motivo de descarte
  4. **Decisión** — qué se eligió y cómo funciona
  5. **Consecuencias** — positivas y negativas
- Actualizar `docs/architecture/adrs/README.md` (índice).
- Un ADR no se borra, se marca como "Deprecado" y se referencia el nuevo.

---

## CI / GitHub Actions

- Todo repo debe tener un workflow que corra tests en PR.
- Los workflows van en `.github/workflows/`.
- No mergear con CI rojo salvo justificación documentada en el PR.

---

## Dependencias

- Usar versiones exactas/pinneadas.
- Antes de agregar un addon o dependencia, verificar que esté mantenido y sea necesario.
- Documentar en el PR por qué se agrega.

---

## Revisión de código

### Qué mirar en un review
1. ¿El código hace lo que dice el issue?
2. ¿Tiene tests?
3. ¿Sigue las convenciones de este documento?
4. ¿Los nombres son claros?
5. ¿Hay algo que necesite un ADR y no lo tiene?
6. ¿Se puede simplificar sin perder claridad?

### Cómo dar feedback
- Ser concreto. "Esto podría ser más simple" → "Esto se puede reemplazar con X porque Y".
- Distinguir entre blocker (debe cambiar) y sugerencia (nice to have).
- Si aprobás con comentarios menores, indicar "approve, los comments son opcionales".
