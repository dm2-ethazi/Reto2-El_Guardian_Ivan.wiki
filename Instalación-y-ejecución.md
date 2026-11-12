Hay dos formas de probar el proyecto: descargar los ejecutables ya preparados o arrancar cada aplicación desde el código fuente.

## Opción 1: descargar los ejecutables

Están en la página de [Releases](https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan/releases) del repositorio.

| Archivo | Aplicación | Plataforma | Cómo se usa |
| --- | --- | --- | --- |
| `crypto-python.zip` | Consola Python | Cualquier sistema con Python 3.14 o superior | Descomprimir, entrar en la carpeta y ejecutar `python main.py`. |
| `El_Guardian_Ivan-1.0.0-windows-x64.rar` | Escritorio JavaFX | Windows 64 bits | Descomprimir y abrir el `.exe`. No hace falta instalar Java. |
| `El_Guardian_Ivan-1.0.0-linux-x64.jar` | Escritorio JavaFX | Linux 64 bits con Java 21 | `java -jar El_Guardian_Ivan-1.0.0-linux-x64.jar` |
| `ElGuardianIvan-1.0.0-Android-arm64.apk` | App Android | Android 8.0 o superior | Copiar al móvil, abrir y permitir la instalación. |
| `La_Puerta_del_Castillo-1.0.0-windows-x64.rar` | Juego Unity | Windows 64 bits | Descomprimir y abrir el `.exe`, con la carpeta `_Data` al lado. |
| `La_Puerta_del_Castillo-1.0.0-android-arm64.apk` | Juego Unity | Android 7.1 o superior | Copiar al móvil, abrir y permitir la instalación. |

Para instalar un APK, Android pide permiso para instalar aplicaciones de origen desconocido.

## Opción 2: desde el código fuente

Primero se clona el repositorio:

```bash
git clone https://github.com/dm2-ethazi/Reto2-El_Guardian_Ivan.git
cd Reto2-El_Guardian_Ivan
```

Cada aplicación es un proyecto independiente y se abre por su cuenta.

### Consola Python

Necesita **Python 3.14 o superior**. Desde `crypto-python/`:

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e .
python main.py
```

Para ejecutar también las pruebas se instala con `python -m pip install -e ".[dev]"`.

### Escritorio JavaFX

Necesita el **JDK 21**. Maven no hace falta, porque el proyecto incluye su wrapper. Desde `desktop-javafx/El_Guardian_Ivan/`:

```bash
# Windows
.\mvnw.cmd clean javafx:run

# Linux o macOS
./mvnw clean javafx:run
```

### App Android

Necesita **Android Studio** con el SDK de Android.

1. En Android Studio, **Open** y elegir la carpeta `android-app/`.
2. Esperar a que Gradle sincronice el proyecto.
3. Elegir un emulador o un móvil conectado y pulsar **Run**.

Para generar un APK de pruebas, desde `android-app/`:

```powershell
.\gradlew.bat :app:assembleDebug
```

### Juego Unity

Necesita **Unity 6000.3.24f1**, instalado desde Unity Hub.

1. En Unity Hub, **Add → Add project from disk** y elegir la carpeta `juego-unity/`.
2. La primera vez tarda unos minutos en importar el proyecto.
3. Abrir la escena `Assets/Scenes/MenuPrincipal.unity` y pulsar **Play**.

## Estructura del repositorio

```text
Reto2-El_Guardian_Ivan/
├── crypto-python/            Consola Python (Vigenère)
├── desktop-javafx/
│   └── El_Guardian_Ivan/     Aplicación de escritorio JavaFX (AES)
├── android-app/              Aplicación Android (César y AES)
├── juego-unity/              Minijuego Unity (César)
├── docs/
│   └── formato-hgw.md        Especificación del formato .hgw
├── .github/workflows/        Integración continua con GitHub Actions
└── .githooks/                Hooks de Git del equipo
```

Los pasos completos de cada aplicación están en su página de la wiki y en el README de su carpeta.
