# Despliegue en Vercel con MongoDB Atlas

Esta aplicacion es Next.js con API routes, MongoDB/Mongoose, JWT y Cloudinary. Para produccion en Vercel no uses MongoDB local ni MongoDB Compass como servidor: Compass sirve para conectarte y revisar la base, pero la base en la nube debe ser MongoDB Atlas.

## 1. MongoDB Atlas

1. Crea un cluster en MongoDB Atlas.
2. Crea un Database User con permisos de lectura/escritura.
3. En Network Access, permite el acceso necesario para Vercel.
   - Opcion rapida para pruebas: `0.0.0.0/0`.
   - Opcion mas segura: configurar una integracion o red privada si tu plan lo permite.
4. Copia el connection string de tipo aplicacion:

```env
MONGODB_URI=mongodb+srv://USUARIO:PASSWORD@CLUSTER.mongodb.net/sistema_pagos_proveedores?retryWrites=true&w=majority
```

5. Para ver la misma base desde MongoDB Compass, pega el mismo URI de Atlas en Compass y conecta.

## 2. Variables en Vercel

En Vercel, abre el proyecto y ve a Settings > Environment Variables. Agrega estas variables para Production y Preview:

```env
MONGODB_URI=
JWT_SECRET=
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

`JWT_SECRET` debe ser largo y unico. No lo subas al repositorio.

## 3. Configuracion del proyecto en Vercel

Framework Preset: Next.js

Build Command:

```bash
npm run build
```

Install Command:

```bash
npm install
```

Output Directory: dejar vacio, Vercel lo detecta para Next.js.

## 4. Validacion local antes de publicar

```bash
npm install
npm run lint
npm run type-check
npm run build
```

## 5. Despliegue

Opcion recomendada:

1. Sube el proyecto a GitHub, GitLab o Bitbucket.
2. Importa el repositorio desde Vercel.
3. Configura las variables de entorno.
4. Ejecuta el primer deploy.

Opcion con Vercel CLI:

```bash
npm i -g vercel
vercel login
vercel link
vercel --prod
```

## 6. Pruebas posteriores

1. Abre `/api/health`. Debe responder `success: true` y `database: connected`.
2. Abre `/login`.
3. Crea o verifica un usuario administrador.
4. Prueba modulos principales: proveedores, solicitudes, nomina, reportes y subida de documentos.
5. Confirma en MongoDB Compass que los documentos se guardan en la base de Atlas.
6. Confirma en Cloudinary que los archivos subidos aparecen en la carpeta configurada.
