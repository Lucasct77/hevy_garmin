# Garmin → Hevy

## Requisitos

- Python 3.9 o posterior y Jupyter Notebook.
- Una clave personal de Garmin Connect y una API key de Hevy Pro.

Instala las dependencias:

```powershell
python -m pip install -r requirements.txt
```

Configura las claves como variables de entorno (no las guardes en el repositorio):

```powershell
$env:GARMIN_PERSONAL_API_KEY = "tu-clave-personal-de-garmin"
$env:HEVY_API_KEY = "tu-api-key-de-hevy"
```

Abre y ejecuta [sincronizar_garmin_hevy.ipynb](./sincronizar_garmin_hevy.ipynb)
celda a celda. El notebook consulta eventos Hevy `updated` desde hace 30 días y
actividades Garmin del mismo periodo, cuenta natación, cinta y carrera, forma
el JSON de carga y omite las fechas que ya tengan workout de esa categoría.

Nota: la API documenta `/v1/workouts/events` como eventos de actualización o
eliminación, no como una lista completa de workouts nuevos. Por eso el notebook
usa eventos `updated` para detectar duplicados, pero no puede detectar desde
ese endpoint, por sí solo, un workout creado que no haya generado una
actualización posterior.

La última celda tiene `DRY_RUN = True` para previsualizar. Después de revisar
el resultado, cambia a `False` para permitir la subida a Hevy.

## Documentación

- [API pública de Hevy](https://api.hevyapp.com/docs/)
- [Garmin Connect Personal API](https://developer.garmin.com/gc-developer-program/personal/personal-api/)
