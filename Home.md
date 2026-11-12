Bienvenido a la wiki de **El Guardián Iván**, el proyecto del Reto 02.

El proyecto permite **cifrar y descifrar información** con tres algoritmos (Vigenère, César y AES) desde cuatro aplicaciones distintas, todas con ambientación de Hogwarts.

**Autores:** Iván Salazar e Iván Alonso · **Curso:** 2026–2027

## Las cuatro aplicaciones

| Aplicación | Qué hace | Algoritmo | Tecnología | Página |
| --- | --- | --- | --- | --- |
| **Consola Python** | Cifra y descifra mensajes escritos o archivos `.txt`, incluso muy grandes. | Vigenère | Python 3.14 | [Módulo Python](Módulo-Python) |
| **Escritorio** | Cifra y descifra cualquier archivo con contraseña. Genera archivos `.hgw`. | AES-256-GCM | Java 21 y JavaFX | [Escritorio JavaFX](Aplicación-de-escritorio-JavaFX) |
| **Android** | Descifra órdenes en `.txt` e imágenes `.hgw` creadas con la aplicación de escritorio. No cifra. | César y AES-256-GCM | Kotlin | [App Android](Aplicación-Android) |
| **Juego Unity** | Minijuego 2D *La Puerta del Castillo*: hay que descifrar los mensajes de los enemigos antes de que rompan la puerta. | César con Ñ | Unity 6 y C# | [Juego Unity](Juego-Unity) |

Las aplicaciones de escritorio, Android y Unity están en español, inglés y euskera. La de consola en Python está en español.

## Cómo encajan

La mayoría de las aplicaciones funcionan por separado. La única conexión entre ellas es el formato **`.hgw`**: la aplicación de escritorio cifra un archivo con AES y la aplicación Android puede descifrarlo si es una imagen.

```mermaid
flowchart LR
    J["Escritorio JavaFX<br/>cifra cualquier archivo"] -- "archivo .hgw" --> A["App Android<br/>descifra imágenes .hgw<br/>y textos César"]
    P["Consola Python<br/>Vigenère"]
    U["Juego Unity<br/>César con Ñ"]
```

## Por dónde empezar

- **Quiero probar las aplicaciones:** [[Instalación y ejecución|Instalación-y-ejecución]].
- **Quiero entender los cifrados:** [[Algoritmos de cifrado|Algoritmos-de-cifrado]] y [[Formato .hgw|Formato-hgw]].
- **Quiero ver cómo se ha comprobado que funciona:** [[Pruebas e integración continua|Pruebas-e-integración-continua]].
- **Quiero saber cómo ha trabajado el equipo:** [[Planificación y seguimiento|Planificación-y-seguimiento]] y [[Flujo de trabajo con Git|Flujo-de-trabajo-con-Git]].

## Enlaces

- [Repositorio](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan)
- [Descargas (Releases)](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/releases)
