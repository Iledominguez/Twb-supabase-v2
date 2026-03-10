# TWB Talent Apps — Herramientas con IA

Plataforma de herramientas para reclutamiento con IA. Deploy en Vercel.

## Arquitectura

```
twbtalent.com          → Webflow (sitio de marketing)
app.twbtalent.com      → Vercel (este proyecto — herramientas)
```

## Herramientas incluidas

| Herramienta | Ruta | Estado |
|---|---|---|
| 🎯 RolePro | `/rolepro` | Activo |
| 🤝 HireAlign AI | `/hirealign` | Activo |
| 🔍 Boolean Search | `/boolean-search` | Activo |
| ⚙️ Process Builder | `/process-builder` | Beta |

---

## Deploy en Vercel (paso a paso)

### 1. Subir código a GitHub

```bash
git init
git add .
git commit -m "TWB Talent Apps — primera versión"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/twb-apps.git
git push -u origin main
```

### 2. Conectar con Vercel

1. Ve a [vercel.com](https://vercel.com) → New Project
2. Importa tu repositorio de GitHub
3. Vercel detecta Vite automáticamente — no cambies nada
4. Click **Deploy**

### 3. Agregar variables de entorno en Vercel

En tu proyecto en Vercel → **Settings → Environment Variables**:

| Variable | Valor |
|---|---|
| `VITE_ANTHROPIC_API_KEY` | `sk-ant-...` (tu API key de Anthropic) |
| `VITE_MARKETING_URL` | `https://twbtalent.com` |

⚠️ **IMPORTANTE**: La API key de Anthropic NUNCA debe estar en el código ni en GitHub.

### 4. Configurar dominio personalizado

En Vercel → **Settings → Domains** → Agrega `app.twbtalent.com`

En Webflow → **Site Settings → Custom domains** → El dominio principal `twbtalent.com` apunta ahí.

### 5. Configurar CORS en Webflow

Para que los botones de Webflow puedan abrir las apps de Vercel,
agrega links normales en Webflow que apunten a `https://app.twbtalent.com/rolepro` etc.

---

## Desarrollo local

```bash
# Instalar dependencias
npm install

# Crear variables de entorno locales
cp .env.example .env.local
# Edita .env.local y agrega tu API key

# Correr en desarrollo
npm run dev
# Abre http://localhost:5173
```

---

## Agregar nueva herramienta

1. Crea `src/tools/mi-herramienta/MiHerramienta.jsx`
2. Agrega la ruta en `src/App.jsx`
3. Agrega la card en `src/pages/Dashboard.jsx`
4. Commit y push → Vercel hace deploy automático

---

## Seguridad — Llamadas a la API de Anthropic

Las llamadas actuales van directo desde el frontend (client-side). 
Para producción con usuarios externos, considera agregar una **Vercel Serverless Function** 
como proxy para proteger tu API key:

```
/api/chat.js  →  Llama a Anthropic con la key del servidor
```

Esto es opcional mientras las herramientas sean solo para uso interno tuyo.

---

## Soporte

Ile Domínguez · TWB Talent · Mérida, Yucatán
