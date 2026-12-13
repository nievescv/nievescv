<div align="center">
  <img src="banner.svg" alt="Nieves Casado — ASIR — Datos, Cloud e IA" width="100%">
</div>

## Hola, soy Nieves 👋

Estoy en mi último año del **Grado Superior en Administración de Sistemas Informáticos en Red (ASIR)** y termino en 2027. Estoy orientando mi carrera hacia el punto donde se cruzan **datos, cloud e IA**.

Lo que más disfruto es el momento en el que los sistemas dejan de ser abstractos: datos limpios en los que un modelo pueda confiar, infraestructura que se comporta de forma predecible bajo presión y documentación que permite que la siguiente persona avance más rápido. Estoy al principio de ese camino y comparto el proceso a medida que avanzo.

## Hacia dónde voy

| 🗄️ Datos | ☁️ Cloud | 🧠 IA |
|:---|:---|:---|
| SQL y modelado relacional | Linux y Docker | Fundamentos de ML |
| EDA e ingeniería de características | Fundamentos de AWS | Evaluación de modelos |
| Calidad de datos y control de sesgo | Automatización con Bash | Análisis de sesgo |

El hilo conductor: quiero trabajar donde se encuentran **datos, infraestructura y modelos**, y donde «funciona» también implica seguridad, documentación y reproducibilidad.

## Herramientas

**Con soltura en**<br>
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=0B0F19)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Construyendo con**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Profundizando en**<br>
`AWS` · `arquitectura cloud` · `pipelines de datos` · `MLOps`

## Lo que aporto desde fuera de la informática

Antes de pasar al sector tecnológico, trabajé en **producción audiovisual** y **atención al cliente**: entornos en los que el plazo es fijo, el cliente está mirando y algo siempre sale mal en el peor momento.

De ahí saqué tres hábitos que uso cada día:

- **Diagnóstico en tiempo real** — encontrar la causa raíz mientras el reloj corre, no después.
- **Comunicación sin tecnicismos** — explicar al usuario qué ha fallado, qué estoy haciendo y cuándo volverá a funcionar.
- **Temple** — la presión es la condición normal, no una emergencia.

## Ahora mismo

- 🎓 Terminando **ASIR en XTART** — sistemas, redes, seguridad, bases de datos y servicios web.
- 📊 Cursando la **especialización en Big Data e IA** (HPE · Universidad Alfonso X el Sabio): Python, análisis exploratorio, ingeniería de características y evaluación de modelos.
- 🧪 Convirtiendo los proyectos de clase en un portfolio público, un proyecto documentado cada vez.

## Proyectos destacados

### [mini-nortelog-k8s](https://github.com/nievescv/mini-nortelog-k8s)

Un laboratorio local de Kubernetes construido con **k3d** para una empresa ficticia de logística: una web corporativa con nginx, un servicio simulado de seguimiento de envíos, PostgreSQL y Adminer detrás de un único Ingress de **Traefik**. El clúster, el Secret, el despliegue y las pruebas son cuatro objetivos de Make (`make cluster secret deploy test`), y **GitHub Actions** valida y reconstruye el entorno en un clúster limpio. El repositorio incluye además runbooks, un ADR y pruebas de fallo documentadas: autorreparación, escalado, rollback y persistencia.

`Kubernetes` · `k3d` · `K3s` · `Traefik` · `PostgreSQL` · `Docker` · `GitHub Actions`

### [biblioteca-municipal-kubernetes](https://github.com/nievescv/biblioteca-municipal-kubernetes)

Un laboratorio de Kubernetes para los servicios internos de una biblioteca municipal: una web nginx y un catálogo simulado, con una base **Kustomize** reutilizable y dos overlays (desarrollo y producción). Un **Makefile** concentra el ciclo de vida —validación, despliegue, pruebas, estado y borrado— y el repositorio documenta siete comprobaciones reales sobre k3d, desde la convivencia de ambos entornos hasta el fallo controlado de la validación.

`Kubernetes` · `Kustomize` · `Make` · `nginx` · `k3d` / `k3s`

### [bank-marketing-eda](https://github.com/nievescv/bank-marketing-eda)

Un caso de estudio reproducible sobre el dataset **Bank Marketing** de UCI (41.188 contactos): análisis exploratorio, detección de *target leakage* en `duration`, tratamiento explícito de ausencias encubiertas, medición de sesgo por estado civil y edad, ingeniería de características y un pipeline de scikit-learn. Sin la variable con fuga, el modelo obtiene **AUC 0,805**; incluirla lo infla hasta **0,943**.

`Python` · `pandas` · `scikit-learn` · `Jupyter` · `EDA` · `Fairness`

### [online-retail-batch-aws](https://github.com/nievescv/online-retail-batch-aws)

Un pipeline batch de extremo a extremo sobre **Online Retail II** (1.067.371 transacciones, 2009–2011): Data Lake en **S3**, catalogación con **Glue**, auditoría con **Glue Data Quality**, limpieza con **Spark** a **Parquet + Snappy**, consultas en **Athena** y cuadro de mando en **Power BI**. La auditoría inicial da un 40 % de calidad y destapa precios negativos y clientes anónimos; el pipeline los trata antes de calcular los KPIs: 18,96 M€ en el top 10 de países, 52.610 pedidos y un 87,2 % de ingresos concentrado en Reino Unido.

`AWS` · `S3` · `Glue` · `Athena` · `Spark` · `Power BI` · `Big Data` · `Data Quality`

## Certificaciones

- **AWS Academy Graduate - Cloud Foundations - Training Badge** — AWS Academy · [credencial en Credly](https://www.credly.com/badges/76be91a4-7724-4fd2-99c1-5ab793890df1/linked_in_profile)
- **Certified Phishing Prevention Specialist (CPPS)** — Hack & Fix Academy · ID de credencial: `7456-3948-3748-7782` · [verificar](https://academy.hackandfix.com/cert-verify/)

## Construyamos algo

Busco mi primera oportunidad profesional en el sector tecnológico: unas prácticas o un puesto junior donde pueda resolver problemas reales, aprender de un equipo con más experiencia y aportar comunicación clara y calma desde el primer día.

Si estás construyendo algo en datos, cloud o IA y buscas a alguien que aprenda rápido y mantenga la calma, hablemos: puedes encontrarme en [LinkedIn](https://www.linkedin.com/in/nieves-casado/).

<div align="center">
  <sub>Nieves Casado Vicente · España · Abierta a nuevas oportunidades</sub>
</div>
