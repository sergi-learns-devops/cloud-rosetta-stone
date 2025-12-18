# ☁️ Cloud Rosetta Stone: AWS vs GCP

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Última Actualización](https://img.shields.io/badge/Actualizado-Diciembre_2025-blue?style=for-the-badge)

<div align="center">

[Español](README.md) • [English](README.en.md) • [Català](README.ca.md)

</div>

> **Tu guía definitiva para navegar entre los dos gigantes del cloud computing**

---

## 📖 Introducción

Si estás navegando por el mundo de la nube y te encuentras migrando entre plataformas o simplemente quieres entender las diferencias entre los dos gigantes del cloud computing, has llegado al lugar adecuado. Este documento está diseñado para ser tu **guía de referencia rápida** cuando necesites encontrar el equivalente de un servicio entre **Amazon Web Services (AWS)** y **Google Cloud Platform (GCP)**.

Ya sea que estés haciendo una transición completa de una plataforma a otra, evaluando opciones para un nuevo proyecto, o simplemente necesites entender cómo se llaman las cosas en cada ecosistema, esta tabla comparativa te ayudará a orientarte. Hemos recopilado los servicios más utilizados y sus equivalentes, junto con descripciones claras que te permitirán entender rápidamente qué hace cada uno.

No importa si eres un desarrollador experimentado o alguien que está dando sus primeros pasos en la nube: este documento está pensado para ser accesible y útil. Así que, sin más preámbulos, ¡vamos a sumergirnos en el fascinante mundo de los servicios cloud! 🚀

---

## 📑 Tabla de Contenidos

- [💻 Computación](#-computación)
- [💾 Almacenamiento](#-almacenamiento)
- [🗄️ Bases de Datos](#️-bases-de-datos)
- [🌐 Redes y Contenido](#-redes-y-contenido)
- [🔒 Seguridad e Identidad](#-seguridad-e-identidad)
- [📊 Analytics y Big Data](#-analytics-y-big-data)
- [🤖 Machine Learning e Inteligencia Artificial](#-machine-learning-e-inteligencia-artificial)
- [📡 Internet de las Cosas (IoT)](#-internet-de-las-cosas-iot)
- [⚙️ DevOps y CI/CD](#️-devops-y-cicd)
- [📈 Monitoreo y Observabilidad](#-monitoreo-y-observabilidad)
- [💬 Mensajería y Colas](#-mensajería-y-colas)
- [📱 Aplicaciones y Servicios Móviles](#-aplicaciones-y-servicios-móviles)
- [🎬 Contenido y Media](#-contenido-y-media)
- [⛓️ Blockchain](#️-blockchain)
- [💰 Servicios Financieros](#-servicios-financieros)
- [🔧 Servicios Adicionales](#-servicios-adicionales)

---

## 💻 Computación

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **🖥️ Máquinas Virtuales** | `EC2` (Elastic Compute Cloud) | `Compute Engine` | Servicio de máquinas virtuales bajo demanda que permite ejecutar aplicaciones en la nube con control total sobre el sistema operativo y la configuración. |
| **⚡ Funciones Serverless** | `Lambda` | `Cloud Functions` | Servicios de computación sin servidor que ejecutan código en respuesta a eventos, escalando automáticamente según la demanda. |
| **🌱 Plataforma como Servicio** | `Elastic Beanstalk` | `App Engine` | Plataformas gestionadas que simplifican el despliegue y escalado de aplicaciones web sin necesidad de gestionar la infraestructura subyacente. |
| **🐳 Contenedores Orquestados** | `ECS` / `EKS` | `GKE` (Google Kubernetes Engine) | Plataformas orquestadas para ejecutar y gestionar aplicaciones contenedorizadas. ECS/EKS para AWS y GKE para GCP, ambos basados en Kubernetes. |
| **🚀 Container Serverless** | `Fargate` | `Cloud Run` | Servicios serverless para ejecutar contenedores sin necesidad de gestionar servidores o clústeres. |
| **📦 Batch Processing** | `AWS Batch` | `Cloud Batch` | Servicios para ejecutar trabajos de procesamiento por lotes a gran escala sin gestionar la infraestructura de computación. |
| **💡 VPS Simplificado** | `Lightsail` | - | Servicio simplificado de máquinas virtuales con precios fijos y configuración preestablecida (solo AWS). |
| **🔄 VMware en la Nube** | `VMware Cloud on AWS` | `VMware Engine` | Servicios que permiten ejecutar entornos VMware en la nube con integración nativa. |
| **💻 Workstations** | `WorkSpaces` | `Cloud Workstations` | Servicios de estaciones de trabajo virtuales gestionadas en la nube para desarrolladores y equipos. |

---

## 💾 Almacenamiento

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **📦 Almacenamiento de Objetos** | `S3` (Simple Storage Service) | `Cloud Storage` | Almacenamiento de objetos escalable para guardar y recuperar cualquier cantidad de datos desde cualquier lugar, ideal para backups, archivos estáticos y big data. |
| **💿 Almacenamiento en Bloque** | `EBS` (Elastic Block Store) | `Persistent Disk` | Almacenamiento en bloque de alto rendimiento para instancias de máquinas virtuales con características de rendimiento ajustables. |
| **📁 Sistema de Archivos Compartido** | `EFS` (Elastic File System) | `Filestore` | Sistemas de archivos compartidos y gestionados que proporcionan almacenamiento de archivos accesible desde múltiples instancias con soporte NFS. |
| **🪟 Sistema de Archivos Windows** | `FSx for Windows File Server` | `Filestore` (modo SMB) | Sistemas de archivos compartidos compatibles con Windows Server Message Block (SMB) para aplicaciones Windows. |
| **⚡ Sistema de Archivos Lustre** | `FSx for Lustre` | - | Sistema de archivos de alto rendimiento optimizado para cargas de trabajo de computación de alto rendimiento (HPC) y machine learning (solo AWS). |
| **🏢 Almacenamiento de Archivos NetApp** | `FSx for NetApp ONTAP` | - | Sistema de archivos empresarial basado en NetApp ONTAP para cargas de trabajo empresariales complejas (solo AWS). |
| **🔧 Almacenamiento de Archivos OpenZFS** | `FSx for OpenZFS` | - | Sistema de archivos basado en OpenZFS para cargas de trabajo que requieren compatibilidad con ZFS (solo AWS). |
| **🧊 Almacenamiento en Frío** | `S3 Glacier` / `S3 Glacier Deep Archive` | `Cloud Storage` (Nearline / Coldline / Archive) | Servicios de almacenamiento de bajo costo optimizados para datos de archivo y backup a largo plazo con tiempos de recuperación variables. |
| **💾 Backup y Recuperación** | `AWS Backup` | `Cloud Backup` | Servicios gestionados para automatizar y centralizar el backup y la recuperación de datos en múltiples servicios. |
| **📤 Transferencia de Datos** | `DataSync` / `Snow Family` | `Transfer Service` / `Transfer Appliance` | Servicios para transferir grandes volúmenes de datos hacia y desde la nube de forma eficiente. |

---

## 🗄️ Bases de Datos

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **🗃️ Bases de Datos Relacionales** | `RDS` (Relational Database Service) | `Cloud SQL` | Servicios de bases de datos relacionales gestionadas que soportan MySQL, PostgreSQL, SQL Server y otros motores, eliminando la necesidad de administración manual. |
| **📄 Bases de Datos NoSQL Documentales** | `DocumentDB` | `Firestore` | Bases de datos NoSQL de documentos gestionadas para aplicaciones que requieren flexibilidad en el esquema y escalabilidad horizontal. |
| **🔑 Bases de Datos NoSQL Clave-Valor** | `DynamoDB` | `Firestore` / `Bigtable` | Bases de datos NoSQL gestionadas para aplicaciones que requieren baja latencia y alta escalabilidad con modelo clave-valor. |
| **📊 Bases de Datos NoSQL Wide-Column** | `DynamoDB` | `Bigtable` | Bases de datos NoSQL de columnas anchas para aplicaciones que requieren alta escalabilidad y rendimiento para grandes volúmenes de datos. |
| **⚡ Bases de Datos en Memoria** | `ElastiCache` (Redis/Memcached) | `Memorystore` (Redis/Memcached) | Servicios de caché en memoria de alto rendimiento para mejorar el rendimiento de aplicaciones mediante la reducción de la latencia de acceso a datos. |
| **🕸️ Bases de Datos de Grafos** | `Neptune` | - | Base de datos de grafos completamente gestionada para aplicaciones que requieren trabajar con relaciones complejas entre datos (solo AWS). |
| **⏱️ Bases de Datos de Series Temporales** | `Timestream` | - | Base de datos de series temporales gestionada para IoT y análisis de telemetría (solo AWS). |
| **📈 Data Warehouse** | `Redshift` | `BigQuery` | Almacenes de datos completamente gestionados diseñados para análisis de grandes volúmenes de información con consultas SQL rápidas y escalables. |
| **🔄 Bases de Datos Multi-Modelo** | `DynamoDB` | `Firestore` | Bases de datos que soportan múltiples modelos de datos (documentos, clave-valor, grafos) en una sola plataforma. |
| **🔄 Migración de Bases de Datos** | `Database Migration Service` (DMS) | `Database Migration Service` | Servicios para migrar bases de datos a la nube con mínima interrupción y tiempo de inactividad. |
| **🗄️ Bases de Datos Oracle** | `RDS for Oracle` | `Bare Metal Solution` (Oracle) | Servicios para ejecutar bases de datos Oracle en la nube con opciones gestionadas o bare metal. |

---

## 🌐 Redes y Contenido

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **🌍 Redes Virtuales** | `VPC` (Virtual Private Cloud) | `VPC` (Virtual Private Cloud) | Redes privadas aisladas en la nube que permiten crear un entorno de red personalizado con control sobre IPs, subredes y tablas de enrutamiento. |
| **⚖️ Balanceadores de Carga** | `ELB` (Elastic Load Balancing) | `Cloud Load Balancing` | Servicios que distribuyen el tráfico de aplicaciones entre múltiples instancias para mejorar la disponibilidad y escalabilidad. |
| **🌍 CDN** | `CloudFront` | `Cloud CDN` | Redes de distribución de contenido que entregan contenido estático y dinámico desde ubicaciones cercanas a los usuarios finales para reducir la latencia. |
| **🔗 DNS** | `Route 53` | `Cloud DNS` | Servicios de DNS escalables y altamente disponibles que traducen nombres de dominio a direcciones IP y gestionan registros DNS. |
| **🔌 Conexión Dedicada** | `Direct Connect` | `Cloud Interconnect` | Servicios que proporcionan conexiones de red dedicadas entre centros de datos locales y la nube para mayor ancho de banda y menor latencia. |
| **🔐 VPN** | `VPN` (Site-to-Site / Client) | `Cloud VPN` | Servicios de red privada virtual para conectar de forma segura redes locales con recursos en la nube. |
| **🔗 Peering** | `VPC Peering` | `VPC Peering` | Servicios que permiten conectar dos VPCs para permitir el tráfico entre ellas usando direcciones IP privadas. |
| **🌐 NAT Gateway** | `NAT Gateway` | `Cloud NAT` | Servicios de traducción de direcciones de red que permiten a instancias en subredes privadas conectarse a Internet. |
| **🔥 Firewall** | `Network Firewall` | `Cloud Firewall` | Servicios de firewall gestionados para proteger aplicaciones y recursos en la nube con reglas de seguridad de red. |
| **🛡️ Protección DDoS** | `Shield` | `Cloud Armor` | Servicios de protección contra ataques de denegación de servicio distribuido (DDoS) para aplicaciones web. |
| **🛡️ WAF** | `WAF` (Web Application Firewall) | `Cloud Armor` | Firewalls de aplicaciones web que protegen aplicaciones contra vulnerabilidades comunes y ataques maliciosos. |
| **🚪 API Gateway** | `API Gateway` | `API Gateway` / `Apigee` | Servicios que actúan como punto de entrada único para APIs, gestionando autenticación, limitación de velocidad y enrutamiento de solicitudes. |
| **🕸️ Service Mesh** | `App Mesh` | `Anthos Service Mesh` | Servicios de malla de servicios para gestionar la comunicación entre microservicios con observabilidad y seguridad integradas. |
| **🎯 Traffic Director** | `Global Accelerator` | `Traffic Director` | Servicios que mejoran la disponibilidad y rendimiento de aplicaciones globales mediante el enrutamiento inteligente del tráfico. |

---

## 🔒 Seguridad e Identidad

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **👤 Gestión de Identidades** | `IAM` (Identity and Access Management) | `IAM` (Identity and Access Management) | Servicios que controlan el acceso a recursos mediante la gestión de usuarios, roles y permisos de forma segura y granular. |
| **🔑 Gestión de Claves** | `KMS` (Key Management Service) | `Cloud KMS` | Servicios para crear y gestionar claves de cifrado utilizadas para proteger datos y aplicaciones. |
| **🔐 Secrets Management** | `Secrets Manager` | `Secret Manager` | Servicios que almacenan y gestionan secretos como contraseñas, tokens API y certificados de forma segura con rotación automática. |
| **📜 Certificados SSL/TLS** | `Certificate Manager` (ACM) | `Certificate Manager` | Servicios para aprovisionar, gestionar y desplegar certificados SSL/TLS para aplicaciones y servicios. |
| **🏢 Directorio Activo** | `Directory Service` | `Managed Service for Microsoft Active Directory` | Servicios de directorio gestionados compatibles con Microsoft Active Directory para autenticación y autorización empresarial. |
| **🔓 Single Sign-On** | `SSO` (Single Sign-On) | `Identity Platform` | Servicios de inicio de sesión único que permiten a los usuarios acceder a múltiples aplicaciones con un solo conjunto de credenciales. |
| **🔍 Análisis de Seguridad** | `Security Hub` | `Security Command Center` | Servicios centralizados para gestionar y analizar la postura de seguridad en múltiples servicios y cuentas. |
| **🕵️ Detección de Amenazas** | `GuardDuty` | `Security Command Center` | Servicios de detección de amenazas que analizan continuamente eventos y logs para identificar actividad maliciosa. |
| **🔎 Inspección de Vulnerabilidades** | `Inspector` | `Security Command Center` | Servicios que evalúan automáticamente aplicaciones y recursos para detectar vulnerabilidades de seguridad. |
| **📋 Análisis de Configuración** | `Config` | `Security Command Center` | Servicios que evalúan y auditan la configuración de recursos para asegurar el cumplimiento de políticas de seguridad. |
| **📦 Artifact Registry** | `Artifact` | `Artifact Registry` | Repositorios centralizados para almacenar y gestionar artefactos de software, imágenes de contenedores y paquetes. |
| **🔐 Hardware Security Module** | `CloudHSM` | `Cloud HSM` | Módulos de seguridad de hardware dedicados para operaciones criptográficas con claves bajo control del cliente. |
| **🔒 Encriptación de Datos** | `CloudHSM` / `KMS` | `Cloud HSM` / `Cloud KMS` | Servicios para encriptar datos en reposo y en tránsito con control granular sobre las claves de cifrado. |

---

## 📊 Analytics y Big Data

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **📈 Data Warehouse** | `Redshift` | `BigQuery` | Almacenes de datos completamente gestionados diseñados para análisis de grandes volúmenes de información con consultas SQL rápidas. |
| **⚙️ Procesamiento de Datos** | `EMR` (Elastic MapReduce) | `Dataproc` | Servicios gestionados para procesar grandes volúmenes de datos utilizando frameworks como Hadoop y Spark de forma rápida y eficiente. |
| **🌊 Streaming de Datos** | `Kinesis Data Streams` / `Kinesis Data Firehose` | `Pub/Sub` / `Dataflow` | Servicios para procesar y analizar flujos de datos en tiempo real para aplicaciones de análisis y machine learning. |
| **🔄 ETL** | `Glue` | `Dataflow` / `Dataprep` | Servicios de extracción, transformación y carga (ETL) para preparar y transformar datos para análisis. |
| **🔍 Análisis de Datos** | `Athena` | `BigQuery` | Servicios de consulta interactiva que permiten analizar datos directamente desde almacenamiento de objetos usando SQL estándar. |
| **🏞️ Lago de Datos** | `S3` + `Lake Formation` | `BigLake` | Servicios y herramientas para construir, gestionar y proteger lagos de datos escalables. |
| **📝 Análisis de Logs** | `CloudWatch Logs Insights` | `Cloud Logging` | Servicios para consultar y analizar logs de aplicaciones y servicios para troubleshooting y análisis. |
| **📊 Business Intelligence** | `QuickSight` | `Looker` | Servicios de inteligencia empresarial para crear visualizaciones y dashboards interactivos a partir de datos. |
| **📚 Data Catalog** | `Glue Data Catalog` | `Data Catalog` | Catálogos de datos centralizados para descubrir, entender y gestionar metadatos de datos en la organización. |
| **⚡ Análisis de Datos en Tiempo Real** | `Kinesis Data Analytics` | `Dataflow` | Servicios para procesar y analizar flujos de datos en tiempo real con consultas SQL o código personalizado. |
| **🧹 Preparación de Datos** | `Glue DataBrew` | `Dataprep` | Servicios visuales para limpiar, normalizar y preparar datos sin necesidad de escribir código. |
| **🔍 Análisis de Datos NoSQL** | `DocumentDB` (con integración de análisis) | `BigQuery` (con Firestore) | Servicios para analizar datos almacenados en bases de datos NoSQL usando herramientas de análisis estándar. |

---

## 🤖 Machine Learning e Inteligencia Artificial

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **🧠 Plataforma ML** | `SageMaker` | `Vertex AI` | Plataformas completas para construir, entrenar y desplegar modelos de machine learning a escala. |
| **🤖 AutoML** | `SageMaker Autopilot` | `AutoML` | Servicios que automatizan el proceso de construcción de modelos de machine learning sin necesidad de experiencia profunda en ML. |
| **👁️ Visión por Computadora** | `Rekognition` | `Vision AI` | Servicios de análisis de imágenes y videos que pueden detectar objetos, escenas, texto y caras en contenido visual. |
| **💬 Procesamiento de Lenguaje Natural** | `Comprehend` | `Natural Language AI` | Servicios de procesamiento de lenguaje natural que pueden analizar texto, extraer información y entender el sentimiento. |
| **💭 Conversación y Chatbots** | `Lex` | `Dialogflow` | Servicios para construir interfaces conversacionales y chatbots inteligentes con procesamiento de lenguaje natural. |
| **🌍 Traducción** | `Translate` | `Translation AI` | Servicios de traducción automática que pueden traducir texto entre múltiples idiomas con alta precisión. |
| **🔊 Síntesis de Voz** | `Polly` | `Text-to-Speech` | Servicios que convierten texto en habla natural con múltiples voces y idiomas disponibles. |
| **🎤 Reconocimiento de Voz** | `Transcribe` | `Speech-to-Text` | Servicios que convierten audio en texto transcrito con soporte para múltiples idiomas y acentos. |
| **⭐ Recomendaciones** | `Personalize` | `Recommendations AI` | Servicios que utilizan machine learning para proporcionar recomendaciones personalizadas a los usuarios. |
| **⚠️ Detección de Anomalías** | `Lookout for Metrics` | `Anomaly Detection` | Servicios que utilizan machine learning para detectar anomalías en métricas y datos de series temporales. |
| **📈 Forecasting** | `Forecast` | - | Servicio de pronóstico de series temporales que utiliza machine learning para predecir tendencias futuras (solo AWS). |
| **📄 Textract** | `Textract` | `Document AI` | Servicios que extraen texto y datos estructurados de documentos escaneados usando OCR y machine learning. |
| **🧬 Deep Learning Containers** | `Deep Learning Containers` | `Deep Learning VM` | Imágenes preconfiguradas con frameworks de deep learning para entrenar modelos de forma rápida y eficiente. |
| **🔄 ML Ops** | `SageMaker MLOps` | `Vertex AI Pipelines` | Herramientas y servicios para gestionar el ciclo de vida completo de modelos de machine learning en producción. |
| **📦 Feature Store** | `SageMaker Feature Store` | `Vertex AI Feature Store` | Almacenes centralizados para almacenar, compartir y gestionar características (features) de machine learning. |

---

## 📡 Internet de las Cosas (IoT)

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **📡 Plataforma IoT** | `IoT Core` | `Pub/Sub` | Plataformas para conectar, gestionar y comunicarse con dispositivos IoT de forma segura y escalable. Nota: Cloud IoT Core fue deprecado en agosto de 2023; GCP recomienda usar Pub/Sub directamente. |
| **📊 Análisis IoT** | `IoT Analytics` | - | Servicio para analizar datos de dispositivos IoT y obtener insights (solo AWS). |
| **🌐 Edge Computing** | `IoT Greengrass v2` | `Edge TPU` | Servicios que permiten ejecutar computación y análisis en dispositivos edge cerca de donde se generan los datos. Nota: AWS IoT Greengrass v1 está en proceso de suspensión; se recomienda usar v2. |
| **📱 Gestión de Dispositivos** | `IoT Device Management` | `Pub/Sub` + `Cloud Functions` | Servicios para registrar, organizar y gestionar grandes flotas de dispositivos IoT de forma centralizada. |
| **📈 Telemetría** | `IoT SiteWise` | - | Servicio para recopilar, organizar y analizar datos de equipos industriales (solo AWS). |
| **⚡ Eventos IoT** | `IoT Events` | - | Servicio para detectar y responder a eventos de dispositivos IoT en tiempo real (solo AWS). |

---

## ⚙️ DevOps y CI/CD

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **🔄 CI/CD** | `CodePipeline` | `Cloud Build` | Servicios de integración y despliegue continuo que automatizan el proceso de construcción, prueba y despliegue de aplicaciones. |
| **🔨 Build** | `CodeBuild` | `Cloud Build` | Servicios para compilar código fuente, ejecutar tests y crear artefactos listos para producción. |
| **🚀 Deploy** | `CodeDeploy` | `Cloud Deploy` | Servicios para automatizar el despliegue de aplicaciones en instancias EC2, contenedores o funciones serverless. |
| **📦 Repositorio de Código** | `CodeCommit` | `Cloud Source Repositories` | Repositorios de código fuente gestionados basados en Git para almacenar y versionar código de forma segura. |
| **🐳 Container Registry** | `ECR` (Elastic Container Registry) | `Container Registry` / `Artifact Registry` | Registros privados para almacenar y gestionar imágenes de contenedores Docker de forma segura y escalable. |
| **⚙️ Gestión de Configuración** | `Systems Manager` | `Cloud Deployment Manager` | Servicios para gestionar y automatizar la configuración de recursos y aplicaciones en la nube. |
| **🏗️ Orquestación de Infraestructura** | `CloudFormation` | `Deployment Manager` / `Terraform` | Servicios de infraestructura como código para definir, provisionar y gestionar recursos de forma declarativa. |
| **🔧 Gestión de Parches** | `Systems Manager Patch Manager` | `OS Config` | Servicios para automatizar la aplicación de parches y actualizaciones en instancias y sistemas operativos. |
| **📝 Gestión de Parámetros** | `Systems Manager Parameter Store` | `Secret Manager` | Servicios para almacenar y gestionar parámetros de configuración y secretos de forma centralizada. |

---

## 📈 Monitoreo y Observabilidad

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **📊 Monitoreo** | `CloudWatch` | `Cloud Monitoring` | Servicios de monitoreo y observabilidad que recopilan métricas, logs y eventos para ayudar a mantener la salud y el rendimiento de las aplicaciones. |
| **📝 Logging** | `CloudWatch Logs` | `Cloud Logging` | Servicios para recopilar, almacenar y analizar logs de aplicaciones y servicios para troubleshooting y auditoría. |
| **🔍 Tracing** | `X-Ray` | `Cloud Trace` | Servicios de seguimiento distribuido para analizar y depurar aplicaciones distribuidas y microservicios. |
| **📊 Dashboards** | `CloudWatch Dashboards` | `Cloud Monitoring Dashboards` | Servicios para crear dashboards personalizados que visualizan métricas y logs de aplicaciones y servicios. |
| **🚨 Alertas** | `CloudWatch Alarms` | `Cloud Monitoring Alerts` | Servicios para configurar alertas basadas en métricas y notificaciones cuando se alcanzan umbrales definidos. |
| **🤖 Synthetic Monitoring** | `Synthetics` | `Cloud Monitoring Uptime Checks` | Servicios para monitorear la disponibilidad y rendimiento de aplicaciones mediante pruebas sintéticas automatizadas. |
| **🗺️ Service Map** | `X-Ray Service Map` | `Cloud Trace` | Visualizaciones de mapas de servicios que muestran las relaciones y dependencias entre componentes de aplicaciones. |
| **⚡ APM** | `X-Ray` | `Cloud Trace` / `APM` | Servicios de Application Performance Monitoring para analizar el rendimiento de aplicaciones en tiempo real. |

---

## 💬 Mensajería y Colas

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **📬 Message Queues** | `SQS` (Simple Queue Service) | `Cloud Tasks` / `Cloud Pub/Sub` | Servicios de mensajería que permiten desacoplar componentes de aplicaciones mediante colas de mensajes. |
| **📢 Pub/Sub** | `SNS` (Simple Notification Service) | `Cloud Pub/Sub` | Servicios de publicación/suscripción para enviar mensajes a múltiples suscriptores de forma desacoplada. |
| **🚌 Event Bus** | `EventBridge` | `Eventarc` | Servicios de bus de eventos para conectar aplicaciones usando eventos de forma desacoplada y escalable. |
| **🔍 Message Filtering** | `SQS` / `SNS` | `Cloud Pub/Sub` | Servicios que permiten filtrar y enrutar mensajes basándose en atributos y contenido. |

---

## 📱 Aplicaciones y Servicios Móviles

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **📱 Backend Móvil** | `Amplify` | `Firebase` | Plataformas completas para desarrollar y desplegar aplicaciones móviles y web con backend gestionado. |
| **🔐 Autenticación Móvil** | `Cognito` | `Firebase Authentication` | Servicios de autenticación y autorización para aplicaciones móviles y web con soporte para múltiples proveedores de identidad. |
| **🔔 Notificaciones Push** | `SNS` | `Firebase Cloud Messaging` | Servicios para enviar notificaciones push a dispositivos móviles de forma escalable y confiable. |
| **💾 Almacenamiento Móvil** | `Amplify Storage` | `Firebase Storage` | Servicios de almacenamiento para aplicaciones móviles con sincronización automática y acceso offline. |
| **📊 Analytics Móvil** | `Pinpoint` | `Firebase Analytics` | Servicios de análisis para aplicaciones móviles que proporcionan insights sobre el comportamiento de los usuarios. |

---

## 🎬 Contenido y Media

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **🎥 Streaming de Video** | `MediaLive` / `MediaPackage` | - | Servicios para procesar, empaquetar y distribuir contenido de video en streaming (solo AWS). |
| **🎞️ Transcodificación de Video** | `Elemental MediaConvert` | - | Servicio para convertir archivos de video entre diferentes formatos y resoluciones (solo AWS). |
| **💿 Almacenamiento de Video** | `MediaStore` | - | Almacenamiento optimizado para contenido de video con baja latencia (solo AWS). |
| **👁️ Análisis de Video** | `Rekognition Video` | `Video Intelligence API` | Servicios de análisis de video que pueden detectar objetos, escenas, texto y actividad en videos. |
| **📺 Streaming en Vivo** | `IVS` (Interactive Video Service) | - | Servicio para streaming de video interactivo de baja latencia (solo AWS). |

---

## ⛓️ Blockchain

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **⛓️ Blockchain Gestionado** | `Managed Blockchain` | - | Servicio para crear y gestionar redes blockchain usando Hyperledger Fabric o Ethereum (solo AWS). |
| **📒 Quantum Ledger Database** | `QLDB` (Quantum Ledger Database) | - | Base de datos de libro mayor inmutable y verificable criptográficamente (solo AWS). |

---

## 💰 Servicios Financieros

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **💳 Pagos** | - | `Payment Gateway API` | Servicio para procesar pagos en aplicaciones (solo GCP). |
| **🧾 Facturación** | `Billing and Cost Management` | `Cloud Billing` | Servicios para gestionar facturación, costos y presupuestos de recursos en la nube. |
| **💵 Optimización de Costos** | `Cost Explorer` | `Recommender` | Servicios para analizar y optimizar costos de infraestructura en la nube. |

---

## 🔧 Servicios Adicionales

| Servicio | AWS | GCP | Descripción |
|----------|-----|-----|-------------|
| **🔍 Búsqueda** | `CloudSearch` / `OpenSearch` | - | Servicios de búsqueda gestionados para añadir capacidades de búsqueda a aplicaciones (solo AWS). |
| **📧 Email** | `SES` (Simple Email Service) | `SendGrid` (partner) | Servicios para enviar emails transaccionales y de marketing de forma confiable y escalable. |
| **🔄 Workflow** | `Step Functions` | `Workflows` | Servicios para orquestar componentes de aplicaciones distribuidos mediante flujos de trabajo visuales o basados en código. |
| **🔗 App Integration** | `AppSync` | - | Servicio para crear APIs GraphQL gestionadas con sincronización de datos en tiempo real (solo AWS). |
| **🎮 Game Tech** | `GameLift` | - | Servicio para desplegar, operar y escalar servidores de juegos multijugador (solo AWS). |
| **🤖 Robótica** | `RoboMaker` | - | Servicio para desarrollar, probar y desplegar aplicaciones robóticas (solo AWS). |
| **🛰️ Ground Station** | `Ground Station` | - | Servicio para controlar satélites y procesar datos satelitales (solo AWS). |
| **🚚 Migration Hub** | `Migration Hub` | - | Servicio centralizado para rastrear el progreso de migraciones de aplicaciones a AWS (solo AWS). Nota: En mantenimiento desde noviembre 2025. |
| **🔍 Application Discovery** | `Application Discovery Service` | - | Servicio para descubrir y mapear aplicaciones locales antes de migrar a la nube (solo AWS). Nota: En mantenimiento desde noviembre 2025. |
| **🖥️ Mainframe Modernization** | `Mainframe Modernization` | - | Servicio para modernizar y migrar aplicaciones de mainframe a la nube (solo AWS). Nota: En mantenimiento desde noviembre 2025. |
| **🔌 Cloud Endpoints** | - | `Cloud Endpoints` | Servicio para desarrollar, desplegar y gestionar APIs (solo GCP). |
| **⏰ Cloud Scheduler** | `EventBridge Scheduler` | `Cloud Scheduler` | Servicios para programar trabajos y tareas recurrentes de forma confiable. |
| **📋 Cloud Tasks** | - | `Cloud Tasks` | Servicio para gestionar tareas asíncronas distribuidas (solo GCP). |
| **🌪️ Cloud Composer** | - | `Cloud Composer` | Servicio gestionado de Apache Airflow para orquestar workflows de datos (solo GCP). |
| **🔀 Cloud Data Fusion** | - | `Cloud Data Fusion` | Servicio visual para construir y gestionar pipelines de datos ETL/ELT (solo GCP). |
| **🌊 Cloud Datastream** | `DMS` | `Datastream` | Servicios para replicar datos en tiempo real desde bases de datos relacionales. |
| **🌍 Cloud Spanner** | - | `Cloud Spanner` | Base de datos relacional globalmente distribuida con consistencia transaccional fuerte (solo GCP). |
| **⚡ Cloud Memorystore** | - | `Memorystore` | Servicio de caché en memoria gestionado (solo GCP, ya incluido en sección de bases de datos). |
| **📁 Cloud Filestore** | - | `Filestore` | Sistema de archivos compartido gestionado (solo GCP, ya incluido en sección de almacenamiento). |
| **☸️ Anthos** | - | `Anthos` | Plataforma para gestionar aplicaciones en múltiples nubes y entornos (solo GCP). |
| **🚀 Cloud Run** | - | `Cloud Run` | Plataforma serverless para ejecutar contenedores (solo GCP, ya incluido en contenedores). |
| **🌱 App Engine** | - | `App Engine` | Plataforma como servicio para aplicaciones web (solo GCP, ya incluido en computación). |
| **⚡ Cloud Functions** | - | `Cloud Functions` | Funciones serverless (solo GCP, ya incluido en computación). |
| **🔨 Cloud Build** | - | `Cloud Build` | Servicio de CI/CD (solo GCP, ya incluido en DevOps). |
| **🚀 Cloud Deploy** | - | `Cloud Deploy` | Servicio de despliegue continuo (solo GCP, ya incluido en DevOps). |
| **📦 Cloud Source Repositories** | - | `Cloud Source Repositories` | Repositorios de código Git (solo GCP, ya incluido en DevOps). |
| **📦 Artifact Registry** | - | `Artifact Registry` | Registro de artefactos (solo GCP, ya incluido en DevOps). |
| **📝 Cloud Logging** | - | `Cloud Logging` | Servicio de logging (solo GCP, ya incluido en monitoreo). |
| **📊 Cloud Monitoring** | - | `Cloud Monitoring` | Servicio de monitoreo (solo GCP, ya incluido en monitoreo). |
| **🔍 Cloud Trace** | - | `Cloud Trace` | Servicio de tracing (solo GCP, ya incluido en monitoreo). |
| **📈 Cloud Profiler** | - | `Cloud Profiler` | Servicio para analizar el rendimiento de aplicaciones en producción (solo GCP). |
| **🐛 Cloud Debugger** | - | `Cloud Debugger` | Servicio para depurar aplicaciones en producción sin afectar el rendimiento (solo GCP). |
| **❌ Cloud Error Reporting** | - | `Error Reporting` | Servicio para rastrear y analizar errores en aplicaciones (solo GCP). |
| **📋 Cloud Asset Inventory** | - | `Cloud Asset Inventory` | Servicio para descubrir, monitorear y analizar todos los recursos en GCP (solo GCP). |
| **🗂️ Cloud Resource Manager** | - | `Cloud Resource Manager` | Servicio para organizar recursos en proyectos, carpetas y organizaciones (solo GCP). |
| **💳 Cloud Billing API** | - | `Cloud Billing API` | API para gestionar facturación y costos programáticamente (solo GCP). |
| **💡 Cloud Recommender** | - | `Recommender` | Servicio que proporciona recomendaciones para optimizar costos, seguridad y rendimiento (solo GCP). |
| **🛠️ Cloud Operations Suite** | - | `Cloud Operations` (formerly Stackdriver) | Suite completa de herramientas de monitoreo, logging, tracing y debugging (solo GCP). |

---

## 📝 Notas Finales

**Cloud Rosetta Stone** es una guía de referencia rápida y exhaustiva que cubre la mayoría de los servicios principales disponibles en AWS y GCP. Ambos proveedores ofrecen cientos de servicios adicionales con características únicas que evolucionan constantemente. Te recomendamos consultar la documentación oficial de cada plataforma para obtener información detallada sobre funcionalidades específicas, precios y mejores prácticas.

¿Tienes sugerencias para mejorar esta comparación o quieres añadir más servicios? ¡Las contribuciones son bienvenidas! 🎉

---

<div align="center">

**Cloud Rosetta Stone** 🗿

**Última actualización: Diciembre 2025** 📅

*Mantenido con ❤️ para la comunidad cloud*

</div>
