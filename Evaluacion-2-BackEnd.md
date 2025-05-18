# Evaluación 2 - Backend

## Descripción General

API RESTful desarrollada en Node.js, Express y MySQL para la gestión de usuarios, ofertas laborales, postulaciones y antecedentes académicos/laborales. Pensada para sistemas de reclutamiento y postulación.

---

## Tabla de Contenidos

- [Instalación](#instalación)
- [Configuración](#configuración)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Base de Datos](#base-de-datos)
- [Endpoints Principales](#endpoints-principales)
- [Variables de Entorno](#variables-de-entorno)
- [Notas](#notas)

---

## Instalación

1. Clona el repositorio.
2. Instala las dependencias:
   ```sh
   npm install
   ```
3. Configura el archivo `.env` con los datos de tu base de datos MySQL.
4. Ejecuta el script `database.sql` en tu gestor MySQL para crear la base de datos y tablas.

---

## Configuración

El archivo `.env` debe contener:

```
DB_HOST=localhost
DB_PORT=3306
DB_NAME=evaluacion2
DB_USER=root
DB_PASSWORD=
PORT=3001
```

---

## Estructura del Proyecto

- `app.js`: Archivo principal del servidor.
- `routers/`: Definición de rutas de la API.
- `controllers/`: Lógica de negocio.
- `models/`: Modelos y acceso a la base de datos.
- `database.sql`: Script de creación de la base de datos.
- `.env`: Variables de entorno (no subir a repositorios públicos).

---

## Base de Datos

El modelo relacional incluye las siguientes tablas:

- **Usuario**: Maneja usuarios, roles y estados.
- **OfertaLaboral**: Ofertas laborales publicadas por reclutadores.
- **Postulacion**: Postulaciones de candidatos a ofertas.
- **AntecedenteAcademico**: Historial académico de candidatos.
- **AntecedenteLaboral**: Historial laboral de candidatos.

Consulta el archivo `database.sql` para la definición completa.

---

## Endpoints Principales

### Usuarios

- `GET /api/usuarios/`  
  Listar usuarios

- `POST /api/usuarios/create`  
  Crear usuario

- `PUT /api/usuarios/update`  
  Actualizar usuario

- `DELETE /api/usuarios/remove`  
  Eliminar usuario

- `PUT /api/usuarios/desactiveUser`  
  Desactivar usuario (solo reclutador)

### Ofertas Laborales

- `GET /api/ofertasLaboral/`  
  Listar ofertas

- `POST /api/ofertasLaboral/create`  
  Crear oferta

- `POST /api/ofertasLaboral/crearOfertaReclutador`  
  Crear oferta como reclutador

- `PUT /api/ofertasLaboral/updateOfertaLaboral`  
  Actualizar oferta laboral

### Postulaciones

- `GET /api/postulaciones/`  
  Listar postulaciones

- `POST /api/postulaciones/create`  
  Crear postulación

- `PUT /api/postulaciones/update`  
  Actualizar postulación

- `DELETE /api/postulaciones/remove`  
  Eliminar postulación

- `GET /api/postulaciones/userPostulation`  
  Ver postulaciones de usuario

- `PUT /api/postulaciones/estado-comentario`  
  Actualizar estado/comentario de postulación

### Antecedentes Académicos y Laborales

- CRUD completo en `/api/antecedentesAcademicos` y `/api/antecedentesLaborales`

---

## Notas

- Utiliza pool de conexiones a MySQL.
- Roles y estados definidos como ENUM en la base de datos.
- Prueba los endpoints con Thunder Client, Postman o similar.
