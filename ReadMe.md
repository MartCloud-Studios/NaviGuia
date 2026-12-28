# NaviGuía

Prototipo académico de una aplicación web orientada a facilitar el acompañamiento y la movilidad de personas con discapacidad visual en Cali. El proyecto explora flujos de registro para distintos perfiles y herramientas de accesibilidad.

![Página de inicio de NaviGuía](Frontend/public/NaviGuiaHome.jpeg)

## Funcionalidades

- Registro para personas con discapacidad visual, acompañantes y conductores.
- Inicio de sesión y vistas de perfil.
- Formularios con validaciones; el registro de conductores permite adjuntar documentos.
- Interfaz con modo oscuro y algunas interacciones de voz en el flujo de registro para personas con discapacidad visual. Las funciones de voz dependen del navegador y de los permisos del micrófono.
- Mapa de Cali e información enlazada sobre estaciones y horarios del MIO.

> **Estado:** proyecto académico/prototipo. No está preparado para producción ni para almacenar información personal o documentos reales.

## Tecnologías

- **Frontend:** React, React Router y CSS.
- **Backend:** Node.js, Express y MongoDB con Mongoose.
- **Mapa:** Google Maps incrustado.

## Requisitos

- Node.js y npm.
- MongoDB instalado y en ejecución local.

El backend se conecta a `mongodb://localhost:27017/NaviGuiaApp`, escucha en el puerto `4000` y el frontend espera encontrar la API en `http://localhost:4000`.

## Instalación y ejecución

Clona el repositorio y abre una terminal en la carpeta del proyecto:

```bash
git clone https://github.com/TU-USUARIO/TU-REPOSITORIO.git
cd TU-REPOSITORIO
```

Inicia MongoDB localmente. Luego, en una terminal, instala e inicia el backend:

```bash
cd Backend
npm install
node index.js
```

En otra terminal, desde la carpeta raíz del proyecto, instala e inicia el frontend:

```bash
cd Frontend
npm install
npm start
```

La aplicación estará disponible en [http://localhost:3000](http://localhost:3000). Para detener los procesos, usa `Ctrl+C` en cada terminal.

## Estructura

```text
Backend/   API, rutas, controladores, modelos y conexión a MongoDB
Frontend/  Aplicación React, componentes, formularios y estilos
```

## Antes de publicar

No subas archivos `.env`, credenciales, datos personales ni documentos cargados durante pruebas. Instala las dependencias con `npm install`; no es necesario incluir las carpetas `node_modules`.

En este repositorio, `node_modules` ya está incluido en el seguimiento de Git. Agregarlo a `.gitignore` no basta para quitar archivos que ya están versionados. Antes de publicar, agrega `node_modules/` a `.gitignore` y quita esas carpetas del índice sin borrar tus copias locales:

```bash
git rm -r --cached Backend/node_modules Frontend/node_modules
```
