Aplicación de escritorio para **cifrar y descifrar cualquier archivo con contraseña** usando AES-256-GCM. Está en la carpeta [`desktop-javafx/El_Guardian_Ivan/`](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/tree/main/desktop-javafx/El_Guardian_Ivan).

Todo se hace en el propio equipo: la aplicación no se conecta a ningún servidor y la contraseña no se guarda en ningún sitio.

| | |
| --- | --- |
| **Lenguaje** | Java 21 |
| **Interfaz** | JavaFX (FXML y CSS) |
| **Compilación** | Maven, con wrapper incluido |
| **Sistemas** | Windows y Linux |

## Qué hace

- **Cifra** cualquier archivo (textos, imágenes, documentos, vídeos) y crea un contenedor `.hgw`. El original no se borra.
- **Descifra** un `.hgw` y recupera el archivo original con su extensión.
- Muestra una **vista previa** si el resultado es una imagen o un texto.
- **Detecta errores**: si la contraseña es incorrecta o el `.hgw` está dañado o modificado, avisa y no genera ningún archivo.
- Trabaja con **archivos grandes** por trozos de 1 MB, así que la memoria usada no depende del tamaño.
- Está en **castellano, inglés y euskera**.
- Es **accesible**: atajos de teclado, pistas con la tecla Alt, foco visible y textos para lectores de pantalla.

## Cómo se usa

**Cifrar**

1. Ir a **Cifrar** y pulsar **Examinar...** para elegir el archivo.
2. Escribir una contraseña larga.
3. Revisar el nombre y la carpeta de salida y pulsar **Cifrar archivo**. Se crea un `.hgw`.

**Descifrar**

1. Ir a **Descifrar** y elegir el archivo `.hgw`.
2. Escribir la misma contraseña que se usó al cifrar.
3. Pulsar **Descifrar archivo**.

Si se olvida la contraseña, el archivo no se puede recuperar.

## Atajos de teclado

| Atajo | Acción |
| --- | --- |
| Ctrl+1 / 2 / 3 / 4 | Ir a Inicio, Cifrar, Descifrar y Ajustes |
| F1 | Abrir la ayuda |
| Ctrl+O | Elegir el archivo |
| Intro | Cifrar o descifrar |
| Esc | Cerrar la ventana de aviso |
| Alt (pulsar y soltar) | Mostrar las pistas de teclado sobre cada control |

## Cómo está hecha

Cada pantalla es un archivo **FXML** (la vista) con su **controlador** en Java, y los estilos están en un único CSS.

```text
src/main/java/el_guardian_ivan/desktop/
├── GuardianApp.java    Arranque: ventana, estilos, fuentes e iconos
├── Launcher.java       main() para el .jar único y el .exe
├── controller/         Controladores de cada pantalla
├── crypto/             AesFileCipher: cifrado y descifrado del formato .hgw
├── files/              Validación de nombres, tamaños, tipos y vista previa
├── i18n/               Idioma actual y textos traducidos
├── logging/            Enmascarado de datos sensibles en los registros
├── navigation/         Cambio entre pantallas
└── ui/                 Escalado de la interfaz según la ventana
```

El cifrado se ejecuta en un hilo aparte para que la ventana no se quede bloqueada, y la contraseña se borra de memoria al terminar.

## Registros

La aplicación escribe sus registros en consola y en un archivo:

- Windows: `%LOCALAPPDATA%\ElGuardianIvan\logs\guardian.log`
- Linux: `~/.local/share/ElGuardianIvan/logs`

Nunca se registran la contraseña, el contenido de los archivos, la clave, ni el nombre o la ruta de los archivos.

## Ejecutables

Desde `desktop-javafx/El_Guardian_Ivan/`:

```bash
.\mvnw.cmd -Pfatjar clean package
```

Genera un `.jar` único y, en Windows, un `.exe` con su propio Java. Hay que generarlo en cada sistema, porque cada ejecutable lleva el JavaFX de ese sistema.

## Más información

- Cifrado explicado en [[Algoritmos de cifrado|Algoritmos-de-cifrado]] y en [[Formato .hgw|Formato-hgw]].
- Pruebas en [[Pruebas e integración continua|Pruebas-e-integración-continua]].
- Detalle completo, problemas frecuentes y créditos en el [README de la aplicación](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/blob/main/desktop-javafx/El_Guardian_Ivan/README.md).
