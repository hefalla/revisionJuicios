# Sofía Plus — Versión Web

Herramienta para revisión de Juicios de Evaluación del SENA, accesible desde el navegador.

## Estructura

```
sofia_web/
├── app.py               ← Servidor Flask (punto de entrada)
├── sofia_backend.py     ← Lógica de automatización (Selenium + análisis)
├── templates/
│   └── index.html       ← Interfaz web
└── requirements.txt
```

## Instalación

```bash
pip install -r requirements.txt
```

Requiere Google Chrome o Microsoft Edge instalado en el sistema.

## Ejecutar (uso local)

```bash
python app.py
```

Abrir en el navegador: **http://localhost:5000**

## Despliegue en servidor (Ubuntu/Debian)

```bash
# Instalar Chrome headless
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list
sudo apt update && sudo apt install -y google-chrome-stable

# Instalar dependencias Python
pip install -r requirements.txt

# Correr con Gunicorn (producción)
pip install gunicorn
gunicorn app:app --bind 0.0.0.0:5000 --workers 1 --timeout 300
```

> ⚠️ Usa **1 solo worker** (`--workers 1`) porque el driver de Chrome es un recurso exclusivo.

## Variables de entorno

| Variable | Default      | Descripción                  |
|----------|--------------|------------------------------|
| `HOST`   | `127.0.0.1`  | IP de escucha                |
| `PORT`   | `5000`       | Puerto                       |

## Notas

- El servidor procesa **una tarea a la vez** (Chrome no se puede compartir entre sesiones simultáneas).
- Los archivos generados (.docx) se sirven directamente desde el servidor para descarga.
- El progreso se transmite en tiempo real via **Server-Sent Events (SSE)**.
