Aplicación de consola para **cifrar y descifrar con Vigenère** mensajes escritos por teclado o archivos de texto. Está en la carpeta [`crypto-python/`](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/tree/main/crypto-python).

| | |
| --- | --- |
| **Lenguaje** | Python 3.14 o superior |
| **Interfaz** | Consola interactiva |
| **Archivos** | `.txt` en UTF-8 |
| **Dependencias para ejecutar** | Solo la biblioteca estándar de Python |

## Qué hace

- Cifra y descifra con una clave formada solo por letras.
- Admite dos entradas: un mensaje escrito a mano o un archivo `.txt`.
- Procesa archivos grandes por bloques, sin cargarlos enteros en memoria, y muestra el progreso.
- Guarda los resultados sin sobrescribir archivos que ya existan.
- Lleva un registro (log) de las operaciones, sin guardar la clave ni el contenido de los mensajes.

## Cómo se usa

Se arranca desde `crypto-python/` con `python main.py`. Aparece este menú:

```text
===== HOGWARTS - CIFRADO VIGENERE =====
1. Cifrar mensaje
2. Descifrar mensaje
0. Salir
======================================
```

Después se elige entre escribir el texto a mano o leerlo de un archivo `.txt`, se introduce la clave y se decide si se guarda el resultado.

Ejemplo:

```text
Texto original: ATTACKATDAWN
Clave:          LEMON
Texto cifrado:  LXFOPVEFRNHR
```

Con `0` se vuelve al paso anterior. Al escribir un mensaje a mano, se vuelve atrás con `:volver`, para que también se pueda cifrar el texto `0`.

## Carpetas de archivos

| Operación | Se lee de | Se guarda en |
| --- | --- | --- |
| Cifrar | `mensajes_desencriptados/` | `mensajes_encriptados/` |
| Descifrar | `mensajes_encriptados/` | `mensajes_desencriptados/` |

Se escribe solo el nombre del archivo, no la ruta. Si falta la extensión `.txt`, el programa la añade.

## Archivos pequeños y grandes

- **Hasta 4 KiB:** se lee entero y se muestra el resultado completo.
- **Más de 4 KiB:** se muestra una vista previa de 500 caracteres. Si se guarda, el archivo se procesa por bloques de 1 Mi de caracteres, y se ven el porcentaje, la velocidad y el tiempo estimado.

El resultado se escribe primero en un archivo temporal y solo se publica cuando todo ha terminado bien. Así no queda nunca un archivo a medias.

## Organización del código

```text
crypto-python/
├── main.py                  Punto de entrada
├── pyproject.toml           Dependencias y configuración de calidad
├── src/vigenere/
│   ├── cipher.py            Algoritmo Vigenère
│   ├── cli.py               Menús y entrada y salida por consola
│   ├── files.py             Lectura, escritura y procesamiento por bloques
│   └── logging_config.py    Configuración del registro
└── tests/                   Pruebas de cada parte
```

## Registros

Se guardan en `crypto-python/logs/vigenere.log`, con rotación al llegar a 1 MiB y 3 copias de respaldo. Nunca incluyen la clave ni el texto de los mensajes.

## Limitaciones

- Solo trabaja con archivos de texto `.txt`, no con imágenes ni otros archivos binarios.
- Solo cambia las letras de la A a la Z. Las tildes, la `ñ`, los números y los signos se quedan como están.
- Vigenère es un cifrado clásico: sirve para aprender, pero no protege información confidencial frente a un atacante actual.

## Más información

- Algoritmo explicado en [[Algoritmos de cifrado|Algoritmos-de-cifrado]].
- Pruebas y calidad en [[Pruebas e integración continua|Pruebas-e-integración-continua]].
- Detalle completo en el [README del módulo](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/blob/main/crypto-python/README.md).
