Cada aplicación se comprueba con las herramientas propias de su tecnología.

| Aplicación | Pruebas | Cómo se ejecutan |
| --- | --- | --- |
| Consola Python | pytest, con cobertura mínima del 80 %, Ruff y Black | Automáticamente en GitHub Actions y a mano |
| Escritorio JavaFX | JUnit 5, unos 140 casos | `mvnw test` |
| Juego Unity | Unity Test Framework, en EditMode y PlayMode | Desde el editor o por línea de comandos |
| App Android | Comprobaciones funcionales en un móvil o emulador | A mano |

## Consola Python

Las pruebas están en `crypto-python/tests/`:

| Archivo | Qué comprueba |
| --- | --- |
| `test_cipher.py` | Cifrado, descifrado, validación de claves y continuidad entre bloques. |
| `test_cli.py` | Menús, entrada de datos, guardado, errores, archivos grandes y progreso. |
| `test_files.py` | Nombres de archivo, no sobrescribir, temporales, UTF-8 y espacio en disco. |
| `test_logging.py` | Creación y rotación del registro, y que no aparezcan datos sensibles. |

Desde `crypto-python/`, con las dependencias de desarrollo instaladas:

```bash
python -m pytest tests/ --cov=src.vigenere --cov-branch --cov-report=term-missing --cov-fail-under=80
python -m ruff check .
python -m black --check .
```

En la validación local se superaron **74 pruebas** con una cobertura del **90,77 %**, sin errores de Ruff ni de Black.

## Integración continua con GitHub Actions

El workflow [`python-ci.yml`](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/blob/main/.github/workflows/python-ci.yml) se lanza en cada **push** y en cada **Pull Request**. En un equipo de Ubuntu con Python 3.14.7:

1. Descarga el código e instala las dependencias de desarrollo.
2. Ejecuta las pruebas con pytest y comprueba que la cobertura llega al 80 %.
3. Revisa el código con Ruff.
4. Comprueba el formato con Black.

Si algún paso falla, la Pull Request aparece marcada en rojo.

Se valoró usar **act** para ejecutar el workflow en local con Docker. De momento no se usa, porque las comprobaciones ya se pueden lanzar una a una y añadir Docker complicaría la instalación.

## Escritorio JavaFX

Desde `desktop-javafx/El_Guardian_Ivan/`:

```bash
.\mvnw.cmd test
```

Las pruebas comprueban el cifrado (ida y vuelta, contraseña incorrecta, archivos alterados, cortados, vacíos y de tamaños límite), la validación de nombres, la detección del tipo de archivo, la vista previa y que los registros no muestren datos sensibles. Los resultados quedan en `target/surefire-reports`.

## Juego Unity

Hay dos grupos de pruebas en `juego-unity/Assets/Tests`:

- **EditMode**, rápidas y sin escenas: cifrado César, configuración de niveles, progreso, textos y gestos.
- **PlayMode**, que cargan las escenas y juegan: respuestas, jefe, regla César, puerta, ataques, aparición de enemigos, flujo de niveles, mapa y menú.

Se lanzan desde **Window → General → Test Runner**, con **Run All**.

## App Android

Se comprueba a mano en un móvil o emulador. Los recorridos principales son:

- Descifrar un `.txt` con César, también con desplazamientos 0, 26 y negativos.
- Abrir un `.txt` vacío, mal codificado o demasiado grande, y ver que aparece un aviso.
- Recibir un archivo desde **Compartir**.
- Descifrar un `.hgw` creado con la aplicación de escritorio.
- Escribir una contraseña incorrecta y ver que no se muestra ninguna imagen.
- Guardar y compartir la imagen recuperada.
- Cambiar el idioma y girar el móvil.
