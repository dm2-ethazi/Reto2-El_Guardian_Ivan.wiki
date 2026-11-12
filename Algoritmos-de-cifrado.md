El proyecto usa tres algoritmos. Dos son clásicos (César y Vigenère) y sirven para aprender cómo funciona un cifrado. El tercero (AES) es un cifrado actual que protege de verdad la información.

| Algoritmo | Dónde se usa | Qué cifra | Clave |
| --- | --- | --- | --- |
| **César** | App Android y juego Unity | Texto | Un número (desplazamiento) |
| **Vigenère** | Consola Python | Texto | Una palabra |
| **AES-256-GCM** | Escritorio JavaFX (cifra y descifra) y app Android (descifra) | Cualquier archivo | Una contraseña |

## César

Cada letra se sustituye por la que está un número fijo de posiciones más adelante en el abecedario. Al llegar al final se vuelve al principio. Para descifrar se retrocede el mismo número de posiciones.

```text
Texto:           HOLA MUNDO
Desplazamiento:  3
Cifrado:         KROD PXQGR
```

En el proyecto hay **dos versiones**, que no dan siempre el mismo resultado:

| | App Android | Juego Unity |
| --- | --- | --- |
| Abecedario | 26 letras (A–Z) | 27 letras (con la Ñ) |
| La Ñ | No se cambia | Es una letra más del abecedario |
| Mayúsculas y minúsculas | Se conservan | Los mensajes van en mayúsculas |
| Espacios, números y signos | No se cambian | No se cambian |

Por ejemplo, con desplazamiento 3 la `N` se cifra como `Q` en Android y como `P` en Unity, porque en Unity la Ñ cuenta como una posición.

## Vigenère

Es como César, pero el desplazamiento cambia en cada letra según una **palabra clave**. Cada letra de la clave indica cuánto se desplaza la letra del texto que le toca (A = 0, B = 1, C = 2...). Cuando la clave se acaba, se vuelve a empezar.

```text
Texto:    ATTACKATDAWN
Clave:    LEMONLEMONLE
Cifrado:  LXFOPVEFRNHR
```

En la versión de Python:

- La clave solo puede tener letras de la A a la Z.
- Solo se cifran las letras de la A a la Z, y se conservan las mayúsculas y minúsculas.
- Los números, espacios, signos, tildes y la `ñ` no se cambian y no hacen avanzar la clave.

## AES-256-GCM

AES es el estándar actual de cifrado. En el proyecto se usa así:

1. **De la contraseña a la clave.** La contraseña no se usa directamente. Se transforma en una clave de 256 bits con PBKDF2 (200 000 repeticiones) y una **sal** aleatoria. Esto hace muy lento probar contraseñas una a una, y consigue que dos cifrados del mismo archivo con la misma contraseña sean distintos.
2. **Cifrado por trozos.** El archivo se cifra en trozos de 1 MiB, así se pueden cifrar archivos muy grandes con poca memoria.
3. **Comprobación de integridad.** Cada trozo lleva una etiqueta de autenticación. Si la contraseña es incorrecta o alguien ha cambiado un solo byte, el descifrado se cancela y no se genera ningún archivo.
4. **Extensión oculta.** La extensión original del archivo viaja cifrada dentro del resultado.

El resultado es un archivo `.hgw`. Su estructura está en [[Formato .hgw|Formato-hgw]].

## Seguridad de cada uno

| Algoritmo | ¿Protege información real? |
| --- | --- |
| César | No. Solo hay 25 o 26 desplazamientos posibles y se pueden probar todos. |
| Vigenère | No. Se puede romper analizando la frecuencia de las letras. |
| AES-256-GCM | Sí, siempre que la contraseña sea larga y difícil de adivinar. |
