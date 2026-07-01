# UT2004 Silicon Launcher 🚀

Un arrancador nativo para macOS diseñado en **SwiftUI** y **Swift** para ejecutar la versión clásica e histórica (Binario Universal i386/PPC) de **Unreal Tournament 2004** en equipos con procesadores **Apple Silicon (M1, M2, M3, M4, etc.)**.

Dado que los sistemas macOS modernos eliminaron por completo el soporte para aplicaciones de 32 bits, este lanzador actúa como un puente de entorno empaquetado (`.app`), preparando las variables de entorno necesarias y llamando a una capa de traducción de instrucciones para preservar el binario original del juego.

## 🏗️ Arquitectura del Proyecto

El lanzador está estructurado como un paquete nativo de macOS que contiene de forma interna los recursos del juego y el puente de compatibilidad:

```text
UT2004Siliconlauncher.app/
└── Contents/
    ├── MacOS/
    │   └── UT2004Siliconlauncher  # Ejecutable nativo en Swift (ARM64)
    └── Resources/
        ├── launcher.sh            # Script de inicialización y entorno
        ├── UT2004_Original.app/   # El juego original de Mac (i386/PPC)
        └── bridge/                # Traductor de instrucciones y librerías dinámicas
