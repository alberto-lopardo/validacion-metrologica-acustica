# 📏 Validación Metrológica Automática de Campaña Acústica

**Trazabilidad de calibración · Detección de deriva · Carta de control I-MR · ISO/IEC 17025**

![Python](https://img.shields.io/badge/Python-3.x-blue) ![NumPy](https://img.shields.io/badge/NumPy-✓-informational) ![Pandas](https://img.shields.io/badge/Pandas-✓-informational) ![Matplotlib](https://img.shields.io/badge/Matplotlib-✓-informational) ![Norma](https://img.shields.io/badge/ISO%2FIEC%2017025-green)

![Carta de control I-MR](https://github.com/alberto-lopardo/validacion-metrologica-acustica/blob/main/validacion_metrologica_fig2.png?raw=true)

> ⚠️ **Aviso:** proyecto de portafolio con datos **100 % sintéticos** (simulan exportaciones de sonómetros). No guarda relación con proyectos reales, clientes, metodologías propietarias ni datos confidenciales de empleadores actuales o anteriores. Las normativas citadas son de conocimiento público y su aplicación es meramente ilustrativa.

## 📋 Descripción

Sistema automatizado de validación metrológica para campañas de monitoreo acústico, inspirado en los requisitos de trazabilidad de ISO/IEC 17025:2017 y en las especificaciones de sonómetros de IEC 61672-1:2013.

El pipeline ingesta los registros de calibración pre/post medición que genera un sonómetro de Clase 1, evalúa tres criterios de aceptación independientes, clasifica cada medición como válida o inválida y produce un dashboard metrológico y una carta de control estadístico de proceso (I-MR) para seguir la estabilidad del equipo a lo largo de la campaña.

## 🎯 Objetivos técnicos

- Simular el flujo de datos crudos de un sonómetro Clase 1 (15 mediciones, 3 días).
- Aplicar tres criterios de validación metrológica independientes por medición.
- Detectar y catalogar mediciones con deriva excesiva de calibración.
- Calcular estadísticos de proceso: μ, σ y rango móvil MR̄.
- Generar una carta de control I-MR (Shewhart) con límites de control 3σ.
- Producir un reporte tabular estructurado, listo para un archivo de trazabilidad.

## 📊 Visualizaciones generadas

| Figura | Contenido |
|---|---|
| `validacion_metrologica_fig1.png` | Dashboard de 6 paneles: deriva, calibraciones pre/post, línea de tiempo, histograma, tabla resumen, niveles acústicos |
| `validacion_metrologica_fig2.png` | Carta de control I-MR completa (gráficos I y MR) con límites de control y de aceptación |

## ✅ Criterios de validación implementados

```text
Criterio A — Deriva de calibración pre/post
  |Cal_post − Cal_pre| ≤ 0.5 dB

Criterio B — Error absoluto de calibración pre-medición
  |Cal_pre − 94.0 dB| ≤ 0.5 dB

Criterio C — Error absoluto de calibración post-medición
  |Cal_post − 94.0 dB| ≤ 0.5 dB
```

> **Nota:** el umbral de ±0.5 dB es un criterio de aceptación adoptado en este proyecto, habitual en la práctica de campo. Antes de citarlo como requisito, confirma la cláusula de la norma o el procedimiento del laboratorio. El valor de 94.0 dB es el nivel nominal de ejemplo de un calibrador; depende del calibrador usado. ISO/IEC 17025 trata de la competencia y la trazabilidad del laboratorio y no define estos umbrales.

Una medición se clasifica como **inválida** si falla uno o más criterios y debe descartarse y repetirse con equipo verificado.

## 📈 Carta de control I-MR (Shewhart)

El gráfico I-MR aplica control estadístico de proceso (SPC) a la deriva de calibración, una herramienta habitual en laboratorios de calibración.

```text
Estimación de σ por rango móvil:   σ̂ = MR̄ / d₂      (d₂ = 1.128 para n = 2)

Límites de control (3σ):           LCS = μ + 3σ̂
                                   LCI = μ − 3σ̂

Límite de acción (independiente):  ±0.5 dB
```

La separación entre los límites de control estadísticos (3σ) y el límite de aceptación permite identificar si el equipo presenta deriva sistemática antes de superar el umbral de rechazo.

## ⚙️ Tecnologías

| Librería | Uso |
|---|---|
| NumPy | Generación de datos sintéticos, estadísticos de proceso |
| Pandas | Estructura de campaña, validación por fila, exportación |
| Matplotlib | Dashboard de 6 paneles + carta de control I-MR |

## 🚀 Instalación y uso

```bash
# Clonar el repositorio
git clone https://github.com/alberto-lopardo/validacion-metrologica-acustica.git
cd validacion-metrologica-acustica

# Instalar dependencias
pip install numpy pandas matplotlib

# Ejecutar
python validacion_metrologica.py
```

El script imprime el reporte completo en consola (detalle por medición, resumen estadístico y lista de anomalías) y guarda las dos figuras junto al script. Para exportar el dataset validado a CSV, descomenta la última línea del script.

## 📤 Estructura del reporte de consola

```text
ID      Fecha/Hora         Punto  ΔCal (dB)   Leq (dBA)  Estado      Fallas
M001    04/11/2024 08:00   P01     +0.197 dB    62.9 dBA  ✅ VÁLIDA    —
M004    04/11/2024 14:00   P04     +0.810 dB    57.6 dBA  ❌ INVÁLIDA  Deriva +0.810 dB > ±0.5 dB
...
Resultado: 12/15 válidas (80.0 %)
Deriva: μ = −0.019 dB  |  σ = 0.397 dB  |  máx. abs. = 0.930 dB
```

## 📐 Normativa de referencia

- **ISO/IEC 17025:2017**: requisitos generales para la competencia de laboratorios de ensayo y calibración.
- **IEC 61672-1:2013**: sonómetros, especificaciones (tolerancias Clase 1).
- **ISO 1996-2:2017**: determinación de niveles de ruido ambiental (requisitos de trazabilidad de la medición).

## 👤 Autor

**Alberto Lopardo**, Especialista en Acústica y Análisis de Señales · [LinkedIn](https://www.linkedin.com/in/alberto-lopardo-acustica/)

*Proyecto de portafolio con datos 100 % sintéticos, sin relación con mediciones reales.*
