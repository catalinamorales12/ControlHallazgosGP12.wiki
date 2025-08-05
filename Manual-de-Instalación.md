Manual de instalación

Este manual explica cómo instalar y ejecutar la aplicación Control de Hallazgos en GP12 en un entorno local para pruebas o desarrollo.

Requisitos previos

- Tener instalado Git  
- Servidor de Aplicación: Apache Tomcat 9
- Servidor Web: Integrado en Tomcat
- Base de Datos: PostgreSQL (instancia en la nube)
- IDE: Visual Studio Code
- Sistema Operativo recomendado: Windows 11

1. Clonar el repositorio
   ```bash
   git clone https://github.com/catalinamorales12/ControlHallazgosGP12.git
- Importar el proyecto en tu IDE
- Abre tu IDE y selecciona “Importar proyecto”.
- Elige el tipo de proyecto.
- Espera a que se descarguen las dependencias.
- Configurar la base de datos
- Crea una base de datos llamada gp12_hallazgos.
- Actualiza el archivo de configuración con tus credenciales.
- Ejecutar la aplicación
- Desde tu IDE, ejecuta la clase principal.
- La app debería iniciar en http://localhost:8080 (ajusta según tu configuración).

