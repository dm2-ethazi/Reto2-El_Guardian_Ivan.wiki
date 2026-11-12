El proyecto se ha desarrollado entre dos personas con Git y GitHub. Esta página explica cómo se organiza el trabajo.

## Ramas

| Rama | Para qué sirve |
| --- | --- |
| `main` | Versiones estables. |
| `develop` | Rama donde se juntan las funcionalidades terminadas. |
| `feature/*` | Nuevas funcionalidades. |
| `fix/*` | Corrección de errores. |
| `docs/*` | Documentación. |

`main` y `develop` están protegidas en GitHub: los cambios solo entran mediante Pull Request y con la aprobación del otro integrante.

```mermaid
flowchart LR
    F["feature/*, fix/*, docs/*"] -- "Pull Request" --> D["develop"]
    D -- "Pull Request con versión estable" --> M["main"]
    M --> R["Release"]
```

## Pasos para hacer un cambio

1. Actualizar `develop`.
2. Crear una rama nueva a partir de `develop`, por ejemplo `feature/nombre-del-cambio`.
3. Hacer los cambios y los commits.
4. Subir la rama a GitHub y abrir una Pull Request hacia `develop`.
5. El otro integrante revisa la Pull Request y, si está bien, se fusiona.
6. Cuando `develop` tiene una versión estable, se fusiona en `main` con otra Pull Request.
7. Sobre `main` se crea la release con su etiqueta de versión y los ejecutables.

## Mensajes de commit

Se escriben en imperativo y empiezan por un prefijo que indica el tipo de cambio. Entre paréntesis se puede añadir la aplicación afectada.

| Prefijo | Uso |
| --- | --- |
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de errores |
| `docs:` | Documentación |
| `test:` | Pruebas |
| `chore:` | Mantenimiento y configuración |

Ejemplos:

```text
feat: implementar cifrado Vigenere
docs(python): actualizar README del modulo Vigenere
```

## Hooks de Git

La carpeta [`.githooks`](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/tree/main/.githooks) contiene dos hooks, que son comprobaciones automáticas en el equipo de cada integrante:

- **pre-commit**: si existe una carpeta `tests` en el directorio desde el que se hace el commit, ejecuta pytest y cancela el commit cuando alguna prueba falla.
- **pre-push**: impide hacer push directamente a `main` o `develop`.

Cada integrante los activa una sola vez, desde la raíz del repositorio:

```bash
git config core.hooksPath .githooks
```

Para comprobar que están activos:

```bash
git config --get core.hooksPath
```

## Organización de tareas

Las tareas se organizan en **GitHub Projects**, con una Issue por funcionalidad. El tablero, sus estados y los gráficos de seguimiento están en [[Planificación y seguimiento|Anexo-Planificación-y-seguimiento]].

## Versiones

Las versiones se publican en [Releases](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/releases), con una etiqueta como `v1.0.0` sobre `main` y los ejecutables de cada aplicación adjuntos.
