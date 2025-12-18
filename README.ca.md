# ☁️ Cloud Rosetta Stone: AWS vs GCP

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Última Actualització](https://img.shields.io/badge/Actualitzat-Desembre_2025-blue?style=for-the-badge)

<div align="center">

[Español](README.md) • [English](README.en.md) • [Català](README.ca.md)

</div>

> **La teva guia definitiva per navegar entre els dos gegants del cloud computing**

---

## 📖 Introducció

Si estàs navegant pel món del núvol i et trobes migrant entre plataformes o simplement vols entendre les diferències entre els dos gegants del cloud computing, has arribat al lloc adequat. Aquest document està dissenyat per ser la teva guia de referència ràpida quan necessitis trobar l'equivalent d'un servei entre **Amazon Web Services (AWS)** i **Google Cloud Platform (GCP)**.

Ja sigui que estiguis fent una transició completa d'una plataforma a una altra, avaluant opcions per a un nou projecte, o simplement necessitis entendre com es diuen les coses en cada ecosistema, aquesta taula comparativa t'ajudarà a orientar-te. Hem recopilat els serveis més utilitzats i els seus equivalents, juntament amb descripcions clares que et permetran entendre ràpidament què fa cadascun.

No importa si ets un desenvolupador experimentat o algú que està donant els seus primers passos al núvol: aquest document està pensat per ser accessible i útil. Així que, sense més preàmbuls, som-hi a submergir-nos en el fascinant món dels serveis cloud! 🚀

---

## 📑 Taula de Continguts

- [💻 Computació](#-computació)
- [💾 Emmagatzematge](#-emmagatzematge)
- [🗄️ Bases de Dades](#️-bases-de-dades)
- [🌐 Xarxes i Contingut](#-xarxes-i-contingut)
- [🔒 Seguretat i Identitat](#-seguretat-i-identitat)
- [📊 Analytics i Big Data](#-analytics-i-big-data)
- [🤖 Machine Learning i Intel·ligència Artificial](#-machine-learning-i-intel·ligència-artificial)
- [📡 Internet de les Coses (IoT)](#-internet-de-les-coses-iot)
- [⚙️ DevOps i CI/CD](#️-devops-i-cicd)
- [📈 Monitorització i Observabilitat](#-monitorització-i-observabilitat)
- [💬 Missatgeria i Cues](#-missatgeria-i-cues)
- [📱 Aplicacions i Serveis Mòbils](#-aplicacions-i-serveis-mòbils)
- [🎬 Contingut i Media](#-contingut-i-media)
- [⛓️ Blockchain](#️-blockchain)
- [💰 Serveis Financers](#-serveis-financers)
- [🔧 Serveis Addicionals](#-serveis-adicionals)

---

## 💻 Computació

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **🖥️ Màquines Virtuals** | `EC2` (Elastic Compute Cloud) | `Compute Engine` | Servei de màquines virtuals sota demanda que permet executar aplicacions al núvol amb control total sobre el sistema operatiu i la configuració. |
| **⚡ Funcions Serverless** | `Lambda` | `Cloud Functions` | Serveis de computació sense servidor que executen codi en resposta a esdeveniments, escalant automàticament segons la demanda. |
| **🌱 Plataforma com a Servei** | `Elastic Beanstalk` | `App Engine` | Plataformes gestionades que simplifiquen el desplegament i escalat d'aplicacions web sense necessitat de gestionar la infraestructura subjacent. |
| **🐳 Contenidors Orquestrats** | `ECS` / `EKS` | `GKE` (Google Kubernetes Engine) | Plataformes orquestrades per executar i gestionar aplicacions contenidoritzades. ECS/EKS per a AWS i GKE per a GCP, tots dos basats en Kubernetes. |
| **🚀 Container Serverless** | `Fargate` | `Cloud Run` | Serveis serverless per executar contenidors sense necessitat de gestionar servidors o clústers. |
| **📦 Batch Processing** | `AWS Batch` | `Cloud Batch` | Serveis per executar treballs de processament per lots a gran escala sense gestionar la infraestructura de computació. |
| **💡 VPS Simplificat** | `Lightsail` | - | Servei simplificat de màquines virtuals amb preus fixos i configuració preestablerta (només AWS). |
| **🔄 VMware al Núvol** | `VMware Cloud on AWS` | `VMware Engine` | Serveis que permeten executar entorns VMware al núvol amb integració nativa. |
| **💻 Workstations** | `WorkSpaces` | `Cloud Workstations` | Serveis d'estacions de treball virtuals gestionades al núvol per a desenvolupadors i equips. |

---

## 💾 Emmagatzematge

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **📦 Emmagatzematge d'Objectes** | `S3` (Simple Storage Service) | `Cloud Storage` | Emmagatzematge d'objectes escalable per guardar i recuperar qualsevol quantitat de dades des de qualsevol lloc, ideal per a còpies de seguretat, fitxers estàtics i big data. |
| **💿 Emmagatzematge en Bloc** | `EBS` (Elastic Block Store) | `Persistent Disk` | Emmagatzematge en bloc d'alt rendiment per a instàncies de màquines virtuals amb característiques de rendiment ajustables. |
| **📁 Sistema de Fitxers Compartit** | `EFS` (Elastic File System) | `Filestore` | Sistemes de fitxers compartits i gestionats que proporcionen emmagatzematge de fitxers accessible des de múltiples instàncies amb suport NFS. |
| **🪟 Sistema de Fitxers Windows** | `FSx for Windows File Server` | `Filestore` (mode SMB) | Sistemes de fitxers compartits compatibles amb Windows Server Message Block (SMB) per a aplicacions Windows. |
| **⚡ Sistema de Fitxers Lustre** | `FSx for Lustre` | - | Sistema de fitxers d'alt rendiment optimitzat per a càrregues de treball de computació d'alt rendiment (HPC) i machine learning (només AWS). |
| **🏢 Emmagatzematge de Fitxers NetApp** | `FSx for NetApp ONTAP` | - | Sistema de fitxers empresarial basat en NetApp ONTAP per a càrregues de treball empresarials complexes (només AWS). |
| **🔧 Emmagatzematge de Fitxers OpenZFS** | `FSx for OpenZFS` | - | Sistema de fitxers basat en OpenZFS per a càrregues de treball que requereixen compatibilitat amb ZFS (només AWS). |
| **🧊 Emmagatzematge en Fred** | `S3 Glacier` / `S3 Glacier Deep Archive` | `Cloud Storage` (Nearline / Coldline / Archive) | Serveis d'emmagatzematge de baix cost optimitzats per a dades d'arxiu i còpia de seguretat a llarg termini amb temps de recuperació variables. |
| **💾 Còpia de Seguretat i Recuperació** | `AWS Backup` | `Cloud Backup` | Serveis gestionats per automatitzar i centralitzar la còpia de seguretat i la recuperació de dades en múltiples serveis. |
| **📤 Transferència de Dades** | `DataSync` / `Snow Family` | `Transfer Service` / `Transfer Appliance` | Serveis per transferir grans volums de dades cap a i des del núvol de forma eficient. |

---

## 🗄️ Bases de Dades

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **🗃️ Bases de Dades Relacionals** | `RDS` (Relational Database Service) | `Cloud SQL` | Serveis de bases de dades relacionals gestionades que suporten MySQL, PostgreSQL, SQL Server i altres motors, eliminant la necessitat d'administració manual. |
| **📄 Bases de Dades NoSQL Documentals** | `DocumentDB` | `Firestore` | Bases de dades NoSQL de documents gestionades per a aplicacions que requereixen flexibilitat en l'esquema i escalabilitat horitzontal. |
| **🔑 Bases de Dades NoSQL Clau-Valor** | `DynamoDB` | `Firestore` / `Bigtable` | Bases de dades NoSQL gestionades per a aplicacions que requereixen baixa latència i alta escalabilitat amb model clau-valor. |
| **📊 Bases de Dades NoSQL Wide-Column** | `DynamoDB` | `Bigtable` | Bases de dades NoSQL de columnes amples per a aplicacions que requereixen alta escalabilitat i rendiment per a grans volums de dades. |
| **⚡ Bases de Dades en Memòria** | `ElastiCache` (Redis/Memcached) | `Memorystore` (Redis/Memcached) | Serveis de memòria cau en memòria d'alt rendiment per millorar el rendiment d'aplicacions mitjançant la reducció de la latència d'accés a dades. |
| **🕸️ Bases de Dades de Grafs** | `Neptune` | - | Base de dades de grafs completament gestionada per a aplicacions que requereixen treballar amb relacions complexes entre dades (només AWS). |
| **⏱️ Bases de Dades de Sèries Temporals** | `Timestream` | - | Base de dades de sèries temporals gestionada per a IoT i anàlisi de telemetria (només AWS). |
| **📈 Data Warehouse** | `Redshift` | `BigQuery` | Magatzems de dades completament gestionats dissenyats per a l'anàlisi de grans volums d'informació amb consultes SQL ràpides i escalables. |
| **🔄 Bases de Dades Multi-Model** | `DynamoDB` | `Firestore` | Bases de dades que suporten múltiples models de dades (documents, clau-valor, grafs) en una sola plataforma. |
| **🔄 Migració de Bases de Dades** | `Database Migration Service` (DMS) | `Database Migration Service` | Serveis per migrar bases de dades al núvol amb mínima interrupció i temps d'inactivitat. |
| **🗄️ Bases de Dades Oracle** | `RDS for Oracle` | `Bare Metal Solution` (Oracle) | Serveis per executar bases de dades Oracle al núvol amb opcions gestionades o bare metal. |

---

## 🌐 Xarxes i Contingut

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **🌍 Xarxes Virtuals** | `VPC` (Virtual Private Cloud) | `VPC` (Virtual Private Cloud) | Xarxes privades aïllades al núvol que permeten crear un entorn de xarxa personalitzat amb control sobre IPs, subxarxes i taules d'enrutament. |
| **⚖️ Balancejadors de Càrrega** | `ELB` (Elastic Load Balancing) | `Cloud Load Balancing` | Serveis que distribueixen el tràfic d'aplicacions entre múltiples instàncies per millorar la disponibilitat i escalabilitat. |
| **🌍 CDN** | `CloudFront` | `Cloud CDN` | Xarxes de distribució de contingut que lliuren contingut estàtic i dinàmic des de ubicacions properes als usuaris finals per reduir la latència. |
| **🔗 DNS** | `Route 53` | `Cloud DNS` | Serveis de DNS escalables i altament disponibles que tradueixen noms de domini a adreces IP i gestionen registres DNS. |
| **🔌 Connexió Dedicada** | `Direct Connect` | `Cloud Interconnect` | Serveis que proporcionen connexions de xarxa dedicades entre centres de dades locals i el núvol per major amplada de banda i menor latència. |
| **🔐 VPN** | `VPN` (Site-to-Site / Client) | `Cloud VPN` | Serveis de xarxa privada virtual per connectar de forma segura xarxes locals amb recursos al núvol. |
| **🔗 Peering** | `VPC Peering` | `VPC Peering` | Serveis que permeten connectar dues VPCs per permetre el tràfic entre elles usant adreces IP privades. |
| **🌐 NAT Gateway** | `NAT Gateway` | `Cloud NAT` | Serveis de traducció d'adreces de xarxa que permeten a instàncies en subxarxes privades connectar-se a Internet. |
| **🔥 Firewall** | `Network Firewall` | `Cloud Firewall` | Serveis de firewall gestionats per protegir aplicacions i recursos al núvol amb regles de seguretat de xarxa. |
| **🛡️ Protecció DDoS** | `Shield` | `Cloud Armor` | Serveis de protecció contra atacs de denegació de servei distribuït (DDoS) per a aplicacions web. |
| **🛡️ WAF** | `WAF` (Web Application Firewall) | `Cloud Armor` | Firewalls d'aplicacions web que protegeixen aplicacions contra vulnerabilitats comunes i atacs maliciosos. |
| **🚪 API Gateway** | `API Gateway` | `API Gateway` / `Apigee` | Serveis que actuen com a punt d'entrada únic per a APIs, gestionant autenticació, limitació de velocitat i encaminament de sol·licituds. |
| **🕸️ Service Mesh** | `App Mesh` | `Anthos Service Mesh` | Serveis de malla de serveis per gestionar la comunicació entre microserveis amb observabilitat i seguretat integrades. |
| **🎯 Traffic Director** | `Global Accelerator` | `Traffic Director` | Serveis que milloren la disponibilitat i rendiment d'aplicacions globals mitjançant l'encaminament intel·ligent del tràfic. |

---

## 🔒 Seguretat i Identitat

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **👤 Gestió d'Identitats** | `IAM` (Identity and Access Management) | `IAM` (Identity and Access Management) | Serveis que controlen l'accés a recursos mitjançant la gestió d'usuaris, rols i permisos de forma segura i granular. |
| **🔑 Gestió de Claus** | `KMS` (Key Management Service) | `Cloud KMS` | Serveis per crear i gestionar claus de xifratge utilitzades per protegir dades i aplicacions. |
| **🔐 Gestió de Secrets** | `Secrets Manager` | `Secret Manager` | Serveis que emmagatzemen i gestionen secrets com contrasenyes, tokens API i certificats de forma segura amb rotació automàtica. |
| **📜 Certificats SSL/TLS** | `Certificate Manager` (ACM) | `Certificate Manager` | Serveis per aprovisionar, gestionar i desplegar certificats SSL/TLS per a aplicacions i serveis. |
| **🏢 Directori Actiu** | `Directory Service` | `Managed Service for Microsoft Active Directory` | Serveis de directori gestionats compatibles amb Microsoft Active Directory per a autenticació i autorització empresarial. |
| **🔓 Single Sign-On** | `SSO` (Single Sign-On) | `Identity Platform` | Serveis d'inici de sessió únic que permeten als usuaris accedir a múltiples aplicacions amb un sol conjunt de credencials. |
| **🔍 Anàlisi de Seguretat** | `Security Hub` | `Security Command Center` | Serveis centralitzats per gestionar i analitzar la postura de seguretat en múltiples serveis i comptes. |
| **🕵️ Detecció d'Amenaces** | `GuardDuty` | `Security Command Center` | Serveis de detecció d'amenaces que analitzen contínuament esdeveniments i logs per identificar activitat maliciosa. |
| **🔎 Inspecció de Vulnerabilitats** | `Inspector` | `Security Command Center` | Serveis que avaluen automàticament aplicacions i recursos per detectar vulnerabilitats de seguretat. |
| **📋 Anàlisi de Configuració** | `Config` | `Security Command Center` | Serveis que avaluen i auditen la configuració de recursos per assegurar el compliment de polítiques de seguretat. |
| **📦 Artifact Registry** | `Artifact` | `Artifact Registry` | Repositoris centralitzats per emmagatzemar i gestionar artefactes de programari, imatges de contenidors i paquets. |
| **🔐 Hardware Security Module** | `CloudHSM` | `Cloud HSM` | Mòduls de seguretat de maquinari dedicats per a operacions criptogràfiques amb claus sota control del client. |
| **🔒 Xifratge de Dades** | `CloudHSM` / `KMS` | `Cloud HSM` / `Cloud KMS` | Serveis per xifrar dades en repòs i en trànsit amb control granular sobre les claus de xifratge. |

---

## 📊 Analytics i Big Data

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **📈 Data Warehouse** | `Redshift` | `BigQuery` | Magatzems de dades completament gestionats dissenyats per a l'anàlisi de grans volums d'informació amb consultes SQL ràpides. |
| **⚙️ Processament de Dades** | `EMR` (Elastic MapReduce) | `Dataproc` | Serveis gestionats per processar grans volums de dades utilitzant frameworks com Hadoop i Spark de forma ràpida i eficient. |
| **🌊 Streaming de Dades** | `Kinesis Data Streams` / `Kinesis Data Firehose` | `Pub/Sub` / `Dataflow` | Serveis per processar i analitzar fluxos de dades en temps real per a aplicacions d'anàlisi i machine learning. |
| **🔄 ETL** | `Glue` | `Dataflow` / `Dataprep` | Serveis d'extracció, transformació i càrrega (ETL) per preparar i transformar dades per a anàlisi. |
| **🔍 Anàlisi de Dades** | `Athena` | `BigQuery` | Serveis de consulta interactiva que permeten analitzar dades directament des d'emmagatzematge d'objectes usant SQL estàndard. |
| **🏞️ Llac de Dades** | `S3` + `Lake Formation` | `BigLake` | Serveis i eines per construir, gestionar i protegir llacs de dades escalables. |
| **📝 Anàlisi de Logs** | `CloudWatch Logs Insights` | `Cloud Logging` | Serveis per consultar i analitzar logs d'aplicacions i serveis per a troubleshooting i anàlisi. |
| **📊 Business Intelligence** | `QuickSight` | `Looker` | Serveis d'intel·ligència empresarial per crear visualitzacions i dashboards interactius a partir de dades. |
| **📚 Data Catalog** | `Glue Data Catalog` | `Data Catalog` | Catàlegs de dades centralitzats per descobrir, entendre i gestionar metadades de dades a l'organització. |
| **⚡ Anàlisi de Dades en Temps Real** | `Kinesis Data Analytics` | `Dataflow` | Serveis per processar i analitzar fluxos de dades en temps real amb consultes SQL o codi personalitzat. |
| **🧹 Preparació de Dades** | `Glue DataBrew` | `Dataprep` | Serveis visuals per netejar, normalitzar i preparar dades sense necessitat d'escriure codi. |
| **🔍 Anàlisi de Dades NoSQL** | `DocumentDB` (amb integració d'anàlisi) | `BigQuery` (amb Firestore) | Serveis per analitzar dades emmagatzemades en bases de dades NoSQL usant eines d'anàlisi estàndard. |

---

## 🤖 Machine Learning i Intel·ligència Artificial

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **🧠 Plataforma ML** | `SageMaker` | `Vertex AI` | Plataformes completes per construir, entrenar i desplegar models de machine learning a escala. |
| **🤖 AutoML** | `SageMaker Autopilot` | `AutoML` | Serveis que automatitzen el procés de construcció de models de machine learning sense necessitat d'experiència profunda en ML. |
| **👁️ Visió per Computadora** | `Rekognition` | `Vision AI` | Serveis d'anàlisi d'imatges i vídeos que poden detectar objectes, escenes, text i cares en contingut visual. |
| **💬 Processament de Llenguatge Natural** | `Comprehend` | `Natural Language AI` | Serveis de processament de llenguatge natural que poden analitzar text, extreure informació i entendre el sentiment. |
| **💭 Conversa i Chatbots** | `Lex` | `Dialogflow` | Serveis per construir interfícies conversacionals i chatbots intel·ligents amb processament de llenguatge natural. |
| **🌍 Traducció** | `Translate` | `Translation AI` | Serveis de traducció automàtica que poden traduir text entre múltiples idiomes amb alta precisió. |
| **🔊 Síntesi de Veu** | `Polly` | `Text-to-Speech` | Serveis que converteixen text en parla natural amb múltiples veus i idiomes disponibles. |
| **🎤 Reconeixement de Veu** | `Transcribe` | `Speech-to-Text` | Serveis que converteixen àudio en text transcrit amb suport per a múltiples idiomes i accents. |
| **⭐ Recomanacions** | `Personalize` | `Recommendations AI` | Serveis que utilitzen machine learning per proporcionar recomanacions personalitzades als usuaris. |
| **⚠️ Detecció d'Anomalies** | `Lookout for Metrics` | `Anomaly Detection` | Serveis que utilitzen machine learning per detectar anomalies en mètriques i dades de sèries temporals. |
| **📈 Forecasting** | `Forecast` | - | Servei de pronòstic de sèries temporals que utilitza machine learning per predir tendències futures (només AWS). |
| **📄 Textract** | `Textract` | `Document AI` | Serveis que extreuen text i dades estructurades de documents escanejats usant OCR i machine learning. |
| **🧬 Deep Learning Containers** | `Deep Learning Containers` | `Deep Learning VM` | Imatges preconfigurades amb frameworks de deep learning per entrenar models de forma ràpida i eficient. |
| **🔄 ML Ops** | `SageMaker MLOps` | `Vertex AI Pipelines` | Eines i serveis per gestionar el cicle de vida complet de models de machine learning en producció. |
| **📦 Feature Store** | `SageMaker Feature Store` | `Vertex AI Feature Store` | Magatzems centralitzats per emmagatzemar, compartir i gestionar característiques (features) de machine learning. |

---

## 📡 Internet de les Coses (IoT)

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **📡 Plataforma IoT** | `IoT Core` | `Pub/Sub` | Plataformes per connectar, gestionar i comunicar-se amb dispositius IoT de forma segura i escalable. Nota: Cloud IoT Core va ser deprecat a l'agost de 2023; GCP recomana usar Pub/Sub directament. |
| **📊 Anàlisi IoT** | `IoT Analytics` | - | Servei per analitzar dades de dispositius IoT i obtenir insights (només AWS). |
| **🌐 Edge Computing** | `IoT Greengrass v2` | `Edge TPU` | Serveis que permeten executar computació i anàlisi en dispositius edge a prop d'on es generen les dades. Nota: AWS IoT Greengrass v1 està en procés de suspensió; es recomana usar v2. |
| **📱 Gestió de Dispositius** | `IoT Device Management` | `Pub/Sub` + `Cloud Functions` | Serveis per registrar, organitzar i gestionar grans flotes de dispositius IoT de forma centralitzada. |
| **📈 Telemetria** | `IoT SiteWise` | - | Servei per recopilar, organitzar i analitzar dades d'equips industrials (només AWS). |
| **⚡ Esdeveniments IoT** | `IoT Events` | - | Servei per detectar i respondre a esdeveniments de dispositius IoT en temps real (només AWS). |

---

## ⚙️ DevOps i CI/CD

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **🔄 CI/CD** | `CodePipeline` | `Cloud Build` | Serveis d'integració i desplegament continu que automatitzen el procés de construcció, prova i desplegament d'aplicacions. |
| **🔨 Build** | `CodeBuild` | `Cloud Build` | Serveis per compilar codi font, executar tests i crear artefactes llestos per a producció. |
| **🚀 Deploy** | `CodeDeploy` | `Cloud Deploy` | Serveis per automatitzar el desplegament d'aplicacions en instàncies EC2, contenidors o funcions serverless. |
| **📦 Repositori de Codi** | `CodeCommit` | `Cloud Source Repositories` | Repositoris de codi font gestionats basats en Git per emmagatzemar i versionar codi de forma segura. |
| **🐳 Container Registry** | `ECR` (Elastic Container Registry) | `Container Registry` / `Artifact Registry` | Registres privats per emmagatzemar i gestionar imatges de contenidors Docker de forma segura i escalable. |
| **⚙️ Gestió de Configuració** | `Systems Manager` | `Cloud Deployment Manager` | Serveis per gestionar i automatitzar la configuració de recursos i aplicacions al núvol. |
| **🏗️ Orquestració d'Infraestructura** | `CloudFormation` | `Deployment Manager` / `Terraform` | Serveis d'infraestructura com a codi per definir, provisionar i gestionar recursos de forma declarativa. |
| **🔧 Gestió de Pegats** | `Systems Manager Patch Manager` | `OS Config` | Serveis per automatitzar l'aplicació de pegats i actualitzacions en instàncies i sistemes operatius. |
| **📝 Gestió de Paràmetres** | `Systems Manager Parameter Store` | `Secret Manager` | Serveis per emmagatzemar i gestionar paràmetres de configuració i secrets de forma centralitzada. |

---

## 📈 Monitorització i Observabilitat

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **📊 Monitorització** | `CloudWatch` | `Cloud Monitoring` | Serveis de monitorització i observabilitat que recopilen mètriques, logs i esdeveniments per ajudar a mantenir la salut i el rendiment de les aplicacions. |
| **📝 Logging** | `CloudWatch Logs` | `Cloud Logging` | Serveis per recopilar, emmagatzemar i analitzar logs d'aplicacions i serveis per a troubleshooting i auditoria. |
| **🔍 Tracing** | `X-Ray` | `Cloud Trace` | Serveis de seguiment distribuït per analitzar i depurar aplicacions distribuïdes i microserveis. |
| **📊 Dashboards** | `CloudWatch Dashboards` | `Cloud Monitoring Dashboards` | Serveis per crear dashboards personalitzats que visualitzen mètriques i logs d'aplicacions i serveis. |
| **🚨 Alertes** | `CloudWatch Alarms` | `Cloud Monitoring Alerts` | Serveis per configurar alertes basades en mètriques i notificacions quan s'assoleixen llindars definits. |
| **🤖 Synthetic Monitoring** | `Synthetics` | `Cloud Monitoring Uptime Checks` | Serveis per monitoritzar la disponibilitat i rendiment d'aplicacions mitjançant proves sintètiques automatitzades. |
| **🗺️ Service Map** | `X-Ray Service Map` | `Cloud Trace` | Visualitzacions de mapes de serveis que mostren les relacions i dependències entre components d'aplicacions. |
| **⚡ APM** | `X-Ray` | `Cloud Trace` / `APM` | Serveis d'Application Performance Monitoring per analitzar el rendiment d'aplicacions en temps real. |

---

## 💬 Missatgeria i Cues

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **📬 Cues de Missatges** | `SQS` (Simple Queue Service) | `Cloud Tasks` / `Cloud Pub/Sub` | Serveis de missatgeria que permeten desacoblar components d'aplicacions mitjançant cues de missatges. |
| **📢 Pub/Sub** | `SNS` (Simple Notification Service) | `Cloud Pub/Sub` | Serveis de publicació/subscripció per enviar missatges a múltiples subscriptors de forma desacoblada. |
| **🚌 Event Bus** | `EventBridge` | `Eventarc` | Serveis de bus d'esdeveniments per connectar aplicacions usant esdeveniments de forma desacoblada i escalable. |
| **🔍 Filtrat de Missatges** | `SQS` / `SNS` | `Cloud Pub/Sub` | Serveis que permeten filtrar i encaminar missatges basant-se en atributs i contingut. |

---

## 📱 Aplicacions i Serveis Mòbils

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **📱 Backend Mòbil** | `Amplify` | `Firebase` | Plataformes completes per desenvolupar i desplegar aplicacions mòbils i web amb backend gestionat. |
| **🔐 Autenticació Mòbil** | `Cognito` | `Firebase Authentication` | Serveis d'autenticació i autorització per a aplicacions mòbils i web amb suport per a múltiples proveïdors d'identitat. |
| **🔔 Notificacions Push** | `SNS` | `Firebase Cloud Messaging` | Serveis per enviar notificacions push a dispositius mòbils de forma escalable i fiable. |
| **💾 Emmagatzematge Mòbil** | `Amplify Storage` | `Firebase Storage` | Serveis d'emmagatzematge per a aplicacions mòbils amb sincronització automàtica i accés offline. |
| **📊 Analytics Mòbil** | `Pinpoint` | `Firebase Analytics` | Serveis d'anàlisi per a aplicacions mòbils que proporcionen insights sobre el comportament dels usuaris. |

---

## 🎬 Contingut i Media

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **🎥 Streaming de Vídeo** | `MediaLive` / `MediaPackage` | - | Serveis per processar, empaquetar i distribuir contingut de vídeo en streaming (només AWS). |
| **🎞️ Transcodificació de Vídeo** | `Elemental MediaConvert` | - | Servei per convertir fitxers de vídeo entre diferents formats i resolucions (només AWS). |
| **💿 Emmagatzematge de Vídeo** | `MediaStore` | - | Emmagatzematge optimitzat per a contingut de vídeo amb baixa latència (només AWS). |
| **👁️ Anàlisi de Vídeo** | `Rekognition Video` | `Video Intelligence API` | Serveis d'anàlisi de vídeo que poden detectar objectes, escenes, text i activitat en vídeos. |
| **📺 Streaming en Directe** | `IVS` (Interactive Video Service) | - | Servei per streaming de vídeo interactiu de baixa latència (només AWS). |

---

## ⛓️ Blockchain

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **⛓️ Blockchain Gestionat** | `Managed Blockchain` | - | Servei per crear i gestionar xarxes blockchain usant Hyperledger Fabric o Ethereum (només AWS). |
| **📒 Quantum Ledger Database** | `QLDB` (Quantum Ledger Database) | - | Base de dades de llibre major immutable i verificable criptogràficament (només AWS). |

---

## 💰 Serveis Financers

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **💳 Pagaments** | - | `Payment Gateway API` | Servei per processar pagaments en aplicacions (només GCP). |
| **🧾 Facturació** | `Billing and Cost Management` | `Cloud Billing` | Serveis per gestionar facturació, costos i pressupostos de recursos al núvol. |
| **💵 Optimització de Costos** | `Cost Explorer` | `Recommender` | Serveis per analitzar i optimitzar costos d'infraestructura al núvol. |

---

## 🔧 Serveis Addicionals

| Servei | AWS | GCP | Descripció |
|--------|-----|-----|------------|
| **🔍 Cerca** | `CloudSearch` / `OpenSearch` | - | Serveis de cerca gestionats per afegir capacitats de cerca a aplicacions (només AWS). |
| **📧 Email** | `SES` (Simple Email Service) | `SendGrid` (partner) | Serveis per enviar emails transaccionals i de màrqueting de forma fiable i escalable. |
| **🔄 Workflow** | `Step Functions` | `Workflows` | Serveis per orquestrar components d'aplicacions distribuïts mitjançant fluxos de treball visuals o basats en codi. |
| **🔗 App Integration** | `AppSync` | - | Servei per crear APIs GraphQL gestionades amb sincronització de dades en temps real (només AWS). |
| **🎮 Game Tech** | `GameLift` | - | Servei per desplegar, operar i escalar servidors de jocs multijugador (només AWS). |
| **🤖 Robòtica** | `RoboMaker` | - | Servei per desenvolupar, provar i desplegar aplicacions robòtiques (només AWS). |
| **🛰️ Ground Station** | `Ground Station` | - | Servei per controlar satèl·lits i processar dades satel·litàries (només AWS). |
| **🚚 Migration Hub** | `Migration Hub` | - | Servei centralitzat per rastrejar el progrés de migracions d'aplicacions a AWS (només AWS). Nota: En manteniment des de novembre 2025. |
| **🔍 Application Discovery** | `Application Discovery Service` | - | Servei per descobrir i mapejar aplicacions locals abans de migrar al núvol (només AWS). Nota: En manteniment des de novembre 2025. |
| **🖥️ Mainframe Modernization** | `Mainframe Modernization` | - | Servei per modernitzar i migrar aplicacions de mainframe al núvol (només AWS). Nota: En manteniment des de novembre 2025. |
| **🔌 Cloud Endpoints** | - | `Cloud Endpoints` | Servei per desenvolupar, desplegar i gestionar APIs (només GCP). |
| **⏰ Cloud Scheduler** | `EventBridge Scheduler` | `Cloud Scheduler` | Serveis per programar treballs i tasques recurrents de forma fiable. |
| **📋 Cloud Tasks** | - | `Cloud Tasks` | Servei per gestionar tasques asíncrones distribuïdes (només GCP). |
| **🌪️ Cloud Composer** | - | `Cloud Composer` | Servei gestionat d'Apache Airflow per orquestrar workflows de dades (només GCP). |
| **🔀 Cloud Data Fusion** | - | `Cloud Data Fusion` | Servei visual per construir i gestionar pipelines de dades ETL/ELT (només GCP). |
| **🌊 Cloud Datastream** | `DMS` | `Datastream` | Serveis per replicar dades en temps real des de bases de dades relacionals. |
| **🌍 Cloud Spanner** | - | `Cloud Spanner` | Base de dades relacional globalment distribuïda amb consistència transaccional forta (només GCP). |
| **⚡ Cloud Memorystore** | - | `Memorystore` | Servei de memòria cau en memòria gestionat (només GCP, ja inclòs a secció de bases de dades). |
| **📁 Cloud Filestore** | - | `Filestore` | Sistema de fitxers compartit gestionat (només GCP, ja inclòs a secció d'emmagatzematge). |
| **☸️ Anthos** | - | `Anthos` | Plataforma per gestionar aplicacions en múltiples núvols i entorns (només GCP). |
| **🚀 Cloud Run** | - | `Cloud Run` | Plataforma serverless per executar contenidors (només GCP, ja inclòs a contenidors). |
| **🌱 App Engine** | - | `App Engine` | Plataforma com a servei per a aplicacions web (només GCP, ja inclòs a computació). |
| **⚡ Cloud Functions** | - | `Cloud Functions` | Funcions serverless (només GCP, ja inclòs a computació). |
| **🔨 Cloud Build** | - | `Cloud Build` | Servei de CI/CD (només GCP, ja inclòs a DevOps). |
| **🚀 Cloud Deploy** | - | `Cloud Deploy` | Servei de desplegament continu (només GCP, ja inclòs a DevOps). |
| **📦 Cloud Source Repositories** | - | `Cloud Source Repositories` | Repositoris de codi Git (només GCP, ja inclòs a DevOps). |
| **📦 Artifact Registry** | - | `Artifact Registry` | Registre d'artefactes (només GCP, ja inclòs a DevOps). |
| **📝 Cloud Logging** | - | `Cloud Logging` | Servei de logging (només GCP, ja inclòs a monitorització). |
| **📊 Cloud Monitoring** | - | `Cloud Monitoring` | Servei de monitorització (només GCP, ja inclòs a monitorització). |
| **🔍 Cloud Trace** | - | `Cloud Trace` | Servei de tracing (només GCP, ja inclòs a monitorització). |
| **📈 Cloud Profiler** | - | `Cloud Profiler` | Servei per analitzar el rendiment d'aplicacions en producció (només GCP). |
| **🐛 Cloud Debugger** | - | `Cloud Debugger` | Servei per depurar aplicacions en producció sense afectar el rendiment (només GCP). |
| **❌ Cloud Error Reporting** | - | `Error Reporting` | Servei per rastrejar i analitzar errors en aplicacions (només GCP). |
| **📋 Cloud Asset Inventory** | - | `Cloud Asset Inventory` | Servei per descobrir, monitoritzar i analitzar tots els recursos a GCP (només GCP). |
| **🗂️ Cloud Resource Manager** | - | `Cloud Resource Manager` | Servei per organitzar recursos en projectes, carpetes i organitzacions (només GCP). |
| **💳 Cloud Billing API** | - | `Cloud Billing API` | API per gestionar facturació i costos programàticament (només GCP). |
| **💡 Cloud Recommender** | - | `Recommender` | Servei que proporciona recomanacions per optimitzar costos, seguretat i rendiment (només GCP). |
| **🛠️ Cloud Operations Suite** | - | `Cloud Operations` (formerly Stackdriver) | Suite completa d'eines de monitorització, logging, tracing i debugging (només GCP). |

---

## 📝 Notes Finals

**Cloud Rosetta Stone** és una guia de referència ràpida i exhaustiva que cobreix la majoria dels serveis principals disponibles a AWS i GCP. Tots dos proveïdors ofereixen centenars de serveis addicionals amb característiques úniques que evolucionen constantment. Et recomanem consultar la documentació oficial de cada plataforma per obtenir informació detallada sobre funcionalitats específiques, preus i millors pràctiques.

Tens suggeriments per millorar aquesta comparació o vols afegir més serveis? Les contribucions són benvingudes! 🎉

---

<div align="center">

**Cloud Rosetta Stone** 🗿

**Última actualització: Desembre 2025** 📅

*Mantingut amb ❤️ per a la comunitat cloud*

</div>

