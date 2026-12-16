# AutoVision

AutoVision es una aplicación web para la lectura automática de placas vehiculares (ALPR) y el control operativo de un parqueadero. Permite capturar o cargar la imagen de un vehículo, extraer la matrícula, mostrar una lectura asistida para validación humana y registrar los movimientos de entrada y salida con trazabilidad de tiempos.

[Aplicación web](https://auto-vision-gamma.vercel.app/) · [API (Swagger)](https://autovision-lite-test.onrender.com/docs) · [Estado de la API](https://autovision-lite-test.onrender.com/health) · [Esquema OpenAPI](https://autovision-lite-test.onrender.com/openapi.json)

## Qué hace la aplicación

AutoVision cubre el flujo completo de operación de un parqueadero, desde la lectura de la placa hasta la consulta del uso del servicio:

- **Captura y lectura de placa.** La interfaz ofrece vista de cámara en vivo y carga manual de imágenes (JPEG, PNG o WebP). Al escanear, el backend detecta la placa, genera el recorte, ejecuta OCR sobre la matrícula y devuelve la lectura junto con su nivel de confianza.
- **Validación humana antes de registrar.** El escaneo no crea ni cierra visitas: solo prepara la lectura. El operador revisa el recorte y el texto reconocido, puede corregir la matrícula y luego confirma la acción. Cuando la lectura automática no es concluyente, la aplicación permite ingresar la placa manualmente.
- **Información complementaria de la lectura.** Además de la matrícula, el sistema intenta leer la leyenda inferior de la placa (por ejemplo, el municipio) y estima visualmente el tipo de servicio cuando la imagen ofrece evidencia suficiente. Estos campos se reportan con su estado de certeza y no sustituyen una verificación oficial.
- **Control de ingresos y salidas.** Registra la entrada de un vehículo con hora del servidor, impide duplicar una visita activa para la misma placa y permite cerrar la visita al momento de la salida, calculando la duración final.
- **Seguimiento operativo.** Muestra los vehículos que se encuentran actualmente dentro del parqueadero, su hora de ingreso y el tiempo de permanencia en segundos.
- **Consulta de padrón interno.** Permite consultar una placa contra un registro interno del parqueadero para identificar si el vehículo está registrado, no registrado o inactivo. Los datos personales asociados al registro se exponen únicamente a usuarios con rol administrador.
- **Reporte de uso acumulado.** Calcula el uso por placa dentro de un periodo, sumando la porción de las visitas cerradas que se solapan con el intervalo consultado e informando por separado la permanencia de una visita abierta.
- **Acceso a consulta externa.** La interfaz incluye un acceso al portal oficial de SIMIT para consulta de comparendos; esta consulta se realiza en el portal externo y es independiente del registro de movimientos.

## Arquitectura

La solución está separada en dos servicios:

- **Frontend (Django):** entrega la interfaz web, las vistas operativas y los recursos estáticos.
- **Backend (FastAPI):** expone la API, valida los datos, ejecuta la inferencia de visión por computadora y persiste la información del parqueadero.

```mermaid
flowchart LR
    UI["Frontend Django\nVercel"] -->|"HTML, CSS y JavaScript"| Browser["Navegador"]
    Browser -->|"HTTPS (imagen / JSON)"| API["API FastAPI\nRender"]
    API --> Vision["Detección de placa + OCR\n(CPU)")
    API --> DB["Persistencia\nSQLite / PostgreSQL"]
```

El navegador se comunica directamente con la API. FastAPI documenta el contrato con OpenAPI/Swagger, valida las solicitudes con Pydantic y administra el estado de visitas y padrón mediante SQLAlchemy.

## Perfiles de inferencia

El backend puede ejecutar distintos perfiles de visión, seleccionados con la variable `AUTOVISION_MODEL_PROFILE`. Todos exponen el mismo contrato de API.

| Perfil | Detector (640 px) | OCR | Uso recomendado |
| --- | --- | --- | --- |
| `ultralite` | YOLOv8n + ONNX Runtime | RapidOCR (PP-OCRv4 mobile) | Despliegue liviano / demo |
| `lite` | YOLOv8n + PyTorch | EasyOCR | Ejecución local en CPU |
| `full` | YOLOv8m + PyTorch | PaddleOCR | Equipos locales con mayor capacidad |

La documentación técnica de modelos, pesos y evaluación se encuentra en [`backend/app/vision/README.md`](backend/app/vision/README.md).

## API principal

| Método | Ruta | Descripción | Acceso (con auth activa) |
| --- | --- | --- | --- |
| `GET` | `/health` | Comprobación de estado del servicio | Público |
| `POST` | `/api/v1/parking/scan-plate` | Analiza una imagen y devuelve la lectura de la placa | Operador |
| `POST` | `/api/v1/parking/entry` | Registra el ingreso de una placa confirmada | Operador |
| `GET` | `/api/v1/parking/active` | Lista vehículos con visita abierta | Operador |
| `POST` | `/api/v1/parking/exit` | Cierra una visita por su identificador | Operador |
| `POST` | `/api/v1/parking/registry/lookup` | Consulta una placa en el padrón interno | Operador (datos personales: administrador) |
| `GET` | `/api/v1/parking/usage` | Reporta uso acumulado por placa y periodo | Administrador |

El rol administrador puede ejecutar también las operaciones de operador. El detalle de esquemas, parámetros y respuestas de error está disponible en Swagger.

## Ejecución local

### Requisitos

- Python 3.12
- Git
- (Opcional, Linux) Bash para usar `dev.sh`

### 1. Clonar el repositorio

```bash
git clone https://github.com/22CarlosNarvaez/AutoVision.git
cd AutoVision
```

### 2. Backend

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-ultralite.txt
cp .env.example .env
```

Configura en `backend/.env` el perfil y el detector (ejemplo para `ultralite`):

```dotenv
AUTOVISION_MODEL_PROFILE=ultralite
AUTOVISION_ALLOW_WEIGHTS_DOWNLOAD=true
AUTOVISION_WEIGHTS_ULTRALITE_URL=https://github.com/Yojemr/AutoVision/releases/download/ultralite-onnx-v1/yolov8n-license-plate-de-640.onnx
AUTOVISION_WEIGHTS_ULTRALITE_SHA256=e7edf1cdcf103610fd31bd17c8e7cee7db454ca64d3415580442f5d3c3dc4c11
```

Inicia la API:

```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

> En PowerShell: activa el entorno con `.\.venv\Scripts\Activate.ps1` y copia el archivo de entorno con `Copy-Item .env.example .env`.
> Para probar el flujo sin cargar modelos, usa `AUTOVISION_LOAD_MODELS=false` (el escaneo automático quedará deshabilitado).

### 3. Frontend

En otra terminal, desde la raíz del proyecto:

```bash
cd frontend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py runserver 127.0.0.1:8001
```

Aplicación local: [http://127.0.0.1:8001/](http://127.0.0.1:8001/) · API local: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

Por defecto el frontend apunta a `http://127.0.0.1:8000`. Para cambiar la URL de la API, define `AUTOVISION_API_URL` antes de iniciar Django.

En Linux, con ambos entornos creados, también puedes usar `./dev.sh start` (comandos disponibles: `start`, `stop`, `restart`, `status`, `logs`).

## Configuración relevante

| Variable | Servicio | Descripción |
| --- | --- | --- |
| `AUTOVISION_API_URL` | Frontend | URL base del backend. |
| `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS` | Frontend | Configuración base de Django. |
| `AUTOVISION_CORS_ORIGINS` | Backend | Orígenes permitidos para consumir la API desde el navegador. |
| `AUTOVISION_DATABASE_URL` | Backend | Cadena de conexión de la base de datos. |
| `AUTOVISION_SEED_DEMO` | Backend | Carga datos ficticios de demostración. |
| `AUTOVISION_AUTH_ENABLED`, `AUTOVISION_OPERATOR_TOKEN`, `AUTOVISION_ADMIN_TOKEN` | Backend | Habilita autenticación por rol. |
| `AUTOVISION_MODEL_PROFILE`, `AUTOVISION_LOAD_MODELS`, `AUTOVISION_ALLOW_WEIGHTS_DOWNLOAD` | Backend | Controlan el perfil y la carga de modelos de visión. |

Los archivos de referencia son [`backend/.env.example`](backend/.env.example) y [`frontend/.env.example`](frontend/.env.example).

## Pruebas

Desde la raíz del proyecto, con el entorno del backend activo:

```bash
python -m pip install pytest httpx ruff "Django>=5.2,<5.3"
python -m ruff check --isolated --no-cache backend frontend .github/ci
python -m pytest -ra --import-mode=importlib .github/ci backend/tests frontend/tests
```

El repositorio incluye pruebas de API, persistencia, utilidades de visión y vistas del frontend, además de flujos de verificación en GitHub Actions.

## Despliegue

| Componente | Plataforma | Directorio raíz | Nota |
| --- | --- | --- | --- |
| Backend (FastAPI) | Render | `backend/` | Inicio: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`. Salud: `/health`. |
| Frontend (Django) | Vercel | `frontend/` | Configuración detallada en [`frontend/DEPLOYMENT.md`](frontend/DEPLOYMENT.md). |

Para conservar el historial entre reinicios en producción se recomienda una base de datos persistente (por ejemplo, PostgreSQL). El archivo [`render.yaml`](render.yaml) incluye una referencia de aprovisionamiento.

## Consideraciones de seguridad y alcance

- La cámara requiere permisos del navegador y contexto seguro (HTTPS) fuera de `localhost`.
- El escaneo es una ayuda operativa: el registro de movimientos se realiza solo tras confirmación del operador.
- La estimación de servicio y la lectura de leyenda son orientativas y dependen de la calidad de la imagen.
- El padrón incluido para demostración utiliza datos ficticios; no se deben cargar datos reales ni secretos en el repositorio.
- En producción se recomienda habilitar autenticación, restringir CORS al origen del frontend y desactivar el modo debug de Django.

## Estructura del repositorio

```text
AutoVision/
├── backend/
│   ├── app/api/         # Rutas, esquemas y seguridad de la API
│   ├── app/parking/     # Modelo de dominio, reglas y persistencia
│   ├── app/vision/      # Detección, OCR, perfiles y evaluación
│   └── tests/           # Pruebas del backend
├── frontend/
│   ├── config/          # Configuración Django/WSGI
│   ├── parking/         # Vistas y rutas de la interfaz
│   ├── templates/       # Plantillas HTML
│   └── static/          # Recursos estáticos (JS/CSS/assets)
├── .github/             # Workflows y utilidades de CI
├── AGENTS.md            # Guía técnica del proyecto
└── CONTRIBUTING.md      # Flujo de contribución
```

## Equipo

Proyecto colaborativo desarrollado como parte del Taller de Python, ML y FastAPI (ADSO - SENA).

| Integrante | GitHub |
| --- | --- |
| Juan Esteban Maya Rodríguez | [Yojemr](https://github.com/Yojemr) |
| Carlos Arturo Narváez Zambrano | [22CarlosNarvaez](https://github.com/22CarlosNarvaez) |
| John David Díaz Correa | [johndaviddiax-ai](https://github.com/johndaviddiax-ai) |
| Kevin Alejandro Osorio Parra | [kevin28052018y-afk](https://github.com/kevin28052018y-afk) |
| Joan Stiven Rios Valderrama | [joanstvn](https://github.com/joanstvn) |

## Documentación adicional

- [Guía técnica y criterios del proyecto](AGENTS.md)
- [Flujo de contribución](CONTRIBUTING.md)
- [Detalle de visión y modelos](backend/app/vision/README.md)
- [Despliegue del frontend](frontend/DEPLOYMENT.md)
