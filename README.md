# Barley Skills - Plataforma de Estudio Virtual

Este proyecto es una plataforma virtual completa (Frontend en Angular + Backend Express con SQLite) preparada para ser desplegada en [Railway](https://railway.app). 

## Arquitectura

- **Frontend (SPA)**: Angular 21 (vía AOT) compilado y optimizado para producción.
- **Backend (API)**: Servidor Node.js con Express, que expone todos los endpoints bajo la ruta `/api` y proporciona un fallback para la SPA (Angular) para el resto de rutas. 
- **Base de Datos**: Base de datos SQLite alojada persistentemente (cuando se despliega a Railway o Render).
- **Almacenamiento de Archivos**: Almacenamiento integrado con *Multer* para imágenes y PDFs.

*Nota de Experto:* Angular 21 trae su propio "App Engine" de Node. Se optó por utilizar el empaquetador oficial de `@angular/ssr` (que crea un `server.mjs` totalmente empaquetado en `dist/app/server/server.mjs`) en lugar del comando obsoleto `tsc src/server.ts --outDir dist`. Esta solución es mucho más robusta y asegura compatibilidad nativa con dependencias, polyfills de Node e inyección de contexto.

## Estructura de carpetas

```text
project-root/
│
├─ src/
│   ├─ db/            <-- Lógica base de datos SQLite y seed de 12 cursos
│   ├─ server.ts      <-- Backend unificado (Express)
│   └─ app/           <-- Código fuente Angular (SPA)
│
├─ dist/              <-- Generado de manera automática al hacer 'npm run build'
│   └─ app/           <-- 'browser/' tiene HTML y 'server/' tiene el server empaquetado de node
├─ uploads/           <-- Archivos en desarrollo local
├─ data/              <-- Directorio persistente de Railway (/data)
├─ package.json
├─ angular.json
└─ README.md
```

## Seed de Datos

Al desplegar en el servidor (o inicializar localmente), la aplicación verifica si la tabla de `cursos` en SQLite está vacía. En caso afirmativo, automáticamente inyectará de forma nativa los **12 cursos técnicos requeridos**, cada uno contando con: 
- Descripción, duración y categoría predefinida.
- Imágenes profesionales aleatorias desde Unsplash.
- Módulos, contenidos de inducción en Video.
- Exámenes con sus respectivas preguntas pre-sembradas.

## Guía de Despliegue en Railway

**Railway** necesita saber cómo contruir y arrancar tu aplicación.

1. Conecta tu repositorio de GitHub a un nuevo proyecto en Railway.
2. En la configuración de tu entorno, en **Variables**, añade:
   - `RAILWAY` = `true` 
    *(Railway ya expone `PORT`, el backend usará este puerto)*
3. Agrega un **Storage Volume**:
   - Monta tu volumen y configúralo en la ruta del servicio de Railway: `/data`. 
   *(Esto previene que tus archivos cargados y la base de datos se borren cada que re-despliegas).*
4. En **Settings > Build**, asegúrate de que el **Build Command** sea:
   - `npm install && npm run build`
5. En **Settings > Start**, verifica que el **Start Command** sea:
   - `npm run start`

¡Listo! Tu Servidor y tu Frontend conviven en la misma aplicación y responderán al dominio enrutado por Railway.
# Barley
