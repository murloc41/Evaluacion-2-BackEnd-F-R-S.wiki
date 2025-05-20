# Wiki del Proyecto: Evaluación 2

## Descripción del Proyecto
Este proyecto es una API RESTful desarrollada en Node.js con Express que gestiona información relacionada con usuarios, antecedentes laborales, antecedentes académicos, postulaciones y ofertas laborales. Utiliza una base de datos MySQL para almacenar los datos.

---

## Estructura del Proyecto
El proyecto tiene la siguiente estructura de carpetas y archivos:

.env .gitignore app.js package.json README.md xamp.session.sql .vscode/ settings.json config/ db.js controllers/ ancetecentesLaboralController.js antecedentesAcademicosController.js ofertaLaboralController.js postulacionController.js usuarioController.js models/ antecedentesAcademicos.js antecedentesLaboral.js ofertaLaboral.js postulacion.js usuario.js utilsModels.js routers/ antecedentesAcademicos.js antecedentesLaborales.js index.js ofertaLaboral.js postulacion.js utils/ db.js

---

## Configuración del Entorno
El archivo `.env` contiene las variables de entorno necesarias para la configuración del proyecto:

```properties
DB_HOST=localhost
DB_PORT=3306
DB_NAME=clientefeliz
DB_USER=root
DB_PASSWORD=
PORT=3001

Instalación
Clona el repositorio en tu máquina local.
Instala las dependencias del proyecto: npm install
Configura las variables de entorno en el archivo .env.
