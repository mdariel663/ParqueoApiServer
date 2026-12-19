# ParqueoApiServerExamen

Implementacion de un backend para el sistema de parqueo de vehiculos.

## Requisitos

- Node.js 20
- npm
- MySQL
- MongoDB
- TypeScript (incluido como dependencia de desarrollo)

## Instalación

1. Clonar el repositorio en tu computadora.
2. Abrir una terminal en la carpeta del repositorio.
3. Ejecutar el siguiente comando para instalar las dependencias necesarias:

```bash
npm install
```

## Configuracion

1. Crear el archivo de entorno a partir de la plantilla:

```bash
cp .env.example .env
```

2. Ajustar las variables utilizadas por el código. La plantilla incluye las conexiones
   MySQL y MongoDB:

```dotenv
PORT_SERVER=8000
DB_HOST_MYSQL=localhost
DB_USER_MYSQL=api_user
DB_PASSWORD_MYSQL=api_password
DB_NAME_MYSQL=apiParqueo
DB_PORT_MYSQL=3306
URI_MONGODB=mongodb://localhost:27017
DB_MONGODB=ParqueoApiLog
COLLECT_NAME_MONGODB=log
TOKEN_KEY='tu-clave-secreta'
```

3. Inicializar MySQL con el script incluido:

```bash
mysql -u root -p < setupDB.sql
```

El script crea el usuario `api_user`, la base `apiParqueo`, las tablas y los
procedimientos almacenados. Si usas otro usuario, modifica `DB_USER_MYSQL` y
`DB_PASSWORD_MYSQL` en `.env` para que correspondan a una cuenta con acceso a esa base.

# Ejecucion

Para desarrollo, con reinicio automático:

```bash
npm run dev
```

Para ejecutar la compilación:

```bash
npm run build
npm start
```

El servidor exige conexiones disponibles a MySQL y MongoDB antes de aceptar solicitudes.
Por defecto escucha en `http://localhost:8000`.

## Comandos de desarrollo

```bash
npm test       # ejecutar las pruebas con Jest
npm run lint   # revisar el código con ESLint
npm run build  # compilar TypeScript a dist/
```

## Documentación

La documentación del API se encuentra disponible en el archivo `docs/API_DOCS.md`.

La gestion de session para postman esta automatizada. Luego de iniciar session el empieza a obtener el token de respuesta para las proximas peticiones

# Posibles errores

Si aparece `Access denied` al conectar MySQL, verifica que:

- El usuario configurado en `DB_USER_MYSQL` exista y tenga acceso a `apiParqueo`.
- `DB_PASSWORD_MYSQL` coincida con la contraseña de ese usuario.
- `DB_HOST_MYSQL` y `DB_PORT_MYSQL` apunten al servidor MySQL correcto.
- El script `setupDB.sql` se haya ejecutado desde una cuenta con permisos suficientes.

Puedes volver a crear el entorno local ejecutando:

```bash
mysql -u root -p < setupDB.sql
```

Si MongoDB no está disponible, el servidor no se iniciará. Comprueba que el servicio
MongoDB esté activo y que `URI_MONGODB` sea válido.
