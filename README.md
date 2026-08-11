# Análisis de características de voz

Proyecto en Python para extraer características acústicas de archivos de voz utilizando `librosa`, `NumPy`, `Pandas` y `SciPy`.

Los audios se clasifican en dos grupos y sus características se exportan a un archivo CSV para su posterior análisis.

## Características extraídas

* Frecuencia fundamental (F0)
* Aproximaciones de F1, F2 y F3
* Zero-Crossing Rate
* Spectral Roll-off
* Spectral Centroid
* Spectral Bandwidth
* RMS Energy
* Tempo
* Onset Strength
* Aproximación de HNR

## Estructura del proyecto

```text
analisis_audio/
├── analisis_voz.ipynb
├── requirements.txt
├── README.md
├── .gitignore
└── data/
    ├── hombre/
    │   └── .gitkeep
    └── mujer/
        └── .gitkeep
```

Los archivos de audio no están incluidos en el repositorio debido a su tamaño y porque pueden contener información personal.

## Requisitos

* Python 3
* JupyterLab

## Instalación

Crear un entorno virtual:

```bash
python3 -m venv venv
```

Activarlo en Linux o WSL:

```bash
source venv/bin/activate
```

En Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

## Uso

1. Colocar los archivos `.wav` en las carpetas correspondientes:

```text
data/hombre/
data/mujer/
```

2. Iniciar JupyterLab:

```bash
jupyter lab
```

3. Abrir `analisis_voz.ipynb`.

4. Ejecutar las celdas del notebook en orden.

5. Al finalizar se generará el archivo:

```text
voice_features.csv
```

## Salida

El CSV generado contiene una fila por archivo de audio y las siguientes columnas:

```text
f0_hz
f1_hz
f2_hz
f3_hz
zcr
spectral_rolloff_hz
spectral_centroid_hz
spectral_bandwidth_hz
rms_energy
tempo_bpm
onset_strength
hnr_db
archivo
genero
```

El archivo `voice_features.csv` no se almacena en el repositorio porque se genera nuevamente al procesar los audios.

## Consideraciones

Los valores F1, F2 y F3 obtenidos por este proyecto son aproximaciones basadas en picos espectrales. No corresponden a un análisis formal de formantes mediante LPC.
