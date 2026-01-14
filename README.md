# TRM (Tiny Recursive Models) - Windows CPU Version 🧠💻

Este repositorio es una adaptación del paper original de [SamsungSAILMontreal](https://github.com/SamsungSAILMontreal/TinyRecursiveModels) diseñada específicamente para correr en **Windows** y utilizando solo **CPU** (sin necesidad de GPU NVIDIA).

El código original está optimizado para servidores Linux con GPUs potentes, lo que genera múltiples errores al intentar correrlo en una laptop común con Windows. Esta versión soluciona esos problemas para democratizar el acceso al modelo y permitir la experimentación local.

## 🚀 Cambios y Soluciones Implementadas

* **Modo CPU Forzado:** Se modificó el script de entrenamiento para detectar si no hay GPU y correr automáticamente en el procesador sin lanzar el error `RuntimeError: No NVIDIA driver found`.
* **Optimizador Estándar:** Se reemplazó la librería `AdamATan2` (que falla al compilar C++ en Windows) por el optimizador `AdamW` nativo de PyTorch.
* **Limpieza de Dependencias:** Se eliminó `Triton` (exclusivo de Linux) y se ajustaron las versiones de las librerías para evitar conflictos.

## 🛠️ Instalación Paso a Paso

### 1. Requisito Previo
Necesitas tener **Python 3.10** instalado.
> ⚠️ **Importante:** Versiones más nuevas como Python 3.12 o 3.13 pueden generar conflictos con `torch.compile` o `numba`. Debes usar la 3.10.

### 2. Clonar y crear entorno virtual
```bash
# Copiar el repositorio
git clone git@github.com:LeonardoMuranodev/tiny-recursive-models-windows.git

# Moverse a la carpeta creada
cd trm-windows-cpu-edition

# Crear entorno virtual
python -m venv venv

# Activar entorno (Windows Git Bash):
source venv/Scripts/activate

# Activar entorno (Windows CMD/PowerShell):
venv\Scripts\activate
```

### 3. Instalar PyTorch (Versión Ligera CPU)
Es fundamental ejecutar este comando antes que el resto para instalar la versión de PyTorch que no requiere drivers de NVIDIA (ahorra espacio y evita errores).

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
```

### 4. Instalar el resto de dependencias
He creado un archivo requirements_windows.txt limpio con las versiones exactas que funcionan.


```bash
pip install -r requirements_windows.txt
```

## 🏃‍♂️ Cómo ejecutarlo

### Paso 1: Generar los datos (Sudokus)
El modelo aprende resolviendo sudokus. Ejecuta este script para generar un set de datos sintético pequeño (1000 ejemplos) para probar:

```bash
python dataset/build_sudoku_dataset.py --output-dir data/sudoku-extreme-1k-aug-1000 --subsample-size 1000 --num-aug 1000
```

### Paso 2: Entrenar el modelo
Para correr esto en una CPU sin que se congele tu PC, ajuste el comando para usar el script modificado pretrain_cpu.py y un tamaño de lote (batch_size) pequeño.

Ejecuta el siguiente comando:

```bash
python pretrain_cpu.py arch=trm data_paths="['data/sudoku-extreme-1k-aug-1000']" arch.L_layers=2 arch.H_cycles=3 arch.L_cycles=6 global_batch_size=2

Si te pregunta por wandb, puedes elegir la opción 3 (Don't visualize) para correrlo offline.
```

## Resultado esperado
Deberías ver una barra de carga indicando el progreso y el tiempo por iteración (aprox. 20-30 segundos en una CPU moderna).

Si la ves, eso quiere decir que funcionó !!!

## ⚖️ Créditos y Licencia
Este es un fork educativo creado para facilitar la experimentación en entornos locales (Windows/CPU).

- Paper Original: [Tiny Recursive Models (Arxiv)](https://arxiv.org/abs/2510.04871)

- Repositorio Oficial: [SamsungSAILMontreal](https://github.com/SamsungSAILMontreal/TinyRecursiveModels)

- Autores: Alexia Jolicoeur-Martineau et al.