# Estudio del agrupamiento/clustering de semillas

## :ok_man: Autores

-   Alejandro López Sancho
-   Javier Rosales Lozano

Última modificación: 02/09/2025
Grupo 11

## :globe_with_meridians: Descripción

Trabajo de prácticas (2024-2025) para la asignatura de Aprendizaje Automático del Grado de Ingeniería Informática.

Universidad Carlos III de Madrid.

## :book: Resumen

Estudio y aplicación de técnicas de agrupamiento/clustering sobre un conjunto  de  datos  con  atributos  sobre  semillas,  para  comprobar  si  aparecen agrupaciones significativas y qué técnicas de clustering funcionan mejor sobre estos datos.

El proyecto consta de un único Jupyter Notebook dividido en las siguientes fases:

<table>
  <thead>
    <tr>
      <th>Fase</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1. Carga de datos</td>
      <td>
        Configuración del entorno, importación de datos y librerías, y breve vistazo a las variables a trabajar.
      </td>
    </tr>
    <tr>
      <td>2. Elección de escalador e<br>imputador</td>
      <td>
        Búsqueda de el mejor tipo de escalador e imputador para los modelos a generar de aprendizaje no supervisado.
      </td>
    </tr>
    <tr>
      <td>3. Generación de modelos</td>
      <td>
        Creación de tres tipos de modelos de clustering diseñados con el mejor "ajuste de hiperparámetros" según diferentes técnicas de estudio.
      </td>
    </tr>
    <tr>
      <td>4. Comparación de modelos<br>y valoración de resultados</td>
      <td>
        Comparación de modelos e interpretación mediante gráficos y salidas de código.
      </td>
    </tr>
  </tbody>
</table>

## :construction: Estructura del proyecto

```plaintext
clustering-seeds-ml/
├── data/                                         # Conjunto de datos y documentación
│   ├── enunciado.pdf                             # Enunciado de la práctica
│   └── semillas.csv                              # Dataset inicial
├── clustering_seeds_ml.ipynb                     # Cuaderno del estudio realizado
├── requirements.txt                              # Dependencias instaladas
└── README.md                                     # Este archivo
```

## :link: Dependencias

<img src="https://go-skill-icons.vercel.app/api/icons?i=python,jupyter,sklearn,numpy,pandas,matplotlib&theme=dark&titles=true"/>

## :pencil: Requisitos

- Python v3.8 o superior

## :inbox_tray: Instalación y uso

1. __Clonar el repositorio__

```bash
git clone https://github.com/username/myhomie-app.git
```

Reemplaza `username` por tu nombre de usuario de Github.

2. __Crea el entorno e instala todas las dependencias__

```bash
python -m venv venv
venv/Scripts/activate
pip install -r requirements.txt
```