# README — Flujo de Ingresos y Retiros (Convenio ➜ NIT)

> **Objetivo**: Documentar el proceso de consolidación, filtrado y cruce de **Retiros** e **Ingresos**, destacando el **orden de filtros (primero por _Convenio_ y luego por _NIT_)** y los criterios de correspondencia.

---
## 📑 Contenido
1. [Alcance](#1-alcance)
2. [Fuentes de datos](#2-fuentes-de-datos)
3. [Definiciones y criterios](#3-definiciones-y-criterios)
4. [Reglas de negocio](#4-reglas-de-negocio)
5. [Orden de ejecución](#5-orden-de-ejecución)
6. [Esquema de datos](#6-esquema-de-datos)
7. [Implementación](#7-implementación)
8. [Validaciones y QA (Quality Assurance)](#8-validaciones-y-qa-quality-assurance)
9. [Entregables](#9-entregables)
10. [Operación y responsabilidades](#10-operación-y-responsabilidades)
11. [Cambios y versiones](#11-cambios-y-versiones)
12. [Glosario](#12-glosario)

## 1) Alcance
- Periodos cubiertos: **2023–2025** (ajustable).
- Ámbitos: **Retiros** e **Ingresos**, con sus respectivas reglas de consolidación y cortes por año/mes.
- Salidas: Tablas de correspondencia por **Convenio** y **NIT**, reportes de control y tableros (si aplica).

## 2) Fuentes de datos
- **Retiros**  
  - Consolidado general (histórico completo).  
  - Último mes de cada año (ej. diciembre).  
- **Ingresos**  
  - Consolidado del año (acumulado anual).  
  - Reporte de diciembre.  
- **tarifas_ingresos_retiros.parquet**  
  - Consolidado de promedios de planes según tarifas para los periodos de referencia.  
- **segmentacion**  
  - Resume identificación, antigüedad, afiliados, género, edad promedio, tarifas, planes, siniestros, mortalidad, siniestralidad, excedente neto, rentabilidad y clasificación económica.  
- **p_g_df**  
  - Estado de pérdidas y ganancias por entidad con afiliados, planes, siniestros, costos, gastos, ingresos y excedente neto.  
---

## 3) Definiciones y criterios

### 👤 Identificación y tiempo  
- **AÑO**: Año del registro.  
- **MES**: Mes del registro.  
- **CONTRATO**: Identificador del contrato.  
- **CONVENIO**: Llave contractual/relacional principal.  
- **CONTRATANTE_X**: Identificación del contratante.  
- **DOCUMENTO_norm**: Documento normalizado (sin espacios, puntos ni caracteres extra).  
- **NIT**: Identificador tributario de la entidad (aplicado después de Convenio).  
- **MOVIMIENTO**: Ingreso o Retiro.  
- **VALOR**: Valor asignado según MOVIMIENTO (positivo si ingreso, negativo si retiro) y tipo de plan familiar/personal.  

### 📊 Rangos y segmentaciones  
- **TIPO_ENTIDAD_2**: Tipo sector economico de la entidad.  
- **PRODUCTO HOMOLOGACION**: Clasificación estandarizada de planes (Candelaria, Integral, Verde, etc.).  
- **RANGO_ANTIGEDAD**: Ej. *1 a 5 años, 5 a 10 años, 10 a 20 años, 20 a 30 años, Mayor a 30 años, Menor a un año*.  
- **RANGO_AFILIADOS**: Segmento según número de afiliados.  
- **RANGO_EDAD**: Grupo etario.  
- **RANGO_TARIFA**: Intervalos de tarifas en letras.  
- **RANGO_PRODUCCION**: Segmentación por nivel de producción.  
- **RANGO_MORTALIDAD**: Segmentación por índice de mortalidad.  
- **RANGO_SINIESTRALIDAD**: Segmentación por índice de siniestralidad.  
- **VALOR_MENSUAL_CALCULADO**: Tarifas en intervalos: *2,000–<5,000; 5,000–<7,000; 7,000–≤10,000; 10,000–<50,000; ≥50,000*.  

### 📈 Resultados y métricas  
- **VALIDACION NOVEDAD**: Estado de validación del movimiento.  
- **RENTABILIDAD**: Resultado de la operación financiera (texto).  
- **EXCEDENTE_NETO_pg**: Ganancia o pérdida final tras restar gastos y costos de los ingresos. 
---

## 4) Reglas de negocio

**Retiros**
- **R1-R**: Usar **Consolidado General** de retiros como base.
- **R2-R**: Complementar con el **Último Mes por cada año** (ej., diciembre). Este corte sirve para validación de fin de periodo.

**Ingresos**
- **R1-I**: Usar **Consolidado General** de ingresos como base.
- **R2-I**: Complementar con el **Reporte de Diciembre** (cierre anual y control de consistencia).

**Filtros y correspondencias para R1-R y R1-I**
- **R3 (Orden de filtro)**: Aplicar filtros en **este orden estricto**: **1) Convenio ➜ 2) NIT**.  
  *Nunca invertir el orden.*
- **R4 (Correspondientes)**: Tras aplicar **Convenio** y **NIT**, identificar como *correspondientes* los registros cuyo **valor** (métrica de interés) sea **0 en ambos lados**.
  - Ejemplo: `VALOR_INGRESOS == 0` **y** `VALOR_RETIROS == 0`.
- **R5 (Normalización)**: Homologar llaves y campos (trim, upper, quitar tildes, ceros a la izquierda, formatos de NIT) *antes* del cruce.
- **R6 (Fechas)**: Definir el **Último Mes** por año como diciembre o el **último mes con datos válidos** cuando haya cierres diferentes.
---

## 5) Orden de ejecución
1. **Extracción & Normalización** de fuentes (Ingresos y Retiros).  
2. **Construcción de bases**:
   - Retiros: `Base_Retiros_General` + `Base_Retiros_UltimoMesPorAño`.
   - Ingresos: `Base_Ingresos_Anual` + `Base_Ingresos_Diciembre`.
3. **Integridad temporal**: validar que cada año tenga un mes final (diciembre o último mes disponible).
4. **Filtrado** en **dos etapas**:
   - **Etapa A**: Filtrar por **Convenio** (incluir/excluir según requerimiento de correspondencia).
   - **Etapa B**: Sobre el subconjunto filtrado por Convenio, filtrar por **NIT**.
5. **Cruce & Etiquetado**:
   - Unir Ingresos vs Retiros por `[AÑO, CONVENIO, NIT]`.
   - Calcular banderas: `es_correspondiente = (valor_ingresos == 0) & (valor_retiros == 0)`.
6. **Controles**: totales por año, por Convenio y por NIT; diferencias; conciliaciones; excepciones.
7. **Publicación** de salidas: tablas finales y archivos de control.

![Diagrama del flujo de ingresos y retiros](diagrama_flujo_ingresos_retiros.png)

---

## 6) Esquema de datos
- **Clave temporal**: AÑO, MES.  
- **Llaves de unión**: CONVENIO, NIT (normalizados).  
- **Métricas**: VALOR, DOCUMENTOS, EXCEDENTE.  
- **Origen**: fuente (tarifas_ingresos_retiros,pd_historico_excluir_retiro, pd_historico_excluir_ingresos,segmentación y p_g_df).  
---

## 7) Implementación
### 7.1 Pseudocódigo (neutral)
```text
## INGRESOS — Pseudocódigo (neutral)

1) **Cargar fuentes**
   - `pd_mes_ingresos` (consolidado mensual: año/mes, Convenio, Nit_Entidad)
   - `pd_historico_ingresos` ← `df` donde `MOVIMIENTO == "INGRESO"`

2) **Normalizar llaves y campos**
   - `_CONV_KEY` ← normalizar(CONVENIO)  *(upper, trim, espacios únicos)*
   - `_NIT_KEY`  ← solo_dígitos(DOCUMENTO)
   - En `pd_mes_ingresos`:  
     `Año`, `Mes` → numéricos;  
     `_CONV_KEY` desde `Convenio`;  
     `_NIT_KEY` desde `Nit_Entidad`.
   - `AÑO` en histórico → numérico (`Int64`)

3) **Definir cortes por año (`ref_map`)**
   - Mapea `AÑO_hist → (AÑO_mes, MES_mes)` según política (p. ej. 2025→(2024,12); 2024→(2023,12); 2023→(2022,12))

4) **Inicializar contadores**
   - `COUNTIF_CONVENIO = 0`  
   - `COUNTIF_NIT = 0`

5) **COUNTIF secuencial por año**
   - Para cada `AÑO_hist` en `ref_map`:
     - Tomar `slice = pd_mes_ingresos[(Año==AÑO_mes) & (Mes==MES_mes)]`
     - `vc_conv = value_counts(slice._CONV_KEY)`
     - `vc_nit  = value_counts(slice._NIT_KEY)`
     - Asignar `COUNTIF_CONVENIO = map(vc_conv, _CONV_KEY)` *(faltantes→0)*
     - **Solo** donde `COUNTIF_CONVENIO == 0`, asignar `COUNTIF_NIT = map(vc_nit, _NIT_KEY)` *(faltantes→0)*

6) **Incluir / Excluir**
   - `KEEP = (COUNTIF_CONVENIO > 0) OR (COUNTIF_NIT > 0)`
   - `pd_historico_filtrado_ingresos = histórico[KEEP]`
   - `pd_historico_excluir_ingresos = histórico[~KEEP]`
   - `MATCH_SOURCE = "CONVENIO" | "NIT" | "NINGUNO"`

7) **Resumen**
   - Agrupar por `(AÑO, MATCH_SOURCE)` y contar filas; añadir `TOTAL` por año

8) **Métrica de entidades con ingresos**
   - Excluir `ENTIDAD` que contenga "INDIVIDUAL"
   - `DOCUMENTO_norm` ← normalizar(DOCUMENTO)
   - Agrupar `(AÑO, MOVIMIENTO)` y contar **distintos** de `DOCUMENTO_norm`
   - Pivot estilo Excel por `(AÑO, MOVIMIENTO)` con conteo distinto
```

### 7.2 Python/Pandas
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import glob
import os
from pathlib import Path
import os, re, csv, glob
import pandas as pd
import chardet
from pathlib import Path
import os, re, csv, glob
import pandas as pd
import re, unicodedata

# Unir los dataset
base_tarifas_bd['DOCUMENTO'] = base_tarifas_bd['DOCUMENTO'].astype(str).str.strip()
segmentacion['NIT'] = segmentacion['NIT'].astype(str).str.strip()

# Hacer merge
df_unido = base_tarifas_bd.merge(
    segmentacion,
    left_on='DOCUMENTO',
    right_on='NIT',
    how='left'
)

print(len(base_tarifas_bd), len(df_unido))  # Deberían ser iguales

df = df_unido #Esta es el dataset final para iniciar el cruce de INGRESOS y RETIROS

#Retrios
from pathlib import Path
ruta = Path(r"ruta/a/tus/archivos/data.parquet")

# Leer Parquet
pd_mes = pd.read_parquet(ruta)

#df2 sirve para retiros
df2 = df <---- este es el dataset de los consolidados de 2023-2025

# Filtrar df2 solo para el años y movimiento = 'RETIRO' para los años 2023-2025
pd_historico = df2.loc[df2["MOVIMIENTO"] == "RETIRO"].copy()
# Verificación rápida
print("Filas en pd_historico:", len(pd_historico))

# Quitar la "C" inicial y dejar solo dígitos
pd_mes["Nit_Entidad"] = (
    pd_mes["Nit_Entidad"]
    .astype(str)                 # aseguramos string
    .str.replace(r"^C", "", regex=True)   # quita C al inicio
    .str.strip()
)
#INGRESOS para varios años ejemplo, 2023 2024 2025.
# ================================
# 0) Helpers
# ================================
def norm_conv(s: pd.Series) -> pd.Series:
    return (s.astype(str)
              .str.replace(r"\.0$", "", regex=True)
              .str.upper()
              .str.replace(r"\s+", " ", regex=True)
              .str.strip())

def norm_nit_digits(s: pd.Series) -> pd.Series:
    return (s.astype(str)
              .str.replace(r'[^0-9]', '', regex=True)
              .str.strip()
              .replace('', pd.NA))

# ================================
# 1) Copias de trabajo (entrada)
# ================================
hist = pd_historico.copy()
mes  = pd_mes.copy()

# ================================
# 2) Normalización de llaves en hist
# ================================
# Claves esperadas en hist
for req in ["CONVENIO", "DOCUMENTO", "AÑO"]:
    if req not in hist.columns:
        raise KeyError(f"Falta columna '{req}' en pd_historico.")

hist["AÑO"]       = pd.to_numeric(hist["AÑO"], errors="coerce").astype("Int64")
hist["_CONV_KEY"] = norm_conv(hist["CONVENIO"])
hist["_NIT_KEY"]  = norm_nit_digits(hist["DOCUMENTO"])

# ================================
# 3) Normalización en pd_mes (consolidado)
# ================================
# Detectar columnas de año/mes en pd_mes
anio_mes_col = "Año" if "Año" in mes.columns else ("AÑO" if "AÑO" in mes.columns else None)
mes_col      = "Mes" if "Mes" in mes.columns else ("MES" if "MES" in mes.columns else None)
if anio_mes_col is None or mes_col is None:
    raise KeyError("pd_mes debe tener columnas de año ('Año'/'AÑO') y mes ('Mes'/'MES').")

mes[anio_mes_col] = pd.to_numeric(mes[anio_mes_col], errors="coerce").astype("Int64")
mes[mes_col]      = pd.to_numeric(mes[mes_col], errors="coerce").astype("Int64")

# Claves esperadas en mes
for req in ["Convenio", "Nit_Entidad"]:
    if req not in mes.columns:
        raise KeyError(f"Falta columna '{req}' en pd_mes.")

mes["_CONV_KEY"] = norm_conv(mes["Convenio"])
mes["_NIT_KEY"]  = norm_nit_digits(mes["Nit_Entidad"])

#retiros
# ================================
# 4) Mapeo de cortes por año del histórico
#    hist.AÑO = 2025 -> usar pd_mes (2025, 7)  [jul-25]
#    hist.AÑO = 2024 -> usar pd_mes (2024, 12) [dic-23]
#    hist.AÑO = 2023 -> usar pd_mes (2023, 12) [dic-22]
#    (extiende este diccionario si necesitas más años)
# ================================
ref_map = {
    2025: (2025, 7),
    2024: (2024, 12),
    2023: (2023, 12),
}

# Inicializa columnas COUNTIF en 0
hist["COUNTIF_CONVENIO"] = 0
hist["COUNTIF_NIT"]      = 0

# ================================
# 5) COUNTIF secuencial por año:
#    1º CONVENIO; 2º NIT SOLO donde CONVENIO == 0
# ================================
for y_hist, (y_mes, m_mes) in ref_map.items():
    mask_y = (hist["AÑO"] == y_hist)
    if not mask_y.any():
        continue

    mes_slice = mes.loc[(mes[anio_mes_col] == y_mes) & (mes[mes_col] == m_mes)].copy()

    # Conteos de referencia en el corte
    vc_conv = mes_slice["_CONV_KEY"].value_counts(dropna=True)
    vc_nit  = mes_slice["_NIT_KEY"].value_counts(dropna=True)

    # 1) CONVENIO para todas las filas del año
    hist.loc[mask_y, "COUNTIF_CONVENIO"] = (
        hist.loc[mask_y, "_CONV_KEY"].map(vc_conv).fillna(0).astype(int)
    )

    # 2) NIT SOLO donde CONVENIO == 0 (deja 0 en los demás)
    mask_necesita_nit = mask_y & (hist["COUNTIF_CONVENIO"] == 0)
    hist.loc[mask_necesita_nit, "COUNTIF_NIT"] = (
        hist.loc[mask_necesita_nit, "_NIT_KEY"].map(vc_nit).fillna(0).astype(int)
    )

# ================================
# 6) Regla de exclusión (se mantiene si matchea por CONVENIO o NIT)
# ================================
mask_keep = (hist["COUNTIF_CONVENIO"] > 0) | (hist["COUNTIF_NIT"] > 0)
pd_historico_filtrado = hist.loc[mask_keep].copy()
pd_historico_excluir  = hist.loc[~mask_keep].copy()

# (Opcional) etiqueta de fuente de match para auditar
hist["MATCH_SOURCE"] = np.where(
    hist["COUNTIF_CONVENIO"] > 0, "CONVENIO",
    np.where(hist["COUNTIF_NIT"] > 0, "NIT", "NINGUNO")
)

# Resumen por año y fuente de match
res_anio = (hist
    .groupby(["AÑO","MATCH_SOURCE"], dropna=False)
    .size().unstack("MATCH_SOURCE", fill_value=0)
    .assign(TOTAL=lambda d: d.sum(axis=1))
    .sort_index()
)

# Entidades Retiros
# Con el dataframe de reitros = pd_historico_excluir se calcularan el numero de entidades retiradas
df = pd_historico_excluir.copy()

# ---- 0) Filtro: quitar ENTIDAD con "INDIVIDUAL" ----
df = df[~df['ENTIDAD'].str.contains("INDIVIDUAL", case=False, na=False)].copy()

# ---- 1) Normalizar columna DOCUMENTO ----
df['DOCUMENTO_norm'] = (
    df['DOCUMENTO'].astype(str).str.strip()
      .str.replace(r'\.0$', '', regex=True)
      .str.replace(r'[^0-9]', '', regex=True)
      .replace('', pd.NA)
)

# ---- 2) Agrupación estilo tabla dinámica ----
tabla = (
    df.groupby(['AÑO','MOVIMIENTO'])['DOCUMENTO_norm']
      .nunique(dropna=True)  # Recuento distinto
      .reset_index(name='Recuento distinto de DOCUMENTO')
)


# ---- 3) Versión pivotada como Excel ----
tabla_pivot = pd.pivot_table(
    df,
    index=['AÑO','MOVIMIENTO'],
    values='DOCUMENTO_norm',
    aggfunc=pd.Series.nunique,
    fill_value=0
).reset_index()

print("\nTabla pivotada:")
print(tabla_pivot)
pd_historico_excluir_retiro

#Ingresos
from pathlib import Path
ruta = Path(r"ruta/a/tus/archivos/data.parquet")

# Leer Parquet
pd_mes = pd.read_parquet(ruta)

# Verificar primeras filas
pd_mes.info()

#df3 sirve para ingresos
df3 = df  <---- este es el dataset de los consolidados de 2023-2025

# # Filtrar df3 solo para el años y movimiento = 'INGRESOS' para los años 2023-2025
pd_historico = df3.loc[df3["MOVIMIENTO"] == "INGRESO"].copy()
# Verificación rápida
print("Filas en pd_historico:", len(pd_historico))
pd_historico.head(2)

#para varios años 2023 2024 2025, Retiros
# ================================
# 0) Helpers
# ================================
def norm_conv(s: pd.Series) -> pd.Series:
    return (s.astype(str)
              .str.replace(r"\.0$", "", regex=True)
              .str.upper()
              .str.replace(r"\s+", " ", regex=True)
              .str.strip())

def norm_nit_digits(s: pd.Series) -> pd.Series:
    return (s.astype(str)
              .str.replace(r'[^0-9]', '', regex=True)
              .str.strip()
              .replace('', pd.NA))

# ================================
# 1) Copias de trabajo (entrada)
# ================================
hist = pd_historico.copy()
mes  = pd_mes.copy()

# ================================
# 2) Normalización de llaves en hist
# ================================
# Claves esperadas en hist
for req in ["CONVENIO", "DOCUMENTO", "AÑO"]:
    if req not in hist.columns:
        raise KeyError(f"Falta columna '{req}' en pd_historico.")

hist["AÑO"]       = pd.to_numeric(hist["AÑO"], errors="coerce").astype("Int64")
hist["_CONV_KEY"] = norm_conv(hist["CONVENIO"])
hist["_NIT_KEY"]  = norm_nit_digits(hist["DOCUMENTO"])

# ================================
# 3) Normalización en pd_mes (consolidado)
# ================================
# Detectar columnas de año/mes en pd_mes
anio_mes_col = "Año" if "Año" in mes.columns else ("AÑO" if "AÑO" in mes.columns else None)
mes_col      = "Mes" if "Mes" in mes.columns else ("MES" if "MES" in mes.columns else None)
if anio_mes_col is None or mes_col is None:
    raise KeyError("pd_mes debe tener columnas de año ('Año'/'AÑO') y mes ('Mes'/'MES').")

mes[anio_mes_col] = pd.to_numeric(mes[anio_mes_col], errors="coerce").astype("Int64")
mes[mes_col]      = pd.to_numeric(mes[mes_col], errors="coerce").astype("Int64")

# Claves esperadas en mes
for req in ["Convenio", "Nit_Entidad"]:
    if req not in mes.columns:
        raise KeyError(f"Falta columna '{req}' en pd_mes.")

mes["_CONV_KEY"] = norm_conv(mes["Convenio"])
mes["_NIT_KEY"]  = norm_nit_digits(mes["Nit_Entidad"])

# ================================
#nuevos
# 4) Mapeo de cortes por año del histórico
#    hist.AÑO = 2025 -> usar pd_mes (2024, 12)  [dic-24]
#    hist.AÑO = 2024 -> usar pd_mes (2023, 12) [dic-23]
#    hist.AÑO = 2023 -> usar pd_mes (2022, 12) [dic-22]
#    (extiende este diccionario si necesitas más años)
# ================================
ref_map = {
    2025: (2024, 12),
    2024: (2023, 12),
    2023: (2022, 12),
}

# Inicializa columnas COUNTIF en 0
hist["COUNTIF_CONVENIO"] = 0
hist["COUNTIF_NIT"]      = 0

# ================================
# ================================
# 5) COUNTIF secuencial por año:
#    1º CONVENIO; 2º NIT SOLO donde CONVENIO == 0
# ================================
for y_hist, (y_mes, m_mes) in ref_map.items():
    mask_y = (hist["AÑO"] == y_hist)
    if not mask_y.any():
        continue

    mes_slice = mes.loc[(mes[anio_mes_col] == y_mes) & (mes[mes_col] == m_mes)].copy()

    # Conteos de referencia en el corte
    vc_conv = mes_slice["_CONV_KEY"].value_counts(dropna=True)
    vc_nit  = mes_slice["_NIT_KEY"].value_counts(dropna=True)

    # 1) CONVENIO para todas las filas del año
    hist.loc[mask_y, "COUNTIF_CONVENIO"] = (
        hist.loc[mask_y, "_CONV_KEY"].map(vc_conv).fillna(0).astype(int)
    )

    # 2) NIT SOLO donde CONVENIO == 0 (deja 0 en los demás)
    mask_necesita_nit = mask_y & (hist["COUNTIF_CONVENIO"] == 0)
    hist.loc[mask_necesita_nit, "COUNTIF_NIT"] = (
        hist.loc[mask_necesita_nit, "_NIT_KEY"].map(vc_nit).fillna(0).astype(int)
    )

# ================================
# 6) Regla de exclusión (se mantiene si matchea por CONVENIO o NIT)
# ================================
mask_keep = (hist["COUNTIF_CONVENIO"] > 0) | (hist["COUNTIF_NIT"] > 0)
pd_historico_filtrado = hist.loc[mask_keep].copy()
pd_historico_excluir  = hist.loc[~mask_keep].copy()

# (Opcional) etiqueta de fuente de match para auditar
hist["MATCH_SOURCE"] = np.where(
    hist["COUNTIF_CONVENIO"] > 0, "CONVENIO",
    np.where(hist["COUNTIF_NIT"] > 0, "NIT", "NINGUNO")
)

# Resumen por año y fuente de match
res_anio = (hist
    .groupby(["AÑO","MATCH_SOURCE"], dropna=False)
    .size().unstack("MATCH_SOURCE", fill_value=0)
    .assign(TOTAL=lambda d: d.sum(axis=1))
    .sort_index()
)
print("\nResumen por año y fuente de match:")
print(res_anio)

# entidades Ingresos
df = pd_historico_excluir.copy()

# ---- 0) Filtro: quitar ENTIDAD con "INDIVIDUAL" ----
df = df[~df['ENTIDAD'].str.contains("INDIVIDUAL", case=False, na=False)].copy()

# ---- 1) Normalizar columna DOCUMENTO ----
df['DOCUMENTO_norm'] = (
    df['DOCUMENTO'].astype(str).str.strip()
      .str.replace(r'\.0$', '', regex=True)
      .str.replace(r'[^0-9]', '', regex=True)
      .replace('', pd.NA)
)

# ---- 2) Agrupación estilo tabla dinámica ----
tabla = (
    df.groupby(['AÑO','MOVIMIENTO'])['DOCUMENTO_norm']
      .nunique(dropna=True)  # Recuento distinto
      .reset_index(name='Recuento distinto de DOCUMENTO')
)

print("Tabla agrupada:")
print(tabla)

# ---- 3) Versión pivotada como Excel ----
tabla_pivot = pd.pivot_table(
    df,
    index=['AÑO','MOVIMIENTO'],
    values='DOCUMENTO_norm',
    aggfunc=pd.Series.nunique,
    fill_value=0
).reset_index()

print("\nTabla pivotada:")
print(tabla_pivot)

pd_historico_excluir_ingresos
```

---
## 8) Validaciones y QA (Quality Assurance)
- **V1**: (Formato) `CONVENIO` y `NIT` normalizados sin espacios, mayúsculas consistentes, NIT sin guiones/puntos.
- **V2**: (Cobertura) Cada **AÑO** tiene **Último Mes** válido en retiros y diciembre en ingresos.
- **V3**: (Integridad) Llaves `[AÑO, CONVENIO, NIT]` sin duplicidad inesperada tras la unión.
- **V4**: (Cálculo) `ES_CORRESPONDIENTE` solo cuando ambos valores son exactamente `0`.
- **V5**: (Totales) Conciliación de totales con reportes fuente.

### Pruebas unitarias sugeridas
- `assert orden_filtro == ['CONVENIO','NIT']`.
- `assert (out[out.ES_CORRESPONDIENTE]['VALOR_ing'] == 0).all()` y lo mismo para `VALOR_ret`.
- Verificar que diciembre está presente por año en **Ingresos** y **Último Mes** en **Retiros**.

---

## 9) Entregables
- **Tabla final** de correspondencias por `[AÑO, CONVENIO, NIT]`.
- **Reporte de control** (CSV/Excel) con: totales, diferencias, excepciones.
- 
---

## 10) Operación y responsabilidades
- **Propietario**: <área responsable>.  
- **Frecuencia**: Trimestral o bajo solicitud.  
- **Contactos**:  
  - <Responsable> — Director de Analitica — analitica@empresa.co  
  - <Responsable> — Director de Suscripcion — suscripcion@empresa.co
---

## 11) Cambios y versiones
- v1.0 — Documento inicial del flujo (Convenio ➜ NIT; cortes anual/diciembre y general/último mes).

---

## 12) Glosario
- **Consolidado General** (Retiros): acumulado histórico de retiros.
- **Último Mes por Año** (Retiros): cierre mensual del año; por defecto diciembre.
- **Consolidado del Año** (Ingresos): acumulado anual por cada año.
- **Reporte de Diciembre** (Ingresos): corte de cierre del año.
- **Correspondiente**: registro con valor 0 en ambos lados (ingresos y retiros) tras aplicar filtros Convenio ➜ NIT.

