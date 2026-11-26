# Edumaster — control de capacitaciones
> Etapa anterior (ciclo 3, Java/Spring y MySQL): [Edumaster_ciclo_3](https://github.com/alejo95-svg/Edumaster_ciclo_3).


Aplicación web del ciclo 4 de **Misión TIC 2022** para registrar y consultar capacitaciones de empleados. Proyecto en equipo:

- Diaz Grajales Jose Nolberto
- Gaitán Pardo Iván Alejandro
- Realpe Jonathan
- Silva Silva Yelsin

La idea es tener un registro digital (nombre de la persona, capacitación, duración y fecha) para poder mostrarlo cuando una empresa lo solicite, en lugar de buscar carpetas físicas.

## Stack (el que usa este repositorio)

- Frontend: JavaScript con React y React Bootstrap
- Backend: Node.js con Express
- Base de datos: MongoDB (Mongoose)
- El frontend llama a la API con Axios

En el `package.json` de la raíz también aparecen librerías como `jsonwebtoken`, `passport`, `passport-jwt` y `bcryptjs`, pero **el código actual no las usa**: no hay inicio de sesión ni autenticación.

## Características

- Crear un registro de capacitación (id de usuario, nombres, apellidos, nombre de la capacitación, duración y fecha).
- Listar todos los registros.
- Editar un registro.
- Eliminar un registro (con confirmación).

## Estructura

```text
Edumaster_ciclo_4/
├── .env.example              # URL de la API para el frontend
├── package.json              # Frontend (React)
├── public/
├── src/                      # Pantallas y componentes
│   ├── App.js
│   └── components/
├── backend/
│   ├── .env.example          # URI de MongoDB y puerto
│   ├── index.js              # Servidor Express (puerto 4000)
│   ├── database/db.js        # Configuración de conexión
│   ├── models/Capacitaciones.js
│   └── routes/capacitacion.route.js
└── README.md
```

## Instalación y ejecución

Hace falta Node.js, npm y una instancia de MongoDB (local o Atlas).

1. Clona el repositorio.

2. Frontend — en la raíz del proyecto:

   ```bash
   cp .env.example .env
   npm install
   ```

   El archivo `.env` trae `REACT_APP_API_URL=http://localhost:4000`. Cámbialo solo si el backend corre en otra URL.

3. Backend:

   ```bash
   cd backend
   cp .env.example .env
   npm install
   ```

   Edita `backend/.env` y pon tu `MONGO_URI`. Para MongoDB local puedes dejar:

   ```text
   MONGO_URI=mongodb://127.0.0.1:27017/edumaster
   PORT=4000
   ```

   Si usas Atlas, pega el URI de tu cluster **sin subir el archivo `.env`**.

4. Arranca el backend (desde la carpeta `backend/` o desde la raíz, con `node backend/index.js`):

   ```bash
   cd backend
   node index.js
   ```

   Deberías ver que conectó a MongoDB y al puerto 4000.

5. En otra terminal, en la raíz del proyecto:

   ```bash
   npm start
   ```

   El frontend queda en `http://localhost:3000` (puerto por defecto de React).

Este repositorio **no incluye un archivo SQL**: los datos se guardan en la colección `capacitaciones` de MongoDB. La primera vez que crees un registro, Mongoose crea la colección.

## Notas (partes sin terminar o a tener en cuenta)

- La pantalla de inicio («Certificados de empleados» / consultar por identificación) **no está conectada a la API**: el botón Consultar no busca registros.
- El modelo no guarda la entidad que dictó la capacitación ni si fue formal o informal (eso estaba en el planteamiento original del proyecto).
- No hay usuarios, roles ni inicio de sesión, aunque esas dependencias figuren en el `package.json` de la raíz.
- El diagrama de bloques del README anterior apuntaba a un enlace de OneDrive que ya no funciona; no hay una copia de esa imagen en el repositorio, así que se omitió.
