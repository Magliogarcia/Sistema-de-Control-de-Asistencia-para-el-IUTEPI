# 📸 Sistema de Control de Asistencia - IUTEPI

Un moderno sistema de control de asistencia de estudiantes y personal, desarrollado con Python (Flask) y empaquetado como aplicación de escritorio nativa para Windows. El sistema permite el registro de asistencia mediante captura fotográfica (Webcam) para garantizar la seguridad y validación de los accesos.

## ✨ Características Principales

*   📸 **Captura Fotográfica**: Toma de fotos automática al momento de registrar la asistencia (usando tu cámara web).
*   👥 **Control de Accesos**: Registro detallado de entradas y salidas.
*   🔒 **Panel de Administración**: Área segura con contraseña para gestionar usuarios y ver reportes de asistencia.
*   💾 **Base de Datos Local**: Almacenamiento rápido y seguro utilizando SQLite (`iutepi.db`).
*   🖥️ **Aplicación de Escritorio**: Construido sobre tecnología web (Flask + HTML/CSS) pero empaquetado en un instalador/ejecutable nativo (PyInstaller).

## 🛠️ Tecnologías Utilizadas

*   **Backend**: Python 3.x (Framework Flask)
*   **Frontend**: HTML5, CSS3, JavaScript (Captura de cámara por WebRTC)
*   **Base de Datos**: SQLite
*   **Empaquetado**: PyInstaller (Generación de `.exe`)

## 🔐 Acceso al Sistema (Administrador)

Para entrar al panel de administración y ver los reportes o configurar el sistema, utiliza las siguientes credenciales predeterminadas:
*   **Usuario:** `admin`
*   **Contraseña:** `Admin28*`

## 🚀 Instalación y Uso (Desarrollo)

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/TU_USUARIO/Asistencia_IUTEPI.git
   ```
2. **Crear y activar un entorno virtual:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```
3. **Instalar dependencias necesarias:**
   ```bash
   pip install flask
   ```
4. **Ejecutar la aplicación:**
   ```bash
   python app.py
   ```

## 📦 Ejecutable / Instalador
Para usuarios finales, dirígete a la sección de **Releases** de este repositorio para descargar la versión más reciente del sistema (comprimida en un archivo ZIP). Recuerda descomprimir toda la carpeta antes de abrir el programa para que funcione correctamente la base de datos y la cámara.
