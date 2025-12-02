# 🍽️ Proyecto de Análisis de Clientes - Restaurantes USA

## 📋 Descripción General

Proyecto de análisis exploratorio de datos (EDA) que integra una base de datos de **30,000 clientes** de restaurantes en Estados Unidos con información de **940 restaurantes** obtenidos de la API de Yelp. El objetivo principal fue limpiar, transformar y analizar los datos para identificar patrones de comportamiento de consumo y oportunidades de mercado.

**Ciudad de Enfoque:** New York City (NYC)

---

## 🗂️ Estructura del Proyecto

```
├── Avance_EDA.ipynb                      # Análisis exploratorio y limpieza de datos
├── Avance_API_Yelp.ipynb                 # Extracción e integración de datos Yelp
├── base_datos_restaurantes_USA_v2_limpia.csv  # Dataset limpio (30,000 registros)
├── restaurantes_nyc_yelp.csv             # Restaurantes NYC extraídos de Yelp
├── recomendaciones.pdf                   # Documento de recomendaciones estratégicas
└── README.MD                             # Documentación del proyecto
```

---

## 🧹 Proceso de Limpieza de Datos

### Diagnóstico Inicial

| Variable | Problema Detectado | Cantidad Afectada |
|----------|-------------------|-------------------|
| Edad | Valores anómalos (-5, 300) y NaN | ~150 registros |
| Frecuencia de Visita | Valores negativos (-3) | ~50 registros |
| Promedio de Gasto | Valores 0 y NaN | ~500 registros |
| Preferencias Alimenticias | Valores NaN | ~200 registros |
| Teléfono/Correo | Nulos (~50%) | ~15,000 registros |

### Estrategias de Imputación Aplicadas

#### 1️⃣ Edad
- **Problema:** Valores imposibles (-5, 300) y valores nulos
- **Solución:** Imputación con **mediana = 49 años**
- **Justificación:** La mediana es robusta ante outliers y representa mejor el centro de la distribución de edades
- **Resultado:** Rango final 18-80 años (valores realistas)

#### 2️⃣ Frecuencia de Visita
- **Problema 1:** Valores negativos (-3) que carecen de sentido lógico
- **Solución 1:** Reemplazo con **mediana del dataset (3 visitas/mes)**
- **Justificación:** Una frecuencia de visita negativa es imposible en el contexto del negocio

- **Problema 2:** Valores en 0 detectados exclusivamente en **estrato socioeconómico Bajo**
- **Análisis Previo:** Se verificó que el 100% de los valores 0 pertenecían al estrato Bajo
- **Solución 2:** Imputación con **media del estrato Bajo (2.1 visitas/mes)**
- **Justificación:** Usar la media del mismo estrato mantiene la coherencia de la segmentación económica y evita sesgar los datos hacia estratos superiores

| Problema | Cantidad Afectada | Solución Aplicada | Valor Imputado |
|----------|-------------------|-------------------|----------------|
| Valores negativos (-3) | ~50 registros | Mediana global | 3 visitas/mes |
| Valores 0 (estrato Bajo) | ~100 registros | Media del estrato Bajo | 2.1 visitas/mes |

- **Resultado:** Rango final 1-10 visitas/mes (todos valores positivos y coherentes)

#### 3️⃣ Promedio de Gasto en Comida
- **Problema:** Valores en 0 y valores nulos
- **Análisis Previo:** Se detectó que los valores 0 estaban **exclusivamente en el estrato socioeconómico Bajo**
- **Solución Aplicada:**
  - Valores 0 en estrato Bajo → **Media del estrato Bajo ($14.22)**
  - Valores NaN sin patrón → **Media global ($37.78)**
- **Justificación:** Imputar con la media del propio estrato mantiene la coherencia de la segmentación económica

#### 4️⃣ Preferencias Alimenticias
- **Problema:** Valores nulos en variable categórica
- **Solución:** Imputación con **moda (valor más frecuente)**
- **Justificación:** Para variables categóricas, la moda es el método estándar de imputación

#### 5️⃣ Datos de Contacto (Teléfono y Correo)
- **Problema:** ~50% de valores nulos
- **Decisión:** **Sin modificación**
- **Justificación:** Son campos opcionales que no afectan el análisis de comportamiento. Imputar datos de contacto no sería ético ni útil.

---

## 📊 Análisis Exploratorio - NYC

Se filtró el dataset para enfocarse en **New York City**, obteniendo **4,769 clientes** para análisis detallado.

### Distribución por Género

| Género | Cantidad | Porcentaje |
|--------|----------|------------|
| Masculino | 2,432 | 51.0% |
| Femenino | 2,337 | 49.0% |

### Distribución por Estrato Socioeconómico

| Estrato | Clientes | Gasto Promedio | Frecuencia Visita |
|---------|----------|----------------|-------------------|
| Muy Alto | 1,035 | $80.73 | 7.2 veces/mes |
| Alto | 1,289 | $45.61 | 5.0 veces/mes |
| Medio | 1,305 | $30.13 | 3.6 veces/mes |
| Bajo | 1,140 | $14.22 | 2.1 veces/mes |

### Preferencias Alimenticias

| Preferencia | Cantidad | Porcentaje |
|-------------|----------|------------|
| Carnes | 1,195 | 25.1% |
| Mariscos | 1,186 | 24.9% |
| Italiana | 1,175 | 24.6% |
| Vegetariano | 1,213 | 25.4% |

### Consumo de Licor por Estrato

| Estrato | % Consume Licor | Diferencia en Gasto |
|---------|-----------------|---------------------|
| Muy Alto | 65.6% | +$8.50 vs no consume |
| Alto | 62.9% | +$6.20 vs no consume |
| Medio | 60.9% | +$4.80 vs no consume |
| Bajo | 62.4% | +$2.10 vs no consume |

### Membresía Premium

| Estrato | % con Membresía Premium |
|---------|-------------------------|
| Muy Alto | 96.3% |
| Alto | 67.2% |
| Medio | 15.8% |
| Bajo | 0.7% |

**Total NYC con membresía premium:** 37.2% (1,775 clientes)

---

## 🔍 Hallazgos y Correlaciones Clave

### 1️⃣ Relación Gasto-Estrato
- **Diferencia de gasto:** $66.51 entre estrato Muy Alto ($80.73) y Bajo ($14.22)
- **Correlación fuerte** entre nivel socioeconómico y gasto en restaurantes

### 2️⃣ Impacto del Consumo de Licor
- El **62.5%** de clientes NYC consumen licor
- Los consumidores de licor gastan en promedio **15-20% más** que los no consumidores
- Este patrón es consistente en todos los estratos

### 3️⃣ Adopción de Membresía Premium
- **Correlación directa** con estrato socioeconómico
- Prácticamente universal en estrato Muy Alto (96.3%)
- Casi inexistente en estrato Bajo (0.7%)

### 4️⃣ Frecuencia de Visita
- **Promedio NYC:** 4.1 visitas/mes
- Los clientes de estrato Muy Alto visitan **3.5 veces más** frecuentemente que los de estrato Bajo

---

## 🔗 Integración con API Yelp (Avance 2)

### Datos Extraídos

| Métrica | Valor |
|---------|-------|
| Restaurantes extraídos | 940 |
| Calificación promedio | 4.24 ⭐ |
| Total de reseñas | 357,193 |
| Restaurante más reseñado | Joe's Shanghai |

### Categorías Más Comunes en NYC

| Categoría | Cantidad |
|-----------|----------|
| Cocktail Bars | 137 |
| Italian | 128 |
| Seafood | 105 |
| Breakfast & Brunch | 77 |
| New American | 75 |
| Pizza | 58 |
| Mexican | 52 |
| Thai | 48 |

---

## ✅ Resultado Final del Dataset

| Métrica | Antes | Después |
|---------|-------|---------|
| Registros totales | 30,000 | 30,000 |
| Duplicados | 0 | 0 |
| Valores nulos críticos | ~900 | 0 |
| Edades válidas (18-80) | 98% | 100% |
| Gastos > 0 | 98% | 100% |
| Frecuencias positivas | 99% | 100% |

**Dataset limpio exportado:** `base_datos_restaurantes_USA_v2_limpia.csv`

---

## 🛠️ Tecnologías Utilizadas

- **Python 3.14**
- **Pandas** - Manipulación y análisis de datos
- **NumPy** - Operaciones numéricas
- **Requests** - Conexión a API REST
- **Jupyter Notebook** - Documentación interactiva

---

## 📁 Archivos Generados

| Archivo | Descripción |
|---------|-------------|
| `base_datos_restaurantes_USA_v2_limpia.csv` | Dataset de clientes limpio y procesado |
| `restaurantes_nyc_yelp.csv` | Restaurantes NYC extraídos de API Yelp |
| `restaurantes_nyc_yelp.json` | Datos completos en formato JSON |

---

## 👤 Autor

**Nassim**  
📅 Noviembre 2025

---

## 📌 Notas Técnicas

- La API de Yelp tiene un límite de 50 resultados por consulta
- Se implementó paginación con `offset` y estrategia de búsqueda por vecindarios para maximizar la extracción
- El offset máximo de Yelp es 240, por lo que se usaron múltiples ubicaciones (ZIP codes) para obtener 940 restaurantes


AVANCE 3


## 📋 Resumen del Avance 3: Visualización y Análisis

### 📊 Detalle de Gráficos y Hallazgos

| # | Gráfico | Variables | Hallazgos Clave |
|---|---------|-----------|-----------------|
| 1 | **Diagrama de barras - Clientes por ciudad** | ciudad_residencia | • **Líder:** Chicago (5,384 clientes) <br> • **Menor:** Phoenix (1,511 clientes) <br> • **Brecha:** 3,873 clientes entre extremos |
| 2 | **Tabla y Pie Chart - Estrato socioeconómico** | estrato_socioeconomico | • **Mayoría:** Medio (31.1%) <br> • **Minoría:** Muy Alto (18.3%) <br> • Distribución relativamente equilibrada |
| 3 | **Barras - Gasto promedio por ciudad** | promedio_gasto_comida, ciudad_residencia | • **Mayor gasto:** Miami ($40.18) <br> • **Menor gasto:** Chicago ($26.16) <br> • **Promedio general:** $33.19 <br> • **Diferencia:** $14.02 entre extremos |
| 4 | **Scatter - Frecuencia vs Gasto por estrato** | frecuencia_visita, promedio_gasto_comida, estrato_socioeconomico | • Correlación positiva clara <br> • Muy Alto: 7.2 visitas/mes, $80.73 gasto <br> • Bajo: 2.1 visitas/mes, $14.22 gasto |
| 5 | **Scatter con regresión - Ingresos vs Gasto** | ingresos_mensuales, promedio_gasto_comida | • **Correlación (r):** 0.6294 <br> • **Interpretación:** Moderada-fuerte <br> • Los ingresos predicen parcialmente el gasto |
| 6 | **Heatmap/Barras apiladas - Preferencias por ciudad** | preferencias_alimenticias, ciudad_residencia | • Distribución equilibrada (~25% cada preferencia) <br> • Sin variaciones significativas entre ciudades |
| 7 | **Dashboard - Perfil clientes Top 25%** | Múltiples variables | • **Umbral:** ≥$44.00/mes <br> • **Cantidad:** 7,727 clientes (25.8%) <br> • **Gasto promedio:** $69.01 <br> • **Membresía premium:** 79.6% <br> • **Preferencia:** Carnes (30.2%) <br> • **Estrato dominante:** Muy Alto (47.7%) <br> • **Frecuencia:** 6.0 visitas/mes <br> • **Ingresos promedio:** $9,481.46 |
| 8 | **Barras - Membresías premium por ciudad** | membresia_premium, ciudad_residencia | • **Líder en cantidad:** Chicago (2,215 membresías) <br> • **Líder en porcentaje:** Miami (53.2%) <br> • **Total nacional:** 12,845 (42.8%) <br> • **Promedio general:** 42.8% |
| 9 | **Histograma/Boxplot/Barras - Alcohol vs Edad** | consume_licor, edad | • **Consumen licor:** 61.6% (18,487 clientes) <br> • **No consumen:** 38.4% (11,513 clientes) <br> • **Edad promedio consumidores:** 46.0 años <br> • **Mayor consumo:** 18-30 años (90.4%) <br> • **Menor consumo:** 31-45 años (50.0%) <br> • **Variación:** 40.5 puntos porcentuales |

---

### 🏆 Top 3 Ciudades por Potencial de Mercado (Clientes × Gasto)

| Posición | Ciudad | Potencial | Detalle |
|----------|--------|-----------|---------|
| 🥇 | NYC | $180,159 | 4,769 clientes × $37.78 |
| 🥈 | Chicago | $140,870 | 5,384 clientes × $26.16 |
| 🥉 | Miami | $128,010 | 3,186 clientes × $40.18 |

---

### ✅ Conclusiones Principales

| Área | Hallazgo | Dato Clave |
|------|----------|------------|
| **Potencial de mercado** | NYC lidera por combinación de volumen y gasto | $180,159 potencial total |
| **Clientes alto gasto** | Perfil definido: estrato alto, prefieren carnes, muy leales | 79.6% son premium, gastan $69.01/mes |
| **Correlación ingresos-gasto** | Relación moderada-fuerte positiva | r = 0.6294 |
| **Consumo alcohol** | SÍ varía significativamente por edad | 40.5 puntos de diferencia entre grupos |
| **Membresías** | Chicago lidera en cantidad, Miami en penetración | 2,215 vs 53.2% respectivamente |
| **Preferencias alimenticias** | Distribución uniforme en todas las ciudades | ~25% cada categoría |

---

### 🎯 Recomendaciones Estratégicas Basadas en Datos

1. **Expansión geográfica:** Priorizar NYC (mayor potencial de mercado)
2. **Programa de membresías:** Replicar modelo de Miami (53.2% penetración)
3. **Segmentación Top 25%:** Crear programa de fidelización para clientes que gastan ≥$44/mes
4. **Estrategia de precios:** Ajustar según estrato (Muy Alto gasta 5.7× más que Bajo)
5. **Marketing por edad:** Campañas de bebidas diferenciadas (18-30 años = 90.4% consume licor)
6. **Oportunidad up-selling:** Clientes de alto ingreso con bajo gasto son target de conversión

---

¿Quieres que te lo exporte como archivo Markdown?