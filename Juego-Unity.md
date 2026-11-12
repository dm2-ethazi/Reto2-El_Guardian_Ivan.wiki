**La Puerta del Castillo** es un minijuego 2D de cifrado César para móvil (Android) y PC. Está en la carpeta [`juego-unity/`](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/tree/main/juego-unity).

Los enemigos avanzan hacia la puerta del castillo con un mensaje cifrado encima. Para derrotarlos hay que descifrar el mensaje y escribirlo antes de que rompan la puerta.

| | |
| --- | --- |
| **Motor** | Unity 6000.3.24f1 |
| **Lenguaje** | C# |
| **Plataformas** | Android y Windows |
| **Idiomas** | Español, inglés y euskera |

## Cómo se juega

- El enemigo más cercano a la puerta es el **objetivo**: aparece con un marco dorado y su mensaje se ve en la barra superior.
- Se escribe el mensaje descifrado y se pulsa **Descifrar**. Si se acierta, el enemigo desaparece. Si se falla, el campo se pone en rojo.
- La **puerta** empieza cada nivel con 100 de vida. Los enemigos que llegan a ella la golpean cada cierto tiempo. Si llega a 0, se pierde el nivel.
- Un nivel se **supera** al resistir hasta que acaba el tiempo.
- Cada nivel tiene una **pista** y una **regla César** de ayuda, que muestra cada letra con su letra cifrada.

## Controles

| Acción | Pantalla táctil o ratón | Teclado (PC) |
| --- | --- | --- |
| Escribir | Abecedario en pantalla, con la Ñ | Letras |
| Borrar | Tecla **Borrar** | Retroceso |
| Enviar | Botón **Descifrar** | Intro |
| Cambiar el desplazamiento de la regla | Botones **+** y **−** | Flechas arriba y abajo |
| Volver al menú desde la partida | Deslizar a la derecha | Arrastrar con el ratón |

## Niveles

| Nivel | Desplazamiento César | Duración | Enemigos |
| --- | --- | --- | --- |
| 1 | 3 | 60 s | Lobos |
| 2 | 5 | 90 s | Lobos |
| 3 | 7 | 120 s | Lobos y espectros |
| 4 | 11 | 140 s | Lobos y espectros |
| 5 | 13 | 180 s | Jefe final: un dragón con jinete |

El **jefe** tiene barra de vida y muere con 4 aciertos. Cada acierto le quita un cuarto de la vida y le da un mensaje nuevo. Al derrotarlo se gana el juego.

## Mapa y progreso

- Desde el menú se abre un **mapa de niveles**. Cada nivel puede estar bloqueado, disponible o superado.
- Superar un nivel desbloquea el siguiente. Los niveles superados se pueden repetir.
- La partida se guarda sola: en el menú aparece **Continuar** con el último nivel jugado.

## Organización del proyecto

```text
juego-unity/Assets/
├── Levels/        Configuración de cada nivel
├── Prefabs/       Enemigos: lobo, espectro y jefe
├── Scenes/        MenuPrincipal, PuertaDelCastillo y MapaNiveles
├── Scripts/
│   ├── Crypto/    Cifrado César
│   ├── Gameplay/  Niveles, enemigos, puerta, progreso y música
│   └── UI/        Menú, mapa, teclado, regla y textos
├── Sprites/       Gráficos en pixel art
└── Tests/         Pruebas EditMode y PlayMode
```

Cada nivel es un archivo de configuración (`LevelConfig`) que se puede cambiar desde el editor de Unity sin tocar código: número de enemigos, velocidad, daño, duración, desplazamiento, pista y mensajes.

## Compilar

En **File → Build Profiles** se elige la plataforma (**Windows** o **Android**) y se pulsa **Build**. Las tres escenas tienen que estar en la lista, con `MenuPrincipal` la primera.

## Más información

- Cifrado César con Ñ explicado en [[Algoritmos de cifrado|Algoritmos-de-cifrado]].
- Pruebas en [[Pruebas e integración continua|Pruebas-e-integración-continua]].
- Detalle completo (física, scripts, cómo modificar el juego y diferencias con la propuesta técnica) en el [README del juego](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/blob/main/juego-unity/README.md).
