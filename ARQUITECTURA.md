# Jobs Scraper - Arquitectura Completa

## Componentes Implementados

### 1. Backend - Scraping (Playwright)
- **Archivo**: `src/lib/scraper-playwright.ts`
- **Caracteristicas**:
  - Navega Bumeran.com.ar usando Playwright en modo headless
  - Extrae titulo, empresa, ubicacion, descripcion, tipo de trabajo y salario
  - Busca multiples terminos: `node-js`, `nest`, `desarrollador-backend`
  - Filtra automaticamente por `remoto` y `argentina`

### 2. Base de Datos (MongoDB con Mongoose)
- **Archivo**: `src/lib/db.ts`
- **Campos por job**:
  - `title`: string requerido
  - `company`: string requerido
  - `location`: string
  - `description`: string
  - `source`: string
  - `url`: string unico
  - `salary`: string
  - `jobType`: string
  - `createdAt`, `updatedAt`: timestamps automaticos

### 3. API Endpoints
- **GET `/api/jobs`**: obtiene todas las ofertas guardadas
- **GET `/api/jobs?search=NODE`**: busca ofertas por termino
- **POST `/api/scrape`**: dispara el scraping en tiempo real

### 4. Frontend (React + Tailwind)
- **JobCard**: muestra ofertas con badges de ubicacion, tipo, salario y fuente
- **JobGrid**: grid con busqueda en vivo y boton para scrapear

---

## Como Usar

### Opcion 1: Sin MongoDB (desarrollo local)
El servidor funciona sin base de datos. Los jobs se scrapean pero no se persisten.

```bash
npm run dev
# Servidor en http://localhost:3000
```

Haz clic en "Actualizar ofertas" para scrapear en vivo.

### Opcion 2: Con MongoDB (produccion)

#### A. MongoDB Atlas (cloud - recomendado)
1. Crea una cuenta en <https://www.mongodb.com/cloud/atlas>.
2. Crea un cluster gratuito M0.
3. Copia tu connection string desde MongoDB Atlas.
4. Crea o actualiza `.env.local` con tu valor real:

```env
MONGODB_URI=<your-mongodb-atlas-connection-string>
```

#### B. MongoDB local
1. Instala MongoDB desde <https://www.mongodb.com/try/download/community>.
2. Inicia el servicio:

```bash
mongod
```

3. Por defecto conectara a `mongodb://localhost:27017/jobs-scraper`.

### Iniciar y scrapear

```bash
npm run dev
# El servidor estara en http://localhost:3000 o http://localhost:3001
```

En el navegador:
1. Haz clic en "Actualizar ofertas".
2. Espera a que termine el scraping.
3. Veras las ofertas encontradas.
4. Busca por termino en la caja de busqueda.

---

## Arquitectura de Datos

```text
Frontend (React)
  -> JobGrid.tsx
  -> API Endpoints (/api/jobs, /api/scrape)
  -> Backend
     - db.ts
     - scraper-playwright.ts
  -> Bumeran.com.ar
```

---

## Configuracion TypeScript

- **Target**: ES2020
- **Strict Mode**: habilitado
- **Path Aliases**: `@/* -> src/*`

---

## Variables de Entorno

```env
# .env.local
MONGODB_URI=mongodb://localhost:27017/jobs-scraper

# MongoDB Atlas
# MONGODB_URI=<your-mongodb-atlas-connection-string>
```

---

## Performance

- **Cache**: 1 hora (`3600000ms`)
- **Timeout**: 15s para busqueda, 10s por oferta individual
- **Limite**: maximo 24 ofertas por busqueda
- **Concurrencia**: evita scraping multiple simultaneo

---

## Stack Completo

| Componente | Tecnologia |
| --- | --- |
| Frontend | React 18 + TypeScript |
| CSS | Tailwind CSS v4 + styled-jsx |
| Backend | Next.js 16 API Routes |
| Scraping | Playwright |
| DB | MongoDB + Mongoose |
| Build | Turbopack |

---

## Flujo Completo

### 1. El usuario hace clic en "Actualizar ofertas"

```text
Frontend -> POST /api/scrape
```

### 2. El backend inicia scraping

```text
Navegador -> Bumeran.com.ar
  -> extrae URLs
  -> recorre cada oferta
  -> parsea contenido renderizado
  -> guarda en MongoDB si esta disponible
```

### 3. El frontend obtiene ofertas

```text
GET /api/jobs
  -> retorna JSON
  -> renderiza en grid
```

### 4. Busqueda en vivo

```text
Usuario escribe en el buscador
  -> GET /api/jobs?search=TERM
  -> consulta MongoDB con regex
  -> resultados dinamicos
```

---

## Limitaciones Actuales

1. Solo Bumeran: otros sitios requieren parsers especificos.
2. La extraccion puede romperse si cambia el HTML.
3. No hay autenticacion para disparar scraping.
4. El scraping es sincrono; para produccion conviene una job queue.

---

## Proximos Pasos

- [ ] Agregar LinkedIn scraping con login
- [ ] Agregar Computrabajo
- [ ] Agregar ZonaJobs
- [ ] Mover scraping a background jobs
- [ ] Agregar autenticacion
- [ ] Crear dashboard de estadisticas
- [ ] Agregar notificaciones por email
- [ ] Desplegar con MongoDB Atlas configurado via secretos

---

## Troubleshoot

**Error: "MongoDB buffering timeout"**  
No hay conexion a MongoDB. Si `MONGODB_URI` no esta configurado, ignora este error en desarrollo.

**Error: "Encontradas 0 ofertas"**  
Puede deberse a cambios en el HTML de Bumeran, busquedas vacias o timeouts de navegacion.

**Puerto 3000 en uso**  
El servidor usara 3001, 3002, etc.

---

## Documentacion de APIs

### GET /api/jobs

```bash
curl http://localhost:3000/api/jobs
```

### GET /api/jobs?search=NODE

```bash
curl "http://localhost:3000/api/jobs?search=NODE"
```

### POST /api/scrape

```bash
curl -X POST http://localhost:3000/api/scrape
```

Listo: el proyecto queda documentado sin exponer credenciales.
