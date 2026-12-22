# Proyecto final de análisis de datos

Proyecto final del bootcamp de análisis de datos de TripleTen, con tres casos de negocio y un plan de trabajo.

| Notebook | Caso | Herramientas |
|---|---|---|
| `01_plan_de_trabajo.ipynb` | Descomposición del proyecto: alcance, entregables, riesgos y plan | Planeación |
| `02_prueba_ab_recomendaciones.ipynb` | Prueba A/B de un nuevo sistema de recomendaciones en una tienda en línea | pandas, pruebas z de proporciones |
| `03_sql_servicio_de_libros.ipynb` | Consultas sobre la base de datos de un servicio de lectura | SQL (PostgreSQL), SQLAlchemy |
| `04_telecom_operadores_ineficaces.ipynb` | Identificar operadores ineficaces en un servicio de telefonía virtual | pandas, métricas por operador, Mann-Whitney |

## Resultados principales

- **Prueba A/B:** la prueba no cumplió la especificación (menos participantes, grupos desbalanceados, usuarios en otra prueba y una campaña de marketing en paralelo) y el grupo B no mejoró el embudo; en la vista de producto convirtió significativamente menos. Recomendé no lanzar el sistema y repetir el experimento bien diseñado.
- **SQL:** 819 libros publicados después del 1 de enero de 2000; Penguin Books es la editorial con más libros de más de 50 páginas (42); los usuarios que calificaron más de 50 libros escriben en promedio 24.33 reseñas.
- **Telecomunicaciones:** definí ineficacia con reglas operativas y cuantiles (llamadas entrantes perdidas, tiempo de espera y baja actividad saliente según el perfil del cliente), la validé con pruebas estadísticas y propuse alertas semanales y metas por tipo de cliente.

## Datos

- **Prueba A/B:** los cuatro archivos están en `data/`.
- **SQL:** el notebook se conecta a una base PostgreSQL del curso. Las credenciales no están en el repositorio: se leen de variables de entorno (ver `.env.example`). Los resultados quedan guardados en el notebook.
- **Telecomunicaciones:** los archivos `telecom_dataset_us.csv` y `telecom_clients_us.csv` son del curso y no están incluidos; los resultados quedan guardados en el notebook.

## Cómo correrlo

```bash
pip install -r requirements.txt
jupyter notebook
```
