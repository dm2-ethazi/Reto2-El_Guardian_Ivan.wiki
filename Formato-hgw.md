`.hgw` es el formato propio de archivo cifrado del proyecto. Lo **crea** la aplicación de escritorio JavaFX y lo **leen** la propia aplicación de escritorio y la aplicación Android.

Esta página resume el formato. La especificación completa, byte a byte, está en [`docs/formato-hgw.md`](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/blob/main/docs/formato-hgw.md).

## Parámetros

| Parámetro | Valor |
| --- | --- |
| Algoritmo | AES-256-GCM |
| Derivación de la clave | PBKDF2-HMAC-SHA-256 |
| Repeticiones de PBKDF2 | 200 000 |
| Longitud de la clave | 256 bits |
| Sal | 16 bytes aleatorios, nueva en cada cifrado |
| Nonce base | 12 bytes aleatorios, nuevo en cada cifrado |
| Etiqueta de autenticación | 16 bytes por trozo |
| Tamaño de trozo | 1 MiB por defecto; se lee de la cabecera |

La contraseña no se guarda en ningún sitio: ni en el archivo ni en las aplicaciones.

## Estructura del archivo

```text
Cabecera (37 bytes)
  "HOG2"             4 bytes    identificador del formato
  versión            1 byte     0x01
  sal               16 bytes    para derivar la clave
  nonce base        12 bytes    para AES-GCM
  tamaño de trozo    4 bytes    bytes de contenido por trozo

Trozos (uno o más, hasta el final del archivo)
  contenido cifrado + 16 bytes de etiqueta
```

El último trozo siempre tiene menos contenido que el tamaño de trozo. Así se sabe dónde acaba el archivo.

## Qué va cifrado dentro

Delante del contenido original va su extensión, para que no se vea desde fuera:

```text
longitud de la extensión   1 byte
extensión                  por ejemplo "png"
bytes del archivo          el contenido original, exacto
```

El nombre original no se guarda, solo la extensión. El usuario elige el nombre al descifrar.

## Qué protege

Cada trozo se cifra por separado y su etiqueta depende de la cabecera, de su posición y de si es el último. Por eso se detecta si alguien:

- cambia la cabecera,
- modifica cualquier byte del contenido,
- cambia trozos de orden,
- quita trozos del final o añade trozos.

En cualquiera de esos casos, o si la contraseña es incorrecta, el descifrado se cancela y no se genera ningún archivo.

## Pasos para descifrar

1. Leer los 37 bytes de la cabecera y comprobar el identificador `HOG2` y la versión.
2. Obtener la clave a partir de la contraseña y la sal.
3. Leer y descifrar los trozos uno a uno. Si falla una etiqueta, cancelar y borrar lo escrito.
4. Al terminar, quitar la extensión del principio y publicar el resultado.

## Diferencia entre las dos aplicaciones

| | Escritorio JavaFX | App Android |
| --- | --- | --- |
| Cifra | Sí, cualquier archivo | No |
| Descifra | Cualquier archivo | Solo imágenes PNG, JPEG y WebP |
