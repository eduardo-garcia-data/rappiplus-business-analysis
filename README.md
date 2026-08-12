# RappiPlus: análisis integral del desempeño del negocio

Análisis de datos orientado a evaluar la rentabilidad, conversión, retención y experimentación A/B de RappiPlus utilizando Python, SQL y Power BI.

![Overview ejecutivo de RappiPlus](images/dashboard_overview.png)

## Resumen

Este proyecto transforma datos operativos y de comportamiento en recomendaciones accionables para el negocio. El análisis integra preparación de datos, métricas financieras, funnel de conversión, cohortes de retención, experimentación estadística y visualización ejecutiva.

## Resultados principales

| Área | Resultado |
|---|---|
| Rentabilidad | Beneficio estimado de **2,841,028.09** y margen aproximado de **29.91%** |
| Funnel | Conversión agregada de **80.04%** |
| Principal abandono | Pérdida de **958 usuarios** entre `begin_checkout` y `add_payment_info` |
| Retención | Entre **40% y 44%** durante las primeras tres semanas |
| Experimento A/B | Conversión de **16.29%** en tratamiento frente a **15.69%** en control |
| Significancia estadística | `p-value = 0.4161`; diferencia no significativa |

## Recomendaciones

- Investigar y optimizar la captura de información de pago.
- Analizar la rentabilidad por producto, categoría, país y canal.
- Profundizar la retención mediante segmentaciones de usuarios.
- Recopilar más evidencia antes de implementar definitivamente la variante experimental.
- Evaluar métricas adicionales como ingresos por usuario y abandono del checkout.

## Metodología

1. Validación y limpieza de los datos.
2. Cálculo de ingresos, costos, beneficio y margen.
3. Análisis del funnel de conversión.
4. Medición de retención por cohortes.
5. Prueba Z de dos proporciones para el experimento A/B.
6. Construcción de un dashboard ejecutivo en Power BI.

## Tecnologías

- Python
- pandas y NumPy
- Matplotlib
- SciPy
- SQL y PostgreSQL
- SQLAlchemy
- Power BI
- Jupyter Notebook

## Estructura del repositorio

```text
rappiplus-business-analysis/
├── dashboards/
│   └── RappiPlus_Dashboard.pbix
├── images/
│   ├── dashboard_overview.png
│   └── dashboard_detail.png
├── notebooks/
│   └── rappiplus_business_analysis.ipynb
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

## Explorar el proyecto

- [Abrir el análisis completo en Jupyter Notebook](notebooks/rappiplus_business_analysis.ipynb)
- [Descargar el dashboard de Power BI](dashboards/RappiPlus_Dashboard.pbix)

## Ejecución local

Instala las dependencias:

```bash
pip install -r requirements.txt
```

Abre el notebook:

```bash
jupyter notebook notebooks/rappiplus_business_analysis.ipynb
```

La sección SQL utiliza la variable de entorno `RAPPIPLUS_DATABASE_URL`. El archivo `.env.example` contiene únicamente un formato de referencia y no incluye credenciales reales.

## Dashboard de detalle

La segunda página permite analizar órdenes, ingresos, costos, utilidad y margen por producto mediante una navegación de drill-through.

![Detalle de rentabilidad por producto](images/dashboard_detail.png)

## Limitaciones

- La rentabilidad es una estimación basada en los costos de producto y marketing disponibles.
- No se incluyen posibles costos logísticos, administrativos, fiscales u operativos.
- El funnel agregado no representa necesariamente una secuencia estricta por usuario.
- El resultado del experimento A/B no aporta evidencia estadística suficiente para confirmar un efecto.
- Algunas fuentes SQL requieren acceso autorizado y no se distribuyen en este repositorio.