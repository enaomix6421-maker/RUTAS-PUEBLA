
# Rutas Puebla

Aplicación web para registrar, consultar, editar y eliminar paradas de transporte público en Puebla, México.

El proyecto fue desarrollado como parte del Sprint 1 de la asignatura Base de Datos en la Nube.

## Objetivo

Desarrollar una aplicación web que permita administrar paradas de transporte público mediante una API REST construida con FastAPI y una base de datos Redis Cloud.

Además, incorpora un mapa interactivo para visualizar geográficamente las paradas registradas.

## Tecnologías utilizadas

- **Python 3.11:** lenguaje de programación.
- **FastAPI:** desarrollo de la API REST.
- **Redis Cloud:** almacenamiento de información.
- **redis-py:** conexión entre Python y Redis.
- **Pydantic:** validación de datos.
- **HTML5:** estructura de la interfaz.
- **CSS3:** diseño y estilos.
- **JavaScript:** interacción y consumo de la API.
- **Leaflet:** integración del mapa interactivo.
- **OpenStreetMap:** mapas y datos geográficos.
- **Uvicorn:** servidor ASGI.

## Estructura del proyecto

```text
rutas-puebla/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── repository.py
│   └── routes.py
│
├── static/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Base de datos

El proyecto utiliza Redis Cloud para almacenar la información de las paradas.

Cada parada se guarda mediante una clave única con el siguiente formato:

`parada:{id}`

Ejemplo:

`parada:pue-001`

### Estructura de una parada

Cada registro contiene:

- `id`: identificador único.
- `nombre`: nombre de la parada.
- `colonia`: colonia donde se encuentra.
- `municipio`: municipio correspondiente.
- `latitud`: coordenada geográfica.
- `longitud`: coordenada geográfica.
- `rutas`: lista de rutas de transporte.
- `activa`: indica si la parada está activa.
- `creado_en`: fecha de creación.

## Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
cd rutas-puebla
```

### 2. Crear un entorno virtual

```bash
python -m venv .venv
```

Activar en Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Instalar dependencias

```bash
python -m pip install -r requirements.txt
```

### 4. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto.

Agregar la URL de conexión proporcionada por Redis Cloud:

```env
REDIS_URL=redis://default:TU_PASSWORD@TU_HOST:TU_PUERTO
```

No compartir ni subir el archivo `.env` al repositorio.

### 5. Ejecutar la aplicación

```bash
python -m uvicorn app.main:app --reload
```

## Acceso a la aplicación

Una vez iniciado el servidor:

- Aplicación web: http://127.0.0.1:8000/
- Documentación Swagger: http://127.0.0.1:8000/docs
- Verificación del servidor: http://127.0.0.1:8000/health

## Operaciones CRUD

La API permite realizar las siguientes operaciones:

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/paradas` | Registrar una parada |
| GET | `/paradas` | Consultar todas las paradas |
| GET | `/paradas/{id}` | Consultar una parada |
| PUT | `/paradas/{id}` | Editar una parada |
| DELETE | `/paradas/{id}` | Eliminar una parada |

## Mapa interactivo

El proyecto incorpora Leaflet y OpenStreetMap para visualizar las paradas registradas.

Características:

- Mapa centrado en Puebla.
- Marcadores para cada parada.
- Marcadores verdes para paradas activas.
- Marcadores rojos para paradas inactivas.
- Ventanas informativas con datos de cada parada.
- Botón para localizar una parada desde el listado.
- Actualización del mapa después de registrar, editar o eliminar paradas.

## Pruebas realizadas

Se verificó el funcionamiento de:

- Conexión con Redis Cloud.
- Registro de paradas.
- Consulta de todas las paradas.
- Consulta individual por identificador.
- Actualización de información.
- Eliminación de registros.
- Respuestas 404 para identificadores inexistentes.
- Persistencia de datos después de reiniciar el servidor.
- Registro y edición desde la interfaz web.
- Visualización y actualización de marcadores en el mapa.

## Proyecto académico

**Nombre:** Rutas Puebla  
**Sprint:** 1  
**Asignatura:** Base de Datos en la Nube

Proyecto desarrollado con fines académicos.
