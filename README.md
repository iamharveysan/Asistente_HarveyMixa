# HARVEYMIXA

Agente web del curso **E-Shopper & Metaverso** para guiar la publicación de `index.html` y `avatar.fbx` en GitHub y GitHub Pages.

## Instalación
1. Instala Node.js.
2. En esta carpeta ejecuta `npm install`.
3. Copia `.env.example` como `.env`.
4. Agrega tu `OPENAI_API_KEY` en `.env`.
5. Ejecuta `npm start`.
6. Abre `http://localhost:3000`.

La API key queda solo en el backend. Nunca la pongas en `public/index.html`.

## Publicación
GitHub Pages no puede ejecutar este backend Node.js por sí solo. Para compartir HARVEYMIXA con estudiantes, publícalo en un hosting Node.js y configura allí `OPENAI_API_KEY` como variable de entorno.

## Flujo que enseña
`git init` → `git branch -M main` → `git remote add origin ...` → `git remote -v` → `git add .` → `git status` → commit → push → GitHub Pages.

Incluye soporte para Windows, macOS y errores frecuentes.
