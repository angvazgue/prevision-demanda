# Previsión de la demanda eléctrica horaria en España

Modelo que predice, con un día de antelación, la demanda eléctrica de cada hora en la España peninsular. Usa datos públicos de Red Eléctrica (REE) y meteorología de Open-Meteo.

**Resultado:** el modelo final (LightGBM) se equivoca de media un **2,05 %** (566 MW) en un año completo de test (dic 2025 – nov 2026). Eso es **un 59 % menos de error** que la referencia ingenua de repetir lo de la semana pasada.

| Modelo | MAE test (MW) | MAPE test (%) |
|---|---|---|
| Baseline: "igual que la semana pasada" | 1.363 | 4,98 |
| Regresión lineal (calendario + retardos) | 977 | 3,60 |
| **LightGBM final** | **566** | **2,05** |

---

## Qué hace el proyecto

1. **Datos:** demanda horaria peninsular de la API REData de REE (enero 2022 – noviembre 2026), más la temperatura y la radiación solar horarias de 5 ciudades (Open-Meteo).
2. **Calidad de datos:** detección y corrección de un fallo en la fuente (ver abajo).
3. **Análisis exploratorio:** patrones diarios, semanales y anuales, festivos y autocorrelación.
4. **Modelos:** baseline, regresión lineal y LightGBM. Las variables se eligen analizando los errores del modelo anterior.
5. **Validación honesta:** entrenamiento, validación y test separados por fechas. El test se evalúa una sola vez.

## Hallazgos destacados

### 1. Un fallo en los datos oficiales
Desde el 1/11/2024, la primera hora de cada día **en hora UTC** (la 1:00 en invierno y las 2:00 en verano en España) aparece inflada unas 1,6 veces en los datos de REE. Parece que la hora se cuenta dos veces al agregar. Un umbral fijo solo detectaba unos 580 de los 760 casos. Comparando cada hora con sus vecinas se identificó el patrón exacto, y esas horas se corrigieron por interpolación. Los datos en bruto se conservan intactos.

![Fallo de medianoche antes y después](figuras/fallo_medianoche.png)

La caída a casi cero del **28 de abril de 2025** no es un error: es el apagón peninsular. Se excluye del entrenamiento junto con la semana siguiente, cuyos retardos de 7 días todavía lo "ven".

### 2. Los patrones que el modelo tiene que aprender
![Patrones](figuras/patrones.png)

- **Día:** mínimo a las 4-5 h y máximo a las 20-21 h, con un valle a las 16 h.
- **Semana:** el fin de semana no solo es más bajo, también **empieza más tarde**. El efecto de la hora depende del día (una interacción que los árboles aprenden solos).
- **Año:** forma de "W", con picos en invierno (calefacción) y en verano (aire acondicionado). La temperatura influye de forma no lineal.
- **Festivos:** un festivo entre semana se comporta como un domingo.

![Perfil semanal](figuras/perfil_semanal.png)

### 3. Mejorar el modelo analizando sus errores
Cada grupo de variables nuevo salió de mirar **dónde fallaba el modelo anterior** (resultados en el periodo de validación, dic 2024 – nov 2025):

| Paso | MAPE validación |
|---|---|
| LightGBM básico (calendario + retardos de 24 h y 168 h) | 2,42 % |
| + temperatura | 2,22 % |
| + festivos regionales y "retardos contaminados" | 2,03 % |
| + radiación solar | 1,97 % |
| + ajuste de hiperparámetros | 1,92 % |

- **Festivos regionales:** los peores días eran Jueves Santo, Lunes de Pascua o San Juan, que no son festivos nacionales. Se añadió el **% de la población peninsular con festivo** cada día.
- **Retardos que engañan:** el día después de un festivo, el valor de "ayer" es anormalmente bajo y el modelo predecía de menos. Se añadió si ayer o hace una semana era festivo.
- **Autoconsumo solar:** el error era máximo a mediodía. La hipótesis era que las placas en tejados reducen la demanda de red los días soleados. Al añadir la radiación solar, el error bajó **solo** en las horas de sol, lo que confirma la hipótesis.

![Errores y ejemplo](figuras/errores_y_ejemplo.png)

## Decisiones metodológicas

- **Sin data leakage:** solo se usa información conocida con al menos 24 h de antelación. Por eso los retardos son de 24 h y 168 h, aunque el de 1 h esté más correlacionado.
- **Tres periodos por fechas:** entrenamiento (ene 2022 – nov 2024), validación (dic 2024 – nov 2025) para elegir variables e hiperparámetros, y test (dic 2025 – nov 2026), evaluado una sola vez.
- **Métricas:** MAE (en MW) y MAPE (en %, la más habitual en el sector).

## Limitaciones

- Se usa la meteorología **observada**, no la **prevista** el día anterior, así que el error en producción sería algo mayor.
- La temperatura es la media simple de 5 ciudades, sin ponderar por población.
- Los peores días siguen siendo festivos y días cercanos a ellos (8 y 9 de diciembre, 6-8 de enero), además de las vacaciones de Navidad. Los puentes y los festivos locales no se modelan.
- Solo cubre el sistema peninsular (sin Baleares, Canarias, Ceuta ni Melilla).

## Siguientes pasos

- Comparar con la previsión oficial de REE (disponible en su API).
- Usar previsiones meteorológicas reales y automatizar una previsión diaria.
- Ponderar la temperatura por población y modelar los puentes.

## Cómo ejecutarlo

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (Mac/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```

Ejecuta los notebooks en orden: `01_datos.ipynb` (descarga y limpieza), `02_analisis_exploratorio.ipynb` y `03_modelos.ipynb`.

En Windows, LightGBM necesita el [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## Datos

- Demanda: [REE, API REData](https://www.ree.es/es/apidatos), sistema peninsular, resolución horaria.
- Meteorología: [Open-Meteo Historical Weather API](https://open-meteo.com/).
- Festivos: librería [`holidays`](https://pypi.org/project/holidays/).

Proyecto personal, hecho con datos públicos.
