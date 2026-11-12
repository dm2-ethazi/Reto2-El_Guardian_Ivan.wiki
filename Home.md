Bienvenido a la wiki de **El Guardián Iván**, el proyecto del Reto 02.

El proyecto permite **cifrar y descifrar información** con tres algoritmos (Vigenère, César y AES) desde cuatro aplicaciones: una de consola en Python, una de escritorio en JavaFX, una app Android y un minijuego en Unity. Todo tiene una ambientación de Hogwarts.

**Autores:** Iván Salazar e Iván Alonso · **Curso:** 2026–2027

## Índice

1. [[Descripción del proyecto|1.-Descripción-del-proyecto]]: qué problema resuelve y cuál es su objetivo.
2. [[Arquitectura del sistema|2.-Arquitectura-del-sistema]]: esquema general, explicación de cada parte y decisiones técnicas.
3. [[Modelo de datos|3.-Modelo-de-datos]]: qué datos maneja el sistema y cómo se relacionan.
4. [[Backend y lógica de cifrado|4.-Backend-y-lógica-de-cifrado]]: operaciones principales, flujo, validaciones, registros y métricas.
5. [[Persistencia de datos|5.-Persistencia-de-datos]]: dónde y cómo se guardan los datos.
6. [[Ejecución del proyecto|6.-Ejecución-del-proyecto]]: requisitos y pasos para arrancarlo y probarlo.
7. [[Demo funcional|7.-Demo-funcional]]: casos principales de uso.
8. [[Problemas y mejoras|8.-Problemas-y-mejoras]]: dificultades encontradas y mejoras pendientes.
9. [[Conclusión|9.-Conclusión]]: qué hemos aprendido y valoración técnica.

**Anexos**

- [[Planificación y seguimiento|Anexo-Planificación-y-seguimiento]]: tablero de tareas, Burn up y gráficos de horas.
- [[Pruebas e integración continua|Anexo-Pruebas-e-integración-continua]]
- [[Flujo de trabajo con Git|Anexo-Flujo-de-trabajo-con-Git]]

## Las cuatro aplicaciones

| Aplicación | Qué hace | Algoritmo | Tecnología |
| --- | --- | --- | --- |
| **Consola Python** | Cifra y descifra mensajes escritos o archivos `.txt`, incluso muy grandes. | Vigenère | Python 3.14 |
| **Escritorio** | Cifra y descifra cualquier archivo con contraseña. Genera archivos `.hgw`. | AES-256-GCM | Java 21 y JavaFX |
| **Android** | Descifra órdenes en `.txt` e imágenes `.hgw` creadas con la aplicación de escritorio. No cifra. | César y AES-256-GCM | Kotlin |
| **Juego Unity** | Minijuego 2D *La Puerta del Castillo*: hay que descifrar los mensajes de los enemigos antes de que rompan la puerta. | César con Ñ | Unity 6 y C# |

## Enlaces

- [Repositorio](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan)
- [Descargas (Releases)](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/releases)
