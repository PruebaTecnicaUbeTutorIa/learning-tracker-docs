# Learning Tracker — Guía de inicio local

Esta guía reúne todos los pasos para instalar, configurar y ejecutar Learning Tracker desde cero. Frontend y backend son repositorios independientes; para probar la aplicación completa necesitás ambos.

| Proyecto | Repositorio                                                                                       | Responsabilidad                                           |
| -------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Frontend | [learning-tracker-frontend](https://github.com/PruebaTecnicaUbeTutorIa/learning-tracker-frontend) | React, Vite, TypeScript y pruebas de interfaz             |
| Backend  | [learning-tracker-backend](https://github.com/PruebaTecnicaUbeTutorIa/learning-tracker-backend)   | Express, Prisma, PostgreSQL, API y pruebas de integración |

## Ruta rápida

1. Instalar Node.js 22.12 o superior y PostgreSQL 16 o superior.
2. Crear el usuario `learning_tracker_user` y las bases `learning_tracker` y `learning_tracker_test`.
3. Clonar frontend y backend como carpetas hermanas.
4. Crear los archivos `.env` y `.env.test` copiando los ejemplos.
5. Preparar el backend con `npm install`, `npm run db:generate`, `npm run db:migrate` y `npm run db:seed`.
6. Iniciar backend y frontend en terminales separadas.
7. Comprobar `http://localhost:5173` y `http://localhost:3000/api/health`.

## 1. Requisitos

- Node.js 22.12 o superior. Se recomienda Node.js 24 LTS.
- npm incluido con Node.js.
- Git.
- PostgreSQL 16 o superior instalado localmente.
- Un editor de código y dos terminales.

No se utiliza Docker, GitHub Actions, Husky ni Commitlint. Todas las comprobaciones se ejecutan localmente.

Comprobá las herramientas:

```bash
node --version
npm --version
git --version
psql --version
```

Si `psql` no se reconoce, agregá al `PATH` la carpeta `bin` de PostgreSQL o usá pgAdmin. En Windows suele estar en `C:\Program Files\PostgreSQL\<versión>\bin`.

## 2. Instalar PostgreSQL

### Windows

1. Descendé el instalador desde <https://www.postgresql.org/download/windows/>.
2. Conservá el puerto `5432`, salvo que ya uses otro, y definí una contraseña para el administrador `postgres`.
3. Instalá pgAdmin si querés administrar las bases visualmente.
4. Comprobá los servicios desde **Servicios de Windows** o con:

```powershell
Get-Service postgresql*
```

### macOS

Con Homebrew:

```bash
brew install postgresql@16
brew services start postgresql@16
```

También podés usar el instalador oficial de PostgreSQL.

### Linux — Debian/Ubuntu

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

En otras distribuciones, instalá PostgreSQL con el gestor de paquetes correspondiente.

## 3. Crear usuario y bases de datos

Podés usar `psql` o pgAdmin. Primero probá la conexión administrativa:

```bash
psql -U postgres -h localhost -p 5432 -d postgres
```

Si el puerto no es `5432`, usá el puerto configurado en tu servidor. Ingresá la contraseña del usuario `postgres`.

Dentro de `psql`, reemplazá `TU_PASSWORD_LOCAL` por una contraseña local:

```sql
CREATE USER learning_tracker_user WITH PASSWORD 'TU_PASSWORD_LOCAL';
CREATE DATABASE learning_tracker OWNER learning_tracker_user;
CREATE DATABASE learning_tracker_test OWNER learning_tracker_user;
GRANT ALL PRIVILEGES ON DATABASE learning_tracker TO learning_tracker_user;
GRANT ALL PRIVILEGES ON DATABASE learning_tracker_test TO learning_tracker_user;
```

Si tu servidor exige permisos explícitos sobre el esquema `public`, ejecutá también:

```sql
\c learning_tracker
GRANT USAGE, CREATE ON SCHEMA public TO learning_tracker_user;

\c learning_tracker_test
GRANT USAGE, CREATE ON SCHEMA public TO learning_tracker_user;
```

### Crear las bases con pgAdmin

1. Conectate al servidor local con tu usuario administrador.
2. En **Login/Group Roles**, creá `learning_tracker_user` con contraseña y **Can login** habilitado.
3. Creá `learning_tracker` y `learning_tracker_test` usando `learning_tracker_user` como **Owner**.
4. Verificá que el usuario pueda conectarse a ambas bases.

Cada participante debe usar sus propias bases locales. `learning_tracker` es para desarrollo y `learning_tracker_test` exclusivamente para pruebas. No uses la base de desarrollo en las pruebas ni compartas contraseñas reales en Git.

## 4. Clonar ambos repositorios

Desde una carpeta vacía:

```bash
git clone https://github.com/PruebaTecnicaUbeTutorIa/learning-tracker-backend.git
git clone https://github.com/PruebaTecnicaUbeTutorIa/learning-tracker-frontend.git
```

Deben quedar como carpetas hermanas:

```text
tu-carpeta/
├── learning-tracker-backend/
└── learning-tracker-frontend/
```

Cada carpeta tiene su propio repositorio Git y se instala por separado.

## 5. Configurar variables de entorno

### Backend

Copiá `learning-tracker-backend/.env.example` como `learning-tracker-backend/.env`:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://learning_tracker_user:TU_PASSWORD_LOCAL@localhost:5432/learning_tracker?schema=public
CORS_ORIGIN=http://localhost:5173
```

Copiá `learning-tracker-backend/.env.test.example` como `learning-tracker-backend/.env.test`:

```env
NODE_ENV=test
PORT=3001
TEST_DATABASE_URL=postgresql://learning_tracker_user:TU_PASSWORD_LOCAL@localhost:5432/learning_tracker_test?schema=public
CORS_ORIGIN=http://localhost:5173
```

### Frontend

Copiá `learning-tracker-frontend/.env.example` como `learning-tracker-frontend/.env`:

```env
VITE_API_URL=http://localhost:3000/api
```

Los archivos `.env` están ignorados por Git. Si tu contraseña contiene caracteres especiales, codificala para URL. Si PostgreSQL usa otro puerto, cambialo en ambas URLs del backend.

## 6. Preparar el backend

```bash
cd learning-tracker-backend
npm install
npm run db:generate
npm run db:migrate
npm run db:seed
```

Resultado esperado del seed:

```text
Seed completed: 10 students, 5 topics, 50 assessments.
```

El seed es determinista e idempotente. Puede ejecutarse nuevamente sin duplicar los datos iniciales ni eliminar registros existentes.

## 7. Preparar el frontend

En otra terminal:

```bash
cd learning-tracker-frontend
npm install
```

El frontend necesita el backend iniciado para mostrar los datos reales.

## 8. Ejecutar el proyecto completo

### Terminal 1 — Backend

```bash
cd learning-tracker-backend
npm run dev
```

La API queda disponible en:

- `http://localhost:3000/api`
- `http://localhost:3000/api/health`

Comprobación rápida:

```bash
curl http://localhost:3000/api/health
```

### Terminal 2 — Frontend

```bash
cd learning-tracker-frontend
npm run dev
```

Abrí la dirección que muestre Vite, normalmente:

```text
http://localhost:5173
```

## 9. Comprobaciones locales

Antes de presentar un Pull Request ejecutá los cuatro comandos obligatorios en el repositorio modificado.

### Backend

```bash
cd learning-tracker-backend
npm run lint
npm run typecheck
npm run test
npm run build
```

`npm run test` necesita PostgreSQL y `backend/.env.test`. El arnés verifica que la base sea exactamente `learning_tracker_test`, aplica migraciones, limpia únicamente esa base de prueba y vuelve a ejecutar el seed antes de correr las pruebas.

### Frontend

```bash
cd learning-tracker-frontend
npm run lint
npm run typecheck
npm run test
npm run build
```

Las pruebas de frontend usan jsdom y no necesitan PostgreSQL.

### Tareas Full Stack

Cuando una tarea modifica ambos proyectos, ejecutá las comprobaciones completas en **los dos repositorios**. No mezcles cambios de un repositorio dentro del otro.

## 10. Scripts disponibles

### Backend

| Comando                | Resultado                               |
| ---------------------- | --------------------------------------- |
| `npm run dev`          | Inicia la API con recarga automática    |
| `npm run db:generate`  | Genera Prisma Client                    |
| `npm run db:migrate`   | Aplica migraciones de desarrollo        |
| `npm run db:seed`      | Carga los datos ficticios deterministas |
| `npm run lint`         | Ejecuta ESLint                          |
| `npm run typecheck`    | Comprueba TypeScript                    |
| `npm run test`         | Ejecuta pruebas de integración y sondas |
| `npm run build`        | Compila TypeScript en `dist/`           |
| `npm run start`        | Inicia la compilación de producción     |
| `npm run format`       | Formatea con Prettier                   |
| `npm run format:check` | Comprueba el formato                    |

### Frontend

| Comando                | Resultado                          |
| ---------------------- | ---------------------------------- |
| `npm run dev`          | Inicia Vite                        |
| `npm run preview`      | Sirve la compilación de producción |
| `npm run lint`         | Ejecuta ESLint                     |
| `npm run typecheck`    | Comprueba TypeScript               |
| `npm run test`         | Ejecuta Vitest y Testing Library   |
| `npm run build`        | Comprueba tipos y compila          |
| `npm run format`       | Formatea con Prettier              |
| `npm run format:check` | Comprueba el formato               |

## 11. Flujo de trabajo con Git

Las ramas principales son `main` y `develop`. `main` contiene la versión estable; `develop` integra el trabajo aprobado.

Los participantes:

1. Actualizan `develop`.
2. Crean una rama propia desde `develop`.
3. Implementan únicamente su tarea.
4. Hacen commits pequeños con Conventional Commits.
5. Ejecutan lint, typecheck, test y build.
6. Actualizan su rama con `develop` antes del PR.
7. Abren un Pull Request hacia `develop`.
8. Atienden las observaciones del revisor.

No trabajan directamente sobre `main` o `develop`, no fusionan sus propios PR y no usan force push.

```bash
git clone https://github.com/PruebaTecnicaUbeTutorIa/learning-tracker-backend.git
cd learning-tracker-backend
git checkout develop
git pull --ff-only origin develop
git checkout -b feature/nombre-candidato-funcionalidad
```

Antes del Pull Request:

```bash
git fetch origin
git merge origin/develop
npm run lint
npm run typecheck
npm run test
npm run build
git push -u origin feature/nombre-candidato-funcionalidad
```

Abrí el Pull Request desde tu rama hacia `develop` y completá la plantilla del repositorio. El líder técnico revisa, aprueba e integra. La promoción de `develop` hacia `main` también la realiza el líder.

### Tareas Full Stack

Para LT-01 y LT-02, creadas en ambos proyectos:

1. Crear la misma rama desde `develop` en frontend y backend.
2. Implementar cada parte en su repositorio.
3. Mantener commits de `frontend` y `backend` separados.
4. Ejecutar todas las comprobaciones en ambos repositorios.
5. Abrir un Pull Request hacia `develop` en cada repositorio.
6. Relacionar ambos Pull Requests en sus descripciones.

Para tareas exclusivamente backend, trabajar sólo en `learning-tracker-backend`. Para tareas exclusivamente frontend, trabajar sólo en `learning-tracker-frontend`.

Consultá `CONTRIBUTING.md` y `docs/GIT_WORKFLOW.md` del repositorio correspondiente para el flujo completo, forks y resolución de conflictos.

## 12. Problemas frecuentes

| Problema                              | Causa probable                             | Solución                                                                  |
| ------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------- |
| `psql` no se reconoce                 | PostgreSQL no está en `PATH`               | Agregar su carpeta `bin` al `PATH` o usar pgAdmin                         |
| `P1000` autenticación fallida         | Usuario, contraseña o puerto incorrectos   | Revisar URL y comprobar las credenciales con `psql`                       |
| `P1003` la base no existe             | No se creó la base correspondiente         | Crear `learning_tracker` y `learning_tracker_test`                        |
| `TEST_DATABASE_URL is required`       | Falta `.env.test`                          | Copiar `.env.test.example` y completar la contraseña                      |
| El test rechaza la base               | La URL no apunta a `learning_tracker_test` | Corregir `TEST_DATABASE_URL`; nunca usar desarrollo                       |
| No se encuentra Prisma Client         | Falta generarlo después de instalar        | Ejecutar `npm run db:generate` en backend                                 |
| Migración pendiente                   | La base no está actualizada                | Ejecutar `npm run db:migrate` en backend                                  |
| Puerto 3000 o 5173 ocupado            | Otro proceso ya usa el puerto              | Cerrar el proceso o cambiar el puerto y actualizar variables relacionadas |
| El frontend no carga datos            | Backend detenido o URL incorrecta          | Iniciar backend y revisar `VITE_API_URL` y `CORS_ORIGIN`                  |
| El frontend muestra datos inesperados | Faltó el seed                              | Ejecutar `npm run db:seed` en backend                                     |

Si algo sigue fallando, incluí en tu consulta el comando ejecutado, el error exacto y qué pasos de esta guía ya completaste. No compartas contraseñas ni archivos `.env` reales.
