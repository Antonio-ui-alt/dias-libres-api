# API de días libres

API en Python con FastAPI y PostgreSQL. El esquema sigue la imagen: `id`, `email`, `vacation_days` y `sick_days`. Render crea la base PostgreSQL `dias_libres` al desplegar el Blueprint.

## Abrir en Visual Studio Code

Abre esta carpeta en Visual Studio Code. El servicio necesita Python 3.10 o posterior.

## Ejecutar localmente

En PowerShell, desde esta carpeta:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:DATABASE_URL = "postgresql://usuario:clave@localhost:5432/dias_libres"
$env:API_KEY = "una-clave-local-larga-y-aleatoria"
uvicorn app:app --reload
```

Abre `http://127.0.0.1:8000/docs` para explorar y usar la API.

## Rutas

| Método | Ruta | Uso |
|---|---|---|
| GET | `/api/dias-libres` | Lista todos los registros |
| GET | `/api/dias-libres/{id}` | Consulta uno |
| POST | `/api/dias-libres` | Crea uno |
| PUT | `/api/dias-libres/{id}` | Reemplaza todos sus campos |
| PATCH | `/api/dias-libres/{id}` | Actualiza solo los campos enviados |
| DELETE | `/api/dias-libres/{id}` | Elimina uno |
| GET | `/health` | Comprueba API y conexión con la base |

Ejemplo para `POST`:

```json
{
  "email": "persona@ejemplo.com",
  "vacation_days": 12,
  "sick_days": 5
}
```

El campo `email` es único. La API valida que los días sean enteros no negativos. Las rutas `/api/dias-libres` requieren la cabecera `X-API-Key`; `/health` queda disponible para comprobar el servicio. En `/docs`, usa **Authorize** para ingresar la clave.

Ejemplo de petición autenticada:

```powershell
Invoke-RestMethod -Headers @{ "X-API-Key" = $env:API_KEY } -Uri "http://127.0.0.1:8000/api/dias-libres"
```

## Publicación

El código público está en [Antonio-ui-alt/dias-libres-api](https://github.com/Antonio-ui-alt/dias-libres-api). El Blueprint de Render crea la API y la base `dias_libres`, conecta `DATABASE_URL` y genera `API_KEY` como variable secreta. Render muestra la URL del servicio al terminar. Las bases gratuitas de Render caducan a los 30 días.

La captura contenía correos personales: no se incluyen en el repositorio. Conserva `API_KEY` en privado y envíala en la cabecera `X-API-Key` al usar las rutas de registros.
