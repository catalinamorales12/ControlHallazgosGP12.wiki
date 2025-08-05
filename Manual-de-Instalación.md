Manual de instalación

Este manual explica cómo instalar y ejecutar la aplicación Control de Hallazgos en GP12 en un entorno local para pruebas o desarrollo.

Requisitos previos

- Tener instalado Git  
- Tener instalado Java (versión 11 o superior)  
- Tener un IDE como IntelliJ IDEA o Eclipse  
- Tener acceso a una base de datos (por ejemplo, MySQL)  
- Tener Maven configurado (si el proyecto lo usa)

Pasos para instalar

1. Clonar el repositorio
   ```bash
   git clone https://github.com/catalinamorales12/ControlHallazgosGP12.git
- Importar el proyecto en tu IDE
- Abre tu IDE y selecciona “Importar proyecto”.
- Elige el tipo de proyecto (por ejemplo, Maven).
- Espera a que se descarguen las dependencias.
- Configurar la base de datos
- Crea una base de datos llamada gp12_hallazgos.
- Actualiza el archivo de configuración con tus credenciales (por ejemplo, en application.properties o config.yml).
- Ejecutar la aplicación
- Desde tu IDE, ejecuta la clase principal (por ejemplo, Main.java o Application.java).
- La app debería iniciar en http://localhost:8080 (ajusta según tu configuración).

