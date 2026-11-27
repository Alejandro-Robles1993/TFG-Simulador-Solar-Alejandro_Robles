# SolarEnergy CRM · Simulador fotovoltaico

CRM para empresas instaladoras de energía solar, desarrollado como **Proyecto de Fin de Grado** del ciclo de **Desarrollo de Aplicaciones Multiplataforma (DAM)**.

Permite digitalizar el proceso de venta: gestionar clientes y generar presupuestos técnicos y económicos de instalaciones fotovoltaicas de forma automática.

## Funcionalidades

- **Acceso seguro** para comerciales, con contraseñas cifradas mediante `bcrypt`.
- **Gestión de clientes (CRM):** datos de contacto, DNI/CIF y dirección de la obra.
- **Simulador fotovoltaico:** a partir del consumo anual y el precio de la energía calcula:
  - Potencia necesaria (kWp).
  - Inversión estimada.
  - Ahorro anual.
  - Periodo de amortización.
- **Historial de presupuestos** vinculado a cada cliente.
- **Editor de presupuestos** que recalcula el estudio en tiempo real.

## Tecnologías

| Parte | Tecnología |
| --- | --- |
| Backend | Python 3.9+ · [FastAPI](https://fastapi.tiangolo.com/) |
| Base de datos | MySQL · SQLAlchemy (ORM) |
| Frontend | HTML5 · CSS3 · [Bootstrap 5](https://getbootstrap.com/) · JavaScript (Fetch API, async/await) |
| Seguridad | Hashing de contraseñas con bcrypt · conexiones cifradas SSL/TLS |
| Despliegue | DigitalOcean App Platform y Managed Databases |

## Estructura del proyecto

| Archivo | Descripción |
| --- | --- |
| `main.py` | Punto de entrada de la aplicación y rutas de la API REST |
| `models.py` | Modelos de las tablas de la base de datos |
| `schemas.py` | Validación de datos de la API (Pydantic) |
| `logic.py` | Motor de cálculo de la simulación solar |
| `database.py` | Configuración de la conexión con SQLAlchemy |
| `static/index.html` | Interfaz de usuario y lógica del frontend |

## Ejecutar en local

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/Alejandro-Robles1993/TFG-Simulador-Solar-Alejandro_Robles.git
   cd TFG-Simulador-Solar-Alejandro_Robles
   ```

2. Crear y activar un entorno virtual:

   ```bash
   python -m venv venv
   # Windows
   .\venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```

3. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Configurar la conexión a una base de datos MySQL en `database.py`.

5. Arrancar el servidor:

   ```bash
   uvicorn main:app --reload
   ```

6. Abrir `http://127.0.0.1:8000` en el navegador. La documentación interactiva de la API está en `http://127.0.0.1:8000/docs`.

## Autor

**Alejandro Robles Moya** · Técnico Superior en Desarrollo de Aplicaciones Multiplataforma

- Portfolio: https://alejandro-robles.onrender.com
- LinkedIn: https://www.linkedin.com/in/alejandro-robles-moya-19b987384/

Tutor del proyecto: Damian Sulea
