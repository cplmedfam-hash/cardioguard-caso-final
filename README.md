# Caso final CardioGuard · base de datos

Base de datos del caso final del módulo **Aprendizaje Automático e Inferencia Causal**
(Diplomado IA en Salud, Universidad Adolfo Ibáñez), profesores Luis Aburto y Samuel Varas.
Se publica aquí para que el cuaderno del caso la cargue directamente en Google Colab,
sin subir archivos.

Integrantes: Álvaro Cid y César Palma.

## Archivo

`datos.xlsx`, con dos hojas y sin datos faltantes:

| Hoja | Filas | Columnas | Contenido |
|---|---|---|---|
| Corte-Observacional | 1.200 pacientes | 12 | Cohorte observacional: covariables basales, distancia al hospital, protocolo recibido y desenlaces a 12 meses |
| Piloto-RCT | 300 pacientes | 11 | Piloto aleatorizado: covariables basales, brazo asignado por sorteo, protocolo recibido y desenlace a 12 meses |

## Cómo cargarlo en Python

```python
import pandas as pd

URL = "https://raw.githubusercontent.com/cplmedfam-hash/cardioguard-caso-final/main/datos.xlsx"
obs = pd.read_excel(URL, sheet_name="Corte-Observacional")
rct = pd.read_excel(URL, sheet_name="Piloto-RCT")
```

## Fuente

Aburto, L. y Varas, S. (2026). *Caso final: protocolo CardioGuard*. Aprendizaje Automático
e Inferencia Causal, Universidad Adolfo Ibáñez. Datos de uso académico.
