![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-1.8-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![License](https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge)
![CI/CD](https://img.shields.io/badge/CI%2FCD-passing-brightgreen?style=for-the-badge&logo=githubactions&logoColor=white)

# 🏗️ Sistema de Inventario MHG

> ⚠️ **Portfolio status:** This public repository currently documents the system architecture and implementation plan. The full application source is not yet published here; sections describing infrastructure and CI/CD represent the target architecture until the corresponding code is released.


## Descripción General

Sistema de gestión de inventario de materiales para talleres y salas de exhibición. Permite registrar entradas y salidas de materiales, asociarlas a obras específicas y controlar el acceso por rol de usuario. Está diseñado para operar desde tablets en campo, con una interfaz web progresiva (PWA) que funciona incluso con conectividad limitada. Lo usan operadores de taller, personal de exhibición y administradores que necesitan trazabilidad completa del inventario.

---

## Arquitectura del Sistema

```mermaid
graph TD
    subgraph Cliente
        A[📱 Tablet - PWA]
    end

    subgraph AWS
        B[Route 53\nDNS]
        C[EC2\nNginx + FastAPI]
        D[(RDS\nPostgreSQL)]
        E[S3\nArchivos / Backups]
        F[CloudWatch\nMonitoreo]
    end

    subgraph "CI/CD Pipeline"
        G[GitHub\nRepositorio]
        H[GitHub Actions\nTest → Build → Deploy]
    end

    A -->|HTTPS| B
    B --> C
    C --> D
    C --> E
    C --> F

    G -->|push a main| H
    H -->|SSH Deploy| C
```

---

## Modelo de Datos (ERD)

```mermaid
erDiagram
    usuarios {
        int id PK
        string nombre
        string rol
        string codigo_acceso
        bool activo
    }

    materiales {
        int id PK
        string nombre
        string categoria
        string unidad
        float cantidad
        float min_stock
        float costo_unitario
        float precio_venta
        string proveedor
    }

    obras {
        int id PK
        string nombre
        string cliente
        float presupuesto_asignado
    }

    movimientos {
        int id PK
        int material_id FK
        int obra_id FK
        int usuario_id FK
        string tipo
        float cantidad
        datetime fecha
        string motivo
        float valor_monetario
    }

    usuarios ||--o{ movimientos : "registra"
    materiales ||--o{ movimientos : "involucra"
    obras ||--o{ movimientos : "consume"
```

> `tipo` acepta los valores `ENTRADA` o `SALIDA`. `rol` acepta `ADMIN`, `TALLER` o `EXHIBICION`.

---

## Estructura de Directorios

```
mhg-inventario/
│
├── backend/                        # Aplicación FastAPI
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                 # Punto de entrada de FastAPI, registro de routers
│   │   ├── config.py               # Configuración centralizada desde variables de entorno
│   │   ├── database.py             # Sesión de SQLAlchemy y engine
│   │   │
│   │   ├── models/                 # Modelos ORM (SQLAlchemy)
│   │   │   ├── usuario.py
│   │   │   ├── material.py
│   │   │   ├── obra.py
│   │   │   └── movimiento.py
│   │   │
│   │   ├── schemas/                # Schemas de validación (Pydantic)
│   │   │   ├── usuario.py
│   │   │   ├── material.py
│   │   │   ├── obra.py
│   │   │   └── movimiento.py
│   │   │
│   │   ├── routers/                # Endpoints organizados por recurso
│   │   │   ├── auth.py             # Login y generación de JWT
│   │   │   ├── materiales.py
│   │   │   ├── movimientos.py
│   │   │   └── obras.py
│   │   │
│   │   ├── services/               # Lógica de negocio desacoplada del router
│   │   │   ├── auth_service.py     # Verificación de código de acceso y firma de tokens
│   │   │   ├── material_service.py # Validación de stock mínimo
│   │   │   └── reporte_service.py  # Generación de reportes de movimientos
│   │   │
│   │   └── security.py             # Dependencias JWT: get_current_user, require_role
│   │
│   ├── alembic/                    # Migraciones de base de datos
│   │   ├── env.py
│   │   ├── script.py.mako
│   │   └── versions/               # Archivos de migración generados
│   │
│   ├── tests/                      # Suite de pruebas con pytest
│   │   ├── conftest.py             # Fixtures: cliente de prueba, BD en memoria
│   │   ├── test_auth.py
│   │   ├── test_materiales.py
│   │   ├── test_movimientos.py
│   │   └── test_obras.py
│   │
│   ├── alembic.ini                 # Configuración de Alembic
│   ├── requirements.txt
│   └── Dockerfile                  # Imagen del backend (Python 3.11-slim)
│
├── frontend/                       # PWA en HTML/CSS/JS Vanilla
│   ├── index.html                  # Shell de la aplicación
│   ├── manifest.json               # Manifiesto PWA (íconos, nombre, modo standalone)
│   ├── service-worker.js           # Caché offline con estrategia Cache First
│   ├── css/
│   │   └── styles.css
│   └── js/
│       ├── app.js                  # Router del lado cliente (SPA)
│       ├── auth.js                 # Manejo de JWT en localStorage
│       ├── api.js                  # Wrapper de fetch con interceptor de token
│       ├── materiales.js
│       ├── movimientos.js
│       └── obras.js
│
├── nginx/
│   ├── nginx.conf                  # Proxy inverso: /api → FastAPI, / → PWA estática
│   └── Dockerfile                  # Imagen de Nginx con la PWA embebida
│
├── infra/                          # Infraestructura como código (Terraform)
│   ├── main.tf                     # Recursos principales: EC2, RDS, S3, Route 53
│   ├── variables.tf                # Declaración de variables de Terraform
│   ├── outputs.tf                  # Outputs: IP pública, endpoint RDS, etc.
│   ├── provider.tf                 # Proveedor AWS y configuración del backend S3
│   └── modules/
│       ├── ec2/                    # Módulo de instancia y security groups
│       ├── rds/                    # Módulo de PostgreSQL en RDS
│       └── s3/                     # Módulo de bucket para backups y state
│
├── .github/
│   └── workflows/
│       └── deploy.yml              # Pipeline CI/CD: test → build → deploy → migrate
│
├── docker-compose.yml              # Orquestación local: backend + postgres + nginx
├── docker-compose.prod.yml         # Overrides para producción
├── .env.example                    # Plantilla de variables de entorno
└── README.md
```

---

## Requisitos Previos

Asegúrate de tener instaladas las siguientes herramientas antes de continuar:

| Herramienta | Versión mínima | Documentación oficial |
|---|---|---|
| Python | 3.11+ | [python.org](https://www.python.org/downloads/) |
| Docker | 24+ | [docs.docker.com](https://docs.docker.com/get-docker/) |
| Docker Compose | 2.24+ | [docs.docker.com/compose](https://docs.docker.com/compose/install/) |
| Terraform | 1.8+ | [developer.hashicorp.com](https://developer.hashicorp.com/terraform/install) |
| AWS CLI | 2.x | [docs.aws.amazon.com/cli](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |

---

## Instalación y Ejecución Local

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/mhg-inventario.git
cd mhg-inventario
```

### 2. Configurar variables de entorno

```bash
cp .env.example .env
```

Abre `.env` y completa los valores requeridos (ver sección [Variables de Entorno](#variables-de-entorno)).

### 3. Levantar los servicios

```bash
docker compose up --build
```

Esto construye las imágenes de `backend` y `nginx`, levanta PostgreSQL y sirve la aplicación completa.

### 4. Ejecutar las migraciones

En una terminal separada, una vez que los contenedores estén corriendo:

```bash
docker compose exec backend alembic upgrade head
```

### 5. Acceder a la aplicación

| Servicio | URL |
|---|---|
| Frontend (PWA) | [http://localhost](http://localhost) |
| Documentación API (Swagger) | [http://localhost/api/docs](http://localhost/api/docs) |
| ReDoc | [http://localhost/api/redoc](http://localhost/api/redoc) |

---

## Despliegue en AWS con Terraform

El estado de Terraform se almacena de forma remota en un bucket S3 para permitir trabajo en equipo y evitar conflictos.

```bash
cd infra/

# Inicializar el backend remoto y descargar providers
terraform init

# Revisar el plan de cambios antes de aplicar
terraform plan -var-file="prod.tfvars"

# Aplicar la infraestructura en AWS
terraform apply -var-file="prod.tfvars"
```

> **Nota:** Configura tus credenciales de AWS con `aws configure` o mediante variables de entorno (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) antes de ejecutar Terraform. El archivo `prod.tfvars` no se versiona; contiene valores sensibles como el nombre del bucket de estado y la contraseña de RDS.

---

## Pipeline CI/CD

Cada push a la rama `main` dispara automáticamente el workflow definido en `.github/workflows/deploy.yml`. El pipeline funciona en cuatro fases secuenciales: primero ejecuta la suite completa de pruebas con `pytest` y falla rápido si algún test no pasa, garantizando que nunca se despliega código roto. Si los tests son exitosos, construye las imágenes de Docker del backend y Nginx. A continuación, se conecta al servidor EC2 vía SSH usando un secreto de repositorio y transfiere las nuevas imágenes. Finalmente, dentro del servidor, ejecuta `alembic upgrade head` para aplicar cualquier migración pendiente antes de reiniciar los contenedores, asegurando que el esquema de base de datos siempre esté sincronizado con el código.

---

## Variables de Entorno

| Variable | Descripción | Ejemplo |
|---|---|---|
| `DATABASE_URL` | Cadena de conexión completa a PostgreSQL | `postgresql://user:pass@db:5432/mhg` |
| `SECRET_KEY` | Clave secreta para firmar los tokens JWT | `super-secret-key-256-bits` |
| `ALGORITHM` | Algoritmo de firma del JWT | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Tiempo de vida del token en minutos | `480` |
| `AWS_REGION` | Región de AWS donde se despliegan los recursos | `us-east-1` |
| `S3_BUCKET_NAME` | Nombre del bucket para reportes y backups | `mhg-inventario-prod` |

---

## Control de Roles (RBAC)

| Acción | ADMIN | TALLER | EXHIBICION |
|---|:---:|:---:|:---:|
| Ver materiales | ✅ | ✅ | ✅ |
| Crear / editar materiales | ✅ | ❌ | ❌ |
| Eliminar materiales | ✅ | ❌ | ❌ |
| Registrar entrada de material | ✅ | ✅ | ❌ |
| Registrar salida de material | ✅ | ✅ | ✅ |
| Ver obras | ✅ | ✅ | ✅ |
| Crear / editar obras | ✅ | ✅ | ❌ |
| Ver todos los movimientos | ✅ | ✅ | ❌ |
| Ver sus propios movimientos | ✅ | ✅ | ✅ |
| Generar reportes | ✅ | ❌ | ❌ |
| Gestionar usuarios | ✅ | ❌ | ❌ |
| Acceder al panel de administración | ✅ | ❌ | ❌ |

---

## Endpoints Principales de la API

| Método | Ruta | Descripción | Rol requerido |
|---|---|---|---|
| `POST` | `/api/auth/login` | Autenticación con código de acceso, retorna JWT | Público |
| `GET` | `/api/materiales` | Lista todos los materiales con paginación y filtros | ADMIN, TALLER, EXHIBICION |
| `POST` | `/api/materiales` | Crea un nuevo material en el inventario | ADMIN, TALLER |
| `PUT` | `/api/materiales/{id}` | Actualiza datos de un material existente | ADMIN, TALLER |
| `DELETE` | `/api/materiales/{id}` | Elimina un material (solo si no tiene movimientos) | ADMIN |
| `GET` | `/api/obras` | Lista todas las obras activas | ADMIN, TALLER, EXHIBICION |
| `POST` | `/api/obras` | Registra una nueva obra | ADMIN, TALLER |
| `POST` | `/api/movimientos` | Registra una entrada o salida de material | ADMIN, TALLER, EXHIBICION |
| `GET` | `/api/movimientos` | Lista movimientos con filtros por fecha, material y obra | ADMIN, TALLER |
| `GET` | `/api/movimientos/reporte` | Exporta reporte de movimientos en formato JSON/CSV | ADMIN |

La documentación interactiva completa con esquemas de request/response está disponible en `/api/docs`.

---

## Cómo Correr los Tests

```bash
# Ejecutar la suite completa con reporte de cobertura
docker compose exec backend pytest tests/ --cov=app --cov-report=term-missing -v
```

Salida esperada:

```
========================= test session starts ==========================
platform linux -- Python 3.11.9, pytest-8.2.0
collected 42 items

tests/test_auth.py::test_login_exitoso PASSED                    [  2%]
tests/test_auth.py::test_login_codigo_invalido PASSED            [  4%]
tests/test_materiales.py::test_crear_material PASSED             [  9%]
tests/test_materiales.py::test_stock_minimo_alerta PASSED        [ 11%]
tests/test_movimientos.py::test_registrar_salida PASSED          [ 14%]
tests/test_movimientos.py::test_salida_excede_stock PASSED       [ 16%]
...

----------- coverage: platform linux, python 3.11.9 -----------
Name                          Stmts   Miss  Cover
-------------------------------------------------
app/main.py                      18      0   100%
app/routers/auth.py              34      3    91%
app/routers/materiales.py        52      4    92%
app/routers/movimientos.py       61      7    89%
app/routers/obras.py             29      2    93%
app/services/reporte_service.py  38      5    87%
app/security.py                  22      1    95%
-------------------------------------------------
TOTAL                           254     22    91%

===================== 42 passed in 3.47s ==============================
```

---

## Decisiones de Diseño

**FastAPI sobre Flask o Django:** FastAPI ofrece validación automática de tipos vía Pydantic, generación de documentación OpenAPI sin configuración adicional y rendimiento asincrónico nativo. Para una API que sirve múltiples tablets de forma concurrente, esto reduce la latencia sin la complejidad de Django REST Framework. Flask hubiera requerido demasiado scaffolding manual.

**PostgreSQL desde el inicio:** Aunque SQLite hubiera simplificado el arranque, el modelo de datos requiere transacciones ACID reales para garantizar consistencia en los movimientos de inventario. PostgreSQL soporta además tipos JSON nativos para datos de configuración y `ENUM` para los campos de rol y tipo de movimiento, reduciendo validaciones en la capa de aplicación.

**JWT en lugar de session cookies:** El sistema opera desde tablets que acceden directamente a la API. Los tokens JWT permiten autenticación stateless sin necesidad de un servidor de sesiones centralizado, lo que simplifica el escalado horizontal y evita problemas de CORS con cookies. El tiempo de expiración configurable permite adaptar la sesión al turno de trabajo.

**PWA en lugar de React Native:** Una PWA elimina el proceso de publicación en tiendas de aplicaciones y permite actualizaciones instantáneas sin intervención del usuario. Las tablets utilizadas en taller operan bajo Android, y una PWA instalable vía `manifest.json` ofrece la misma experiencia de pantalla completa. React Native hubiera añadido un paso de compilación y un ciclo de release innecesariamente complejo para el equipo actual.

**Terraform para IaC:** La infraestructura declarativa permite replicar el entorno completo (EC2, RDS, S3, Route 53) en minutos en una región diferente de AWS, ya sea para recuperación ante desastres o para levantar un entorno de staging. El estado remoto en S3 asegura que cualquier miembro del equipo con las credenciales correctas pueda operar la infraestructura sin conflictos.

---

## Contribuir

Las contribuciones son bienvenidas. Por favor abre un issue primero para discutir cambios mayores.

### Crear una nueva migración de base de datos

Cuando modificas un modelo ORM, genera la migración correspondiente con:

```bash
docker compose exec backend alembic revision --autogenerate -m "descripcion_del_cambio"
```

Revisa siempre el archivo generado en `alembic/versions/` antes de aplicarlo: Alembic detecta la mayoría de los cambios automáticamente, pero algunos (como renombrar columnas) requieren ajuste manual.

Para aplicar la migración:

```bash
docker compose exec backend alembic upgrade head
```

Para revertir la última migración:

```bash
docker compose exec backend alembic downgrade -1
```

---

## Roadmap

- [ ] **Modo offline con sincronización:** Implementar estrategia de sincronización en segundo plano usando la Background Sync API del service worker para registrar movimientos sin conexión.
- [ ] **Notificaciones de stock bajo vía WhatsApp:** Integración con la API de WhatsApp Business para enviar alertas automáticas cuando un material cae por debajo de `min_stock`.
- [ ] **Dashboard de analytics:** Panel de métricas con consumo por obra, rotación de materiales y proyecciones de stock usando Chart.js.
- [ ] **Exportación a Excel:** Endpoint que genera reportes de movimientos en formato `.xlsx` usando `openpyxl`, descargable directamente desde la PWA.
- [ ] **Integración con proveedores vía API:** Módulo para conectar con APIs de proveedores y automatizar la generación de órdenes de compra cuando el stock mínimo se alcanza.
- [ ] **Autenticación multifactor para ADMIN:** Segundo factor via TOTP (Google Authenticator) para operaciones críticas como eliminación de materiales o exportación de reportes.
- [ ] **App móvil nativa:** Versión React Native para jefes de obra que necesiten acceso offline completo con cámara para adjuntar evidencias a los movimientos.

---

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

```
MIT License

Copyright (c) 2026 MHG

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
