# Restaurant customers in the US: EDA, Yelp API integration and segmentation

**English** · [Español](#español)

Exploratory analysis of 30,000 restaurant customers across 10 US cities, enriched with 1,000 restaurant records pulled from the Yelp API, ending in a customer segmentation and concrete business recommendations. The goal was to answer: where do customers spend the most, what drives spending, who the top spenders are, where memberships sell, and how age relates to alcohol consumption.

Capstone project for Module 1 of my Data Science program. The customer dataset was provided by the course.

**Stack:** Python · pandas · NumPy · matplotlib · requests (Yelp Fusion API) · Jupyter

## Key findings

- **Socioeconomic tier drives spending.** Among customers who eat out, a Low-tier customer visits about 2 times a month and spends USD 12 per meal; a Very High-tier customer visits 7.5 times and spends USD 64.
- **48% of customers generate 83% of spending.** The Premium (Very High tier) and High-value (High tier) segments are the commercial priority; Premium alone is 18.3% of customers and 50.2% of spending.
- **Income looks predictive, but it isn't within tiers.** Income and monthly spending correlate at 0.71 across the full base, but close to 0 inside each tier: the relationship only exists between tiers.
- **Miami leads** in monthly spending (about USD 226 per customer) and membership rate (53.2%).
- **Food preference doesn't identify top spenders.** 95.8% of the top 10% are Very High tier, and their food preferences are almost identical to everyone else's.
- **Chicago opportunity from Yelp data:** steakhouses serve the most requested preference (29.5% of Chicago customers) yet have the lowest Yelp rating (4.0) and the highest price level (2.9 of 4), which points to room for a mid-priced, good-quality concept.

## Analytical decisions worth noting

- **Within-group comparisons to avoid confounding.** The 0.71 income–spending correlation disappears inside each tier, and members and non-members of the same tier spend almost the same (High: USD 191 vs 192). So I recommend against selling membership as something that increases spending: the data shows membership reflects tier, not that it causes more spending.
- **No invented values.** Impossible ages (−5 and 300, 207 rows) and negative visit frequencies (1,547 rows) were set to missing instead of imputed, since the real value is unknown. Missing food preferences became their own "Not specified" group so those customers aren't lost.
- **Per-meal averages exclude zero-visit customers**, who would otherwise drag the average down artificially.
- **Revenue scenarios are labeled as illustrative, not forecasts**, and the limitations are stated: no dates (no retention or trend analysis), an assumed monthly visit frequency, and Yelp coverage limited to Chicago and the first 200 results per search.

## Segmentation

| Segment | Who | Customers | % customers | % spending | USD / month |
|---|---|---|---|---|---|
| Premium | Very High tier | 5,476 | 18.3% | 50.2% | 481 |
| High value | High tier | 9,038 | 30.1% | 32.8% | 191 |
| Growing | Medium tier | 9,325 | 31.1% | 15.0% | 85 |
| Occasional | Low tier, visits | 4,698 | 15.7% | 2.1% | 23 |
| To activate | Low tier, 0 visits | 1,463 | 4.9% | 0.0% | 0 |

Each segment has a recommended action and a KPI to track it (for example: retain Premium through experience rather than discounts; raise spend per visit for High value; increase visit frequency for Growing). Details are in [Recomendaciones.pdf](Documentacion/Recomendaciones.pdf).

## Project structure

| File | Content |
|---|---|
| [`Avances/Avance_EDA.ipynb`](Avances/Avance_EDA.ipynb) | Loading, cleaning, Chicago tabulation, analysis across all cities, Chicago vs Yelp comparison and segmentation |
| [`Avances/Avance_API_Yelp.ipynb`](Avances/Avance_API_Yelp.ipynb) | Yelp API connection, paginated extraction (offset/limit, rate-limit handling) and integration with the customer data |
| [`Avances/base_datos_restaurantes_USA_v2.csv`](Avances/base_datos_restaurantes_USA_v2.csv) | Input dataset: 30,000 rows, 17 columns |
| [`Documentacion/README.pdf`](Documentacion/README.pdf) | Technical documentation: data flow, what each notebook block does, cleaning decisions, statistical techniques |
| [`Documentacion/Recomendaciones.pdf`](Documentacion/Recomendaciones.pdf) | Business report: findings, segmentation and recommendations |

## How to run it

Run the notebooks from inside `Avances/` (paths are relative):

1. `Avance_EDA.ipynb`: cleans the data and writes `clientes_chicago_limpio.csv`. On the first run, Block 6 warns that the Yelp file is missing; that's expected.
2. `Avance_API_Yelp.ipynb`: requires a Yelp Fusion API key. Copy `.env.example` to `.env` in the repo root and set `YELP_API_KEY` (`.env` is git-ignored). Writes the Yelp and integrated CSV files.
3. Run `Avance_EDA.ipynb` again to see the Chicago vs Yelp comparison.

The saved notebook outputs show the results of the original run, so you can read them without an API key.

## Author

**Juan Pablo Luna Moreno** · Cali, Colombia · [GitHub](https://github.com/jplunamoreno2)

---

## Español

Análisis exploratorio de 30.000 clientes de restaurantes en 10 ciudades de Estados Unidos, complementado con 1.000 registros de restaurantes obtenidos de la API de Yelp. Termina en una segmentación de clientes y recomendaciones de negocio concretas. Las preguntas fueron: dónde se gasta más, qué explica el gasto, quiénes son los clientes de mayor gasto, dónde se venden más membresías y qué relación hay entre la edad y el consumo de alcohol.

Proyecto Integrador del Módulo 1 de mi programa de Data Science. La base de clientes la entregó el curso.

**Tecnologías:** Python · pandas · NumPy · matplotlib · requests (API de Yelp Fusion) · Jupyter

### Hallazgos principales

- **El estrato socioeconómico define el gasto.** Entre quienes comen fuera, un cliente de estrato Bajo visita restaurantes unas 2 veces al mes y gasta 12 USD por comida; uno de estrato Muy Alto, 7,5 veces y 64 USD.
- **El 48% de los clientes genera el 83% del gasto.** Los segmentos Premium (estrato Muy Alto) y Alto valor (estrato Alto) son la prioridad comercial; solo Premium es el 18,3% de los clientes y el 50,2% del gasto.
- **Los ingresos parecen explicar el gasto, pero no dentro de cada estrato.** La correlación entre ingresos y gasto mensual es de 0,71 en toda la base y cercana a 0 dentro de cada estrato: la relación existe solo entre estratos.
- **Miami lidera** en gasto mensual (unos 226 USD por cliente) y en porcentaje de membresías (53,2%).
- **La preferencia de comida no identifica a los que más gastan.** El 95,8% del top 10% es de estrato Muy Alto, y sus preferencias son casi iguales a las del resto.
- **Oportunidad en Chicago según Yelp:** Carnes es la preferencia más pedida (29,5% de los clientes de Chicago), pero sus restaurantes tienen la calificación más baja (4,0) y el precio más alto (2,9 de 4). Hay espacio para un concepto de carnes de precio medio y buena calidad.

### Decisiones de análisis

- **Comparaciones dentro de cada grupo para no confundir efectos.** La correlación de 0,71 desaparece dentro de cada estrato, y los clientes con y sin membresía del mismo estrato gastan casi lo mismo (Alto: 191 vs 192 USD). Por eso no recomiendo vender la membresía como algo que aumenta el gasto: la data muestra que refleja el estrato, no que cause más gasto.
- **No inventar datos.** Las edades imposibles (−5 y 300, 207 filas) y las frecuencias negativas (1.547 filas) quedaron vacías en lugar de imputarse, porque no se conoce el valor real. Las preferencias vacías pasaron a un grupo propio, "No especificado", para no perder esos clientes.
- **Los promedios por comida excluyen a los clientes con 0 visitas**, que bajarían artificialmente el promedio.
- **Los escenarios de ingreso se presentan como ilustrativos, no como proyecciones**, y las limitaciones quedan explícitas: la base no tiene fechas (no hay análisis de retención ni de tendencias), se asumió que la frecuencia de visita es mensual y los datos de Yelp cubren solo Chicago y los primeros 200 resultados por búsqueda.

### Segmentación

| Segmento | Quiénes son | Clientes | % clientes | % del gasto | USD al mes |
|---|---|---|---|---|---|
| Premium | Estrato Muy Alto | 5.476 | 18,3% | 50,2% | 481 |
| Alto valor | Estrato Alto | 9.038 | 30,1% | 32,8% | 191 |
| En crecimiento | Estrato Medio | 9.325 | 31,1% | 15,0% | 85 |
| Ocasional | Estrato Bajo que sí visita | 4.698 | 15,7% | 2,1% | 23 |
| Por activar | Estrato Bajo con 0 visitas | 1.463 | 4,9% | 0,0% | 0 |

Cada segmento tiene una acción recomendada y un indicador para medirla. Por ejemplo: retener a Premium con experiencia y no con descuentos, subir el gasto por visita en Alto valor y lograr más visitas en En crecimiento. El detalle está en [Recomendaciones.pdf](Documentacion/Recomendaciones.pdf).

### Cómo ejecutarlo

Los notebooks se corren desde la carpeta `Avances/`, porque las rutas son relativas:

1. `Avance_EDA.ipynb`: limpia los datos y genera `clientes_chicago_limpio.csv`. La primera vez, el Bloque 6 avisa que falta el archivo de Yelp; es normal.
2. `Avance_API_Yelp.ipynb`: requiere una API Key de Yelp Fusion. Copiar `.env.example` como `.env` en la raíz del repositorio y escribir ahí `YELP_API_KEY` (`.env` está en `.gitignore`). Genera los CSV de Yelp y la tabla integrada.
3. Volver a correr `Avance_EDA.ipynb` para ver la comparación de Chicago con Yelp.

Las salidas guardadas en los notebooks muestran los resultados de la ejecución original, así que se pueden leer sin API Key. La documentación técnica completa está en [README.pdf](Documentacion/README.pdf).

### Autor

**Juan Pablo Luna Moreno** · Cali, Colombia · [GitHub](https://github.com/jplunamoreno2)
