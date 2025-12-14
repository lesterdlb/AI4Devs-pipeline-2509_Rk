# Herramientas utilizadas: Gemini Pro y Claude Code

> Primero probe con Gemini Pro, pero no dio los mejores resultados

# Prompt # 1:

Tomando la descripción del ejercicio en @Contexto.md:

1. ¿Las instrucciones del @README.md para crear una instancia de E2C en AWS son correctas?
2. ¿Cómo sería una pipeline para resolver este ejercicio? El requisito de levantar la pipeline cada vez que se realiza un pull request no me parece correcto, pero forma parte del ejercicio. ¿Cómo se podría mitigar cualquier problema con respecto a esto?
3. El enunciado del ejercicio indica únicamente una pipeline para el backend. ¿Qué recomiendas si también se quisiera incluir el frontend?

# Respuesta Prompt # 1:

```console
Aquí tienes las respuestas detalladas a tus preguntas basándome en los archivos proporcionados y buenas prácticas de DevOps:

  1. ¿Son correctas las instrucciones del README para crear la instancia EC2?

  En términos generales, sí, son funcionales, pero tienen puntos de mejora y obsolescencia:

   * Node.js 16.x (Obsoleto): El comando curl -sL https://rpm.nodesource.com/setup_16.x | sudo bash - instala Node.js 16, que ya ha llegado al final de su vida útil (EOL). Deberías
     considerar usar Node 18 o 20 (setup_18.x o setup_20.x) a menos que el proyecto tenga una dependencia estricta con la versión 16 en el package.json.
   * Permisos de Seguridad: La instrucción sugiere abrir el puerto 8080 (backend) y 80 (frontend/nginx) a 0.0.0.0/0 (todo el mundo). Para un ejercicio está bien, pero en producción es un
     riesgo de seguridad.
   * Gestor de Paquetes: Las instrucciones asumen una distribución basada en RedHat/CentOS (yum) al mencionar Amazon Linux 2. Si eliges Ubuntu (como sugiere la opción), los comandos
     cambiarían a apt-get.
   * Falta de Configuración de Nginx: Te dicen que instales Nginx, pero no explican cómo configurarlo como Proxy Inverso para que redirija el tráfico del puerto 80 al 3010 (backend) o
     sirva los estáticos del frontend.

  2. Diseño del Pipeline y Mitigación de Despliegues Excesivos

  El requisito de desplegar en cada push de un PR puede saturar el servidor y generar conflictos si hay múltiples commits rápidos.

  Estrategia de Pipeline (`.github/workflows/pipeline.yml`):

  Para cumplir con el requisito "push a una rama con un PR abierto", en GitHub Actions se utiliza el evento pull_request con los tipos opened y synchronize.

  Mitigación: `concurrency`

  Para evitar que múltiples despliegues se solapen o que se despliegue código viejo mientras uno nuevo está en cola, usa la propiedad concurrency. Esto cancelará automáticamente cualquier
  ejecución anterior del mismo workflow en la misma rama si llega un nuevo push.

    1 name: CI/CD Pipeline
    2
    3 on:
    4   pull_request:
    5     types: [opened, synchronize, reopened]
    6     branches: [main, master] # O la rama base que uses
    7
    8 # MITIGACIÓN CLAVE:
    9 concurrency:
   10   group: ${{ github.workflow }}-${{ github.ref }}
   11   cancel-in-progress: true
   12
   13 jobs:
   14   test-backend:
   15     runs-on: ubuntu-latest
   16     steps:
   17       - uses: actions/checkout@v4
   18       - name: Setup Node
   19         uses: actions/setup-node@v4
   20         with:
   21           node-version: '18'
   22       - name: Install Dependencies
   23         run: cd backend && npm ci
   24       - name: Run Tests
   25         run: cd backend && npm test
   26
   27   build-backend:
   28     needs: test-backend
   29     runs-on: ubuntu-latest
   30     steps:
   31       - uses: actions/checkout@v4
   32       - name: Install & Build
   33         run: |
   34           cd backend
   35           npm ci
   36           npm run build
   37       - name: Archive Artifacts
   38         uses: actions/upload-artifact@v4
   39         with:
   40           name: backend-build
   41           path: |
   42             backend/dist
   43             backend/package.json
   44             backend/package-lock.json
   45             backend/prisma
   46
   47   deploy:
   48     needs: build-backend
   49     runs-on: ubuntu-latest
   50     steps:
   51       - uses: actions/download-artifact@v4
   52         with:
   53           name: backend-build
   54           path: backend-dist
   55       - name: Deploy to EC2
   56         uses: appleboy/scp-action@master
   57         with:
   58           host: ${{ secrets.EC2_INSTANCE }}
   59           username: ec2-user
   60           key: ${{ secrets.AWS_ACCESS_KEY }} # Nota: Usualmente aquí va la Key .pem, no el Access Key de IAM
   61           source: "backend-dist/*"
   62           target: "/home/ec2-user/app"
   63       - name: Restart PM2
   64         uses: appleboy/ssh-action@master
   65         with:
   66           host: ${{ secrets.EC2_INSTANCE }}
   67           username: ec2-user
   68           key: ${{ secrets.AWS_ACCESS_KEY }} # Misma nota sobre la Key PEM
   69           script: |
   70             cd /home/ec2-user/app/backend-dist
   71             npm install --production
   72             npx prisma migrate deploy
   73             pm2 restart all || pm2 start dist/index.js --name "backend"

  Nota sobre secretos: El README pide AWS_ACCESS_ID y AWS_ACCESS_KEY, pero para conectarse por SSH (scp-action / ssh-action) necesitas la Clave Privada (.pem) del par de claves que creaste
  al lanzar la EC2. Deberías guardar el contenido del archivo .pem en un secreto llamado EC2_SSH_KEY.

  3. Recomendación para incluir el Frontend

  Si quisieras incluir el frontend en el pipeline, tienes dos caminos principales:

  Opción A: Servir desde el mismo EC2 (Monolito)
  Es lo más sencillo dada la arquitectura actual del ejercicio.

   1. Job de Build Frontend: Añade un job que haga npm install y npm run build en la carpeta frontend.
   2. Artifact: Sube la carpeta frontend/build como artefacto.
   3. Deploy: Copia la carpeta build al servidor (ej. /var/www/html/talent-app).
   4. Nginx: Configura Nginx en el EC2 para que sirva los archivos estáticos de esa carpeta en el puerto 80 y haga proxy_pass al puerto 3010 para las llamadas a /api.

  Opción B: S3 + CloudFront (Cloud Native - Recomendado profesionalmente)
  Desacopla el frontend del servidor de aplicaciones.

   1. Job de Build: Igual que arriba.
   2. Deploy: Usa la CLI de AWS en el pipeline para subir el contenido de frontend/build a un bucket de S3 configurado como sitio web estático.
   3. Ventaja: No consumes CPU de tu instancia EC2 para servir HTML/JS/CSS, es más barato y escala mejor.

  Recomendación para este ejercicio:
  Dado que el objetivo es practicar con EC2 y Nginx, la Opción A es la más didáctica para entender cómo un servidor web (Nginx) orquesta tráfico estático y dinámico.
```

---

# Prompt # 2:

1. A día de hoy, la versión más reciente de Node es 24.12 LTS. Analiza las dependencias de este proyecto y recomienda la versión de Node a utilizar.
2. Dame una lista de todas las instrucciones necesarias y actualizadas para levantar una instancia de E2C y poder desplegar este backend.
3. Dame también las instrucciones necesarias para la instancia E2C del frontend (React), así como las necesarias para S3 + CloudFront.
4. Genera un pipeline para la opción A.
5. Genera un pipeline para la opción B.

# Respuesta Prompt # 2:

```console
Aquí tienes la respuesta estructurada punto por punto con las recomendaciones técnicas actualizadas.

  1. Análisis y Recomendación de Versión de Node.js

  Aunque mencionas Node 24.12 LTS, a día de hoy las versiones Long Term Support (LTS) activas son la v20 (Iron) y la v22 (Jod). La versión 24 aún está en futuro.

  Analizando tus dependencias:
   - Backend: Usa @types/node: ^20.12.12, lo cual indica que está optimizado para Node 20.
   - Frontend: Usa @types/node: ^16..., pero react-scripts: 5.0.1 corre perfectamente en versiones modernas.

  Recomendación: Utiliza Node 20 LTS (v20.x). Es la más estable para tu configuración actual de TypeScript y Prisma.

  ---

  2. Instrucciones Completas para Configurar la EC2 (Backend + DB)

  Asumiremos una instancia Ubuntu 24.04 LTS (recomendado sobre Amazon Linux para este stack).

  Conéctate por SSH:
   1 ssh -i "tu-clave.pem" ubuntu@<TU-IP-PUBLICA>

  Ejecuta estos comandos en la EC2:

    1 # 1. Actualizar el sistema
    2 sudo apt update && sudo apt upgrade -y
    3
    4 # 2. Instalar Node.js 20 LTS
    5 curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
    6 sudo apt install -y nodejs
    7 sudo npm install -g pm2
    8
    9 # 3. Instalar Docker y Docker Compose (Para la Base de Datos PostgreSQL)
   10 # Docker es necesario porque el proyecto usa docker-compose.yml para la DB
   11 sudo apt install -y docker.io docker-compose-v2
   12 sudo usermod -aG docker $USER
   13 # (Cierra sesión y vuelve a entrar para aplicar el cambio de grupo docker)
   14
   15 # 4. Instalar Nginx (Servidor Web / Proxy Inverso)
   16 sudo apt install -y nginx
   17
   18 # 5. Preparar directorios de la aplicación
   19 mkdir -p ~/app/backend
   20 mkdir -p ~/app/frontend

  Configuración de la Base de Datos en EC2:
  Sube tu archivo docker-compose.yml al servidor y levanta la base de datos:
   1 # En la carpeta ~/app
   2 docker compose up -d

  ---

  3. Instrucciones Adicionales (Frontend y S3)

  A. Para desplegar Frontend en la misma EC2 (Opción A)

  Necesitamos configurar Nginx para que sirva el Frontend (archivos estáticos) y redirija las peticiones de API al Backend.

   1. Crea el archivo de configuración: sudo nano /etc/nginx/sites-available/default
   2. Pega el siguiente contenido (reemplaza lo que haya):

    1 server {
    2     listen 80;
    3
    4     # Configuración Frontend (React)
    5     root /home/ubuntu/app/frontend;
    6     index index.html;
    7
    8     location / {
    9         try_files $uri $uri/ /index.html; # Importante para React Router
   10     }
   11
   12     # Configuración Backend (API Proxy)
   13     location /api/ {
   14         # Redirige /api al backend en puerto 3010
   15         # Ojo: Asegúrate que tus rutas de express empiecen con /api o ajusta el rewrite
   16         proxy_pass http://localhost:3010/;
   17         proxy_http_version 1.1;
   18         proxy_set_header Upgrade $http_upgrade;
   19         proxy_set_header Connection 'upgrade';
   20         proxy_set_header Host $host;
   21         proxy_cache_bypass $http_upgrade;
   22     }
   23 }
   3. Reinicia Nginx: sudo systemctl restart nginx

  B. Para desplegar en S3 + CloudFront (Opción B)

  No necesitas tocar la EC2 para el frontend. Haz esto en la consola de AWS:

   1. S3 Bucket:
       * Crea un bucket (ej. mi-app-frontend-2025).
       * Bloquea todo el acceso público (Buena práctica de seguridad).
   2. CloudFront:
       * Crea una distribución.
       * Origin Domain: Elige tu bucket S3.
       * Origin Access: Elige "Origin access control settings (recommended)". Crea uno nuevo y selecciona "Update the S3 bucket policy" (AWS te dará la política JSON para pegar en el
         bucket).
       * Viewer protocol policy: Redirect HTTP to HTTPS.
       * Default Root Object: index.html.
       * Error Pages: Crea una respuesta de error personalizada. HTTP Error Code 403 y 404 -> Response Page Path /index.html -> Response Code 200 (Crucial para React Router).

  ---

  4. Pipeline Opción A (Monolito en EC2)

  Crea el archivo .github/workflows/deploy-ec2.yml.
  Requisito: Configura los Secrets en GitHub (EC2_HOST, EC2_USERNAME (ubuntu), EC2_SSH_KEY (contenido del .pem)).

    1 name: Deploy Monolith to EC2
    2
    3 on:
    4   push:
    5     branches: [ main ]
    6   pull_request:
    7     types: [ opened, synchronize ]
    8
    9 concurrency:
   10   group: ${{ github.workflow }}-${{ github.ref }}
   11   cancel-in-progress: true
   12
   13 jobs:
   14   test-and-build:
   15     runs-on: ubuntu-latest
   16     steps:
   17       - uses: actions/checkout@v4
   18
   19       # Backend
   20       - name: Setup Node
   21         uses: actions/setup-node@v4
   22         with:
   23           node-version: '20'
   24       - name: Install & Test Backend
   25         run: |
   26           cd backend
   27           npm ci
   28           npm test
   29           npm run build
   30           # Generar Prisma Client
   31           npx prisma generate
   32
   33       # Frontend
   34       - name: Install & Build Frontend
   35         run: |
   36           cd frontend
   37           npm ci
   38           npm run build
   39
   40       - name: Upload Artifacts
   41         uses: actions/upload-artifact@v4
   42         with:
   43           name: app-build
   44           path: |
   45             backend/dist
   46             backend/package.json
   47             backend/package-lock.json
   48             backend/prisma
   49             frontend/build
   50
   51   deploy:
   52     needs: test-and-build
   53     if: github.event_name == 'push' && github.ref == 'refs/heads/main' # Solo despliega en merge a main
   54     runs-on: ubuntu-latest
   55     steps:
   56       - uses: actions/download-artifact@v4
   57         with:
   58           name: app-build
   59           path: deploy-dist
   60
   61       - name: Deploy to EC2
   62         uses: appleboy/scp-action@master
   63         with:
   64           host: ${{ secrets.EC2_HOST }}
   65           username: ${{ secrets.EC2_USERNAME }}
   66           key: ${{ secrets.EC2_SSH_KEY }}
   67           source: "deploy-dist/*"
   68           target: "/home/ubuntu/app_temp"
   69
   70       - name: Execute Remote Commands
   71         uses: appleboy/ssh-action@master
   72         with:
   73           host: ${{ secrets.EC2_HOST }}
   74           username: ${{ secrets.EC2_USERNAME }}
   75           key: ${{ secrets.EC2_SSH_KEY }}
   76           script: |
   77             # Mover Backend
   78             rm -rf ~/app/backend/*
   79             cp -r ~/app_temp/deploy-dist/backend/* ~/app/backend/
   80
   81             # Mover Frontend
   82             rm -rf ~/app/frontend/*
   83             cp -r ~/app_temp/deploy-dist/frontend/build/* ~/app/frontend/
   84
   85             # Instalar dependencias prod backend y reiniciar
   86             cd ~/app/backend
   87             npm install --production
   88             npx prisma migrate deploy
   89             pm2 restart all || pm2 start dist/index.js --name "backend"
   90
   91             # Limpiar
   92             rm -rf ~/app_temp

  ---

  5. Pipeline Opción B (Separado: EC2 + S3)

  Crea .github/workflows/deploy-hybrid.yml.
  Requisito: Secrets adicionales AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, S3_BUCKET_NAME, CLOUDFRONT_ID.

    1 name: Deploy Hybrid (EC2 + S3)
    2
    3 on:
    4   push:
    5     branches: [ main ]
    6   pull_request:
    7     types: [ opened, synchronize ]
    8
    9 jobs:
   10   backend-deploy:
   11     runs-on: ubuntu-latest
   12     steps:
   13       - uses: actions/checkout@v4
   14       - uses: actions/setup-node@v4
   15         with:
   16           node-version: '20'
   17
   18       - name: Build Backend
   19         run: |
   20           cd backend
   21           npm ci
   22           npm test
   23           npm run build
   24
   25       - name: Deploy Backend to EC2
   26         if: github.ref == 'refs/heads/main'
   27         uses: appleboy/scp-action@master
   28         with:
   29           host: ${{ secrets.EC2_HOST }}
   30           username: ${{ secrets.EC2_USERNAME }}
   31           key: ${{ secrets.EC2_SSH_KEY }}
   32           source: "backend/dist,backend/package.json,backend/prisma"
   33           target: "/home/ubuntu/app"
   34           strip_components: 1 # Para evitar crear carpeta backend dentro de app
   35
   36       - name: Restart Backend Service
   37         if: github.ref == 'refs/heads/main'
   38         uses: appleboy/ssh-action@master
   39         with:
   40           host: ${{ secrets.EC2_HOST }}
   41           username: ${{ secrets.EC2_USERNAME }}
   42           key: ${{ secrets.EC2_SSH_KEY }}
   43           script: |
   44             cd ~/app
   45             npm install --production
   46             npx prisma generate
   47             npx prisma migrate deploy
   48             pm2 restart backend || pm2 start dist/index.js --name "backend"
   49
   50   frontend-deploy:
   51     runs-on: ubuntu-latest
   52     steps:
   53       - uses: actions/checkout@v4
   54       - uses: actions/setup-node@v4
   55         with:
   56           node-version: '20'
   57
   58       - name: Build Frontend
   59         run: |
   60           cd frontend
   61           npm ci
   62           npm run build
   63         env:
   64           # Importante: La URL del backend en producción
   65           REACT_APP_API_URL: http://${{ secrets.EC2_HOST }}:3010
   66
   67       - name: Deploy to S3 & Invalidate CloudFront
   68         if: github.ref == 'refs/heads/main'
   69         uses: aws-actions/configure-aws-credentials@v4
   70         with:
   71           aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
   72           aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
   73           aws-region: us-east-1 # Cambia a tu región
   74
   75       - name: Sync S3
   76         if: github.ref == 'refs/heads/main'
   77         run: |
   78           aws s3 sync frontend/build s3://${{ secrets.S3_BUCKET_NAME }} --delete
   79
   80       - name: Invalidate CloudFront
   81         if: github.ref == 'refs/heads/main'
   82         run: |
   83           aws cloudfront create-invalidation --distribution-id ${{ secrets.CLOUDFRONT_ID }} --paths "/*"
```

> El resultado de Gemini Pro no fue satisfactorio, por lo que probé con Claude Code para obtener mejores resultados.

---

# Conversación con Claude Code

## 1. Análisis Inicial de la Pipeline

### Prompt del Usuario:

```
Tomando como contexto @Contexto.md:
1.	¿Es correcta la pipeline @.github/workflows/pipeline.yml?
2.	Analiza el código de este repositorio para comprender su estructura.
```

### Respuesta:

Se analizó la pipeline existente y se identificaron los siguientes problemas:

**Problemas Identificados:**

1. ❌ **Credenciales SSH incorrectas**: Usaba `AWS_ACCESS_KEY` en lugar de `EC2_SSH_PRIVATE_KEY`
2. ❌ **Estructura de directorios**: El SCP no copiaba correctamente los archivos
3. ❌ **Falta configuración de base de datos**: No levantaba PostgreSQL
4. ❌ **Falta ejecución de migraciones**: No ejecutaba `prisma migrate deploy`
5. ❌ **Falta ejecución de seed**: No poblaba la base de datos inicial

**Cambios Realizados:**

-   Creado `docker-compose.prod.yml` para PostgreSQL en producción
-   Corregida la pipeline para usar credenciales SSH correctas
-   Agregados pasos para levantar PostgreSQL con Docker Compose
-   Agregada ejecución automática de migraciones y seed
-   Agregado manejo inteligente de PM2 (restart vs start)

---

## 2. Corrección de Errores del Backend

### Problema 1: Error de SCP

**Prompt del Usuario:**

```
He vuelto a ejecutar la pipeline y he vuelto a tener el mismo error:
err: rsync: [sender] change_dir "/home/***/app-temp/deploy-package" failed: No such file or directory
```

**Respuesta:**
El problema era la configuración incorrecta del `appleboy/scp-action`:

**Antes (incorrecto):**

```yaml
source: 'deploy-package/*'
strip_components: 1
```

**Después (correcto):**

```yaml
source: 'deploy-package'
strip_components: 0
```

### Problema 2: Seed TypeScript en Producción

**Prompt del Usuario:**

```
Ahora tengo este error con la base de datos:
err: TypeError: Unknown file extension ".ts" for /home/***/app/prisma/seed.ts
```

**Respuesta:**
El problema era que intentaba ejecutar `ts-node prisma/seed.ts` en producción sin dependencias de desarrollo.

**Solución:**

1. Modificado `tsconfig.json` para incluir `prisma/seed.ts` en la compilación
2. Cambiado `package.json` para usar `node dist/prisma/seed.js` en lugar de `ts-node`

### Problema 3: Ruta Incorrecta del Archivo Compilado

**Prompt del Usuario:**

```
ERROR: dist/index.js not found!
```

**Respuesta:**
TypeScript preserva la estructura de directorios, entonces `src/index.ts` se compila a `dist/src/index.js`.

**Solución:**

-   Actualizado PM2 para usar `dist/src/index.js` en lugar de `dist/index.js`
-   Actualizado `package.json` main script

---

## 3. Expansión a Frontend con S3

### Prompt del Usuario:

```
Ya he verificado que la aplicación está corriendo y es accesible en E2C.
Sin embargo, si quisiera expandirla y también publicar la aplicación React de este repositorio, ¿sería utilizando S3? ¿Cómo sería la pipeline para el frontend?
```

### Respuesta:

Sí, lo más común y económico para un frontend React es **S3 + CloudFront**.

**Arquitectura Propuesta:**

-   **S3**: Almacenamiento de archivos estáticos (HTML, CSS, JS)
-   **CloudFront** (opcional): CDN para mejor performance y HTTPS

**Pipeline Creada:**

1. `test-frontend` → `build-frontend` → `deploy-frontend` a S3
2. Invalidación automática de caché de CloudFront
3. Configuración de variables de entorno para producción

**Archivos Creados:**

-   `.github/workflows/pipeline-fullstack.yml` - Pipeline completa
-   `FRONTEND-DEPLOYMENT.md` - Documentación detallada de configuración
-   `docker-compose.prod.yml` - PostgreSQL para producción

---

## 4. Corrección de Errores del Frontend

### Problema 1: Tests del Frontend Fallando

**Prompt del Usuario:**

```
Tengo el siguiente error en la fase de tests del frontend:

Error: Can’t find a root directory while resolving a config file path.
Provided path to resolve: jest.config.js

Creo que se debe a que la aplicación de React no tiene tests
```

**Respuesta:**
El archivo `jest.config.js` no existe y el proyecto usa `react-scripts` (Create React App).

**Solución:**
Como no hay tests en el frontend, se eliminó el job `test-frontend` de la pipeline:

```yaml
# Eliminado el job test-frontend
# build-frontend ahora se ejecuta directamente sin esperar tests
```

---

## 6. Configuración de API URL y CORS

### Problema: Frontend Apuntando a localhost

**Prompt del Usuario:**

```
Puedo ver la aplicación de React funcionando en AWS y el backend continúa operando correctamente.
Sin embargo, existe un problema: la aplicación de React sigue apuntando a http://localhost:3010, una dirección configurada de forma hardcodeada.

En GitHub ya tengo definido el secreto REACT_APP_API_URL, el cual apunta a la dirección real del backend en E2C.
Analiza el código del frontend para identificar el problema y determinar dónde debe reemplazarse esta URL fija por la variable de entorno correspondiente.
```

**Análisis:**
El frontend tenía `http://localhost:3010` hardcodeado en 6 archivos diferentes y **NO usaba** la variable de entorno `REACT_APP_API_URL`.

**Archivos Afectados:**

-   `src/services/candidateService.js`
-   `src/components/AddCandidateForm.js`
-   `src/components/Positions.tsx`
-   `src/components/PositionDetails.js`
-   `src/components/CandidateDetails.js`
-   `src/components/FileUploader.js`

**Solución Implementada:**

1. **Creado archivo de configuración centralizado:**

```javascript
// frontend/src/config.js
const config = {
	API_URL: process.env.REACT_APP_API_URL || 'http://localhost:3010',
};

export default config;
```

2. **Actualizado cada archivo para usar config:**

```javascript
// Antes
const response = await fetch('http://localhost:3010/candidates');

// Después
import config from '../config';
const response = await fetch(`${config.API_URL}/candidates`);
```

3. **Actualizado CORS del Backend:**

```typescript
// backend/src/index.ts
const allowedOrigins = [
	'http://localhost:3000',
	process.env.FRONTEND_URL,
	process.env.CLOUDFRONT_URL,
].filter(Boolean);

app.use(
	cors({
		origin: function (origin, callback) {
			if (!origin || allowedOrigins.includes(origin)) {
				callback(null, true);
			} else {
				callback(new Error('Not allowed by CORS'));
			}
		},
		credentials: true,
	})
);
```

4. **Actualizada pipeline para incluir variables de entorno CORS:**

```yaml
env:
    FRONTEND_URL: ${{ secrets.FRONTEND_URL }}
    CLOUDFRONT_URL: ${{ secrets.CLOUDFRONT_URL }}
```

---

> Durante la creación de la pipeline, Claude me dio algunas instrucciones para la creación de recursos en AWS. Por lo general todas eran correctas, pero en un par de ocasiones tuve que corregir pequeños errores.
