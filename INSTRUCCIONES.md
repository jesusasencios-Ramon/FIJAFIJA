# 📊 Reporte Canal Fija – Instrucciones de Publicación

## ✅ Opción 1: NETLIFY (Recomendada — 3 minutos, GRATIS)

### Paso 1 — Crea tu cuenta
1. Ve a **https://netlify.com**
2. Haz clic en **"Sign up"** → Regístrate con tu email (o con Google)
3. Confirma tu email si te lo piden

### Paso 2 — Sube la carpeta
1. En el panel de Netlify, busca la sección que dice:
   > *"Want to deploy a new site without connecting to Git?"*
2. Verás un recuadro que dice **"Drag and drop your site output folder here"**
3. **Arrastra toda esta carpeta** (`reporte_canal_fija`) a ese recuadro
4. Espera 10-20 segundos

### Paso 3 — Obtén tu URL
- Netlify te dará una URL automática como:
  `https://amazing-name-123456.netlify.app`
- Puedes cambiarla a algo más fácil:
  - Ve a **Site settings → Domain management → Options → Edit site name**
  - Ponle por ejemplo: `reporte-canal-fija`
  - Tu URL queda: `https://reporte-canal-fija.netlify.app` ✅

---

## 🔐 Proteger con contraseña (Opcional pero recomendado)

Como es un reporte interno, puedes agregar contraseña:

1. En Netlify ve a: **Site settings → Access control → Visitor access**
2. Haz clic en **"Password protect this site"**
3. Escribe la contraseña que quieras (ej: `CanalFija2026`)
4. Guarda — ahora cualquiera que entre verá un login primero

---

## 🌐 Opción 2: GITHUB PAGES (También gratis)

### Paso 1 — Crea cuenta en GitHub
- Ve a **https://github.com** → Sign up

### Paso 2 — Crea un repositorio
1. Clic en **"New repository"**
2. Nombre: `reporte-canal-fija`
3. Marca **"Public"** → Create repository

### Paso 3 — Sube los archivos
1. Haz clic en **"uploading an existing file"**
2. Arrastra los 3 archivos de esta carpeta (`index.html`, `netlify.toml`, `404.html`)
3. Clic en **"Commit changes"**

### Paso 4 — Activa GitHub Pages
1. Ve a **Settings → Pages**
2. En "Source" selecciona: **Deploy from branch → main → / (root)**
3. Guarda — en 1-2 minutos tu URL será:
   `https://TU_USUARIO.github.io/reporte-canal-fija`

---

## 📱 Actualizar el reporte el próximo mes

Cuando tengas datos de Mayo:
1. Regenera el `index.html` con los nuevos datos
2. En Netlify: arrastra la nueva carpeta (detecta los cambios automáticamente)
3. O en GitHub: reemplaza el `index.html` con el nuevo

---

## 📞 Archivos en esta carpeta

| Archivo | Descripción |
|---|---|
| `index.html` | El reporte principal (abre esto en el navegador) |
| `netlify.toml` | Configuración de Netlify (no tocar) |
| `404.html` | Página de error personalizada |
| `INSTRUCCIONES.md` | Este archivo |
