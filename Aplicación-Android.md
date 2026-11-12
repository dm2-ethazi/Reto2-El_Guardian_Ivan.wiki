Aplicación móvil para **consultar y descifrar** información: órdenes de texto cifradas con César e imágenes protegidas con AES. Está en la carpeta [`android-app/`](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/tree/main/android-app).

La aplicación **no cifra**: solo descifra lo que han creado otras partes del proyecto.

| | |
| --- | --- |
| **Lenguaje** | Kotlin |
| **Interfaz** | XML, AndroidX y Material Components |
| **Versión mínima** | Android 8.0 (API 26) |
| **Paquete** | `com.elguardian.ivan` |

## Qué hace

| Función | Descripción |
| --- | --- |
| **Descifrado César** | Lee un `.txt`, aplica el desplazamiento que escribe el usuario y muestra el texto. |
| **Descifrado de imágenes AES** | Abre un `.hgw` creado con la aplicación de escritorio, pide la contraseña y recupera la imagen (PNG, JPEG o WebP). |
| **Recibir archivos** | Acepta archivos enviados desde otras aplicaciones con **Compartir**. |
| **Resultados** | Permite compartir el texto, y ver, guardar o compartir la imagen. |
| **Ajustes** | Idioma (español, euskera o inglés) y confirmación antes de compartir. |

## Cómo se usa

**Descifrar un texto con César**

1. En **Inicio**, entrar en **César**.
2. Pulsar **Examinar** y elegir un archivo `.txt`.
3. Escribir el desplazamiento y pulsar **Descifrar**.

```text
Archivo cifrado:   KROD PXQGR
Desplazamiento:    3
Texto recuperado:  HOLA MUNDO
```

**Descifrar una imagen**

1. En **Inicio**, entrar en **AES** y pulsar **Examinar**.
2. Elegir el archivo `.hgw`.
3. Escribir la misma contraseña que se usó al cifrarlo y pulsar **Descifrar**.
4. En **Resultado**, elegir **Ver imagen**, **Guardar imagen** o **Compartir**.

**Recibir un archivo desde otra aplicación**

Con **Compartir → El Guardián Iván**. Si el archivo es `.txt` se abre César, y si es `.hgw` se abre AES.

## Cómo funciona

```mermaid
flowchart TD
    A["Archivo recibido o seleccionado"] --> B{"Formato"}
    B -->|".txt"| C["Validar texto y desplazamiento"]
    C --> D["Descifrado César"]
    D --> E["Mostrar o compartir el texto"]
    B -->|".hgw"| F["Contraseña y comprobación del formato"]
    F --> G["Descifrado AES-256-GCM por bloques"]
    G --> H["Validar la imagen recuperada"]
    H --> I["Ver, guardar o compartir la imagen"]
```

## Organización del código

| Parte | Responsabilidad |
| --- | --- |
| `ui/MainActivity` | Pantalla de inicio y recepción de archivos compartidos. |
| `ui/CesarActivity` | Elegir el `.txt`, validar el desplazamiento y mostrar el texto. |
| `ui/AesActivity` | Elegir el `.hgw`, pedir la contraseña y descifrar. |
| `ui/ResultActivity` | Ver, guardar y compartir la imagen. |
| `ui/SettingsActivity` | Idioma y confirmación antes de compartir. |
| `crypto/CesarCipher` y `CesarTextValidator` | Algoritmo César y validación de los textos. |
| `crypto/HgwDecryptor` | Lectura y descifrado del formato `.hgw`. |
| `utils/FileUtils` | Nombre y tamaño de los archivos. |

## Seguridad y privacidad

- Usa el selector de archivos de Android, sin pedir permiso para leer todo el almacenamiento.
- No guarda la contraseña.
- Si la contraseña es incorrecta o el archivo se ha modificado, lo detecta y no muestra ningún resultado.
- Las imágenes descifradas se guardan en la caché privada de la aplicación, no en la galería. Guardarlas fuera requiere que el usuario elija el destino.

## Limitaciones

- Solo descifra imágenes PNG, JPEG y WebP dentro de un `.hgw`. Otros tipos de archivo se rechazan.
- Los textos de César pueden ocupar como máximo 2 MiB.
- El César de Android usa el alfabeto de 26 letras, sin Ñ.

## Más información

- Cifrados explicados en [[Algoritmos de cifrado|Algoritmos-de-cifrado]] y [[Formato .hgw|Formato-hgw]].
- Detalle completo en el [README de la aplicación](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/blob/main/android-app/README.md).
