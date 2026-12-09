# Tablero de series del SIE (Banxico)

Herramientas de Visualización · ED.03.03 Evidencia de Desempeño

Dashboard hecho con Streamlit que consulta la API del SIE del Banco de México
y muestra una o varias series económicas (por defecto, el tipo de cambio FIX,
clave `SF43718`).

## Gráficas

1. La serie y su tendencia (o comparación en base 100 si se piden varias claves)
2. Cambio de un mes a otro
3. Qué tan movido estuvo cada año (boxplot de variación diaria)
4. Distancia al máximo del periodo (caída desde el pico más alto)

## Cómo ejecutarlo

```
pip install -r requirements.txt
streamlit run dashboard_banxico.py
```

## Token

El token del SIE se pide gratis en
https://www.banxico.org.mx/SieAPIRest/service/v1/token

Crea el archivo `.streamlit/secrets.toml` con una sola línea:

```
banxico_token = "tu-token"
```

Ese archivo está en `.gitignore` y no se sube al repositorio. También se puede
usar la variable de entorno `BANXICO_TOKEN`.

## Capturas

Ver la carpeta `evidencia/` (si se incluye).
