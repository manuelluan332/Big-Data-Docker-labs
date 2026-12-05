


#  dockerfile +  docker compose 


###  postgree compose na prática
```bash

docker network ls
docker network create minha-rede
docker network rm minha-rede
docker network prune # remover todas redes nao ultilizadas



# importante sempre que executar o docker compose o terminal esta na pasta do arquivo
cd 'D:\00. Cursos - Novos\13.Docker\Material Para Download\Project-002\build\postgres'
docker compose up -d
docker compose down
#docker compose up -d --force-recreate

ou 

docker compose -f "D:\00. Cursos - Novos\13.Docker\Material Para Download\Project-002\build\postgres\docker-compose.yml" up -d
 
docker compose -f "builds/postgres/docker-compose.yml" up -d

Server: localhost
Port: 5432
User: postgres ← (ou o que você definiu no compose)
Password: 123456 ← (ou o que você definiu no compose)
Database: dbaula  ←(← o que você definiu no compose ou postgres, se quiser o banco padrão)


```

```sql

CREATE TABLE produtos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    preco DECIMAL(10,2),
    estoque INT
);

INSERT INTO produtos (nome, preco, estoque)
VALUES
    ('Teclado Mecânico', 250.00, 20),
    ('Mouse Gamer', 150.00, 50),
    ('Monitor 24"', 899.90, 15);

;

select *  from produtos
```




## Projeto Spark
### Passo 1: Estrutura do projeto 
Project-002
├─ build                          # Infraestrutura Docker e configs do ambiente
│  ├─ airflow                     # Imagem e configurações do Airflow
│  │  └─ build                    # Build interno da imagem do Airflow
│  │     └─ config                # Configurações usadas dentro do Airflow
│  │        └─ spark              # Configs do Spark usadas pelo Airflow
│  │           └─ jars            # JARs extras usados no Spark dentro do Airflow
│  ├─ azurite-data                # Dados persistentes do Azurite (storage Azure local)
│  ├─ config                      # Configurações gerais do projeto
│  │  ├─ history                  # Configs do Spark History Server
│  │  │  ├─ conf                  # Arquivos de configuração do History Server
│  │  │  └─ scripts               # Scripts usados pelo History Server
│  │  └─ spark                    # Configurações globais do Spark
│  │     └─ jars                  # Dependências extras do Spark
│  ├─ logs                        # Logs de build ou da infraestrutura
│  ├─ metrics                     # Métricas do ambiente (infra ou pipelines)
│  └─ postgres                    # Configs específicas do container PostgreSQL
│
├─ jobs                           # Jobs Spark (ETL, ingestão, transformação)
│
├─ logs                           # Logs gerais gerados pelos serviços e pipelines
│
├─ metrics                        # Métricas de execução, performance, diagnóstico
│
├─ resources                      # Arquivos usados pelos containers durante a execução
│  ├─ 01.Teste Spark              # Testes de Spark (notebooks, scripts)
│  ├─ 01.Teste%20Spark            # Mesma pasta com encode (Windows) — Spark warehouse
│  ├─ 12.project_minio            # Scripts e testes relacionados ao MinIO
│  ├─ airflow                     # Arquivos usados pelo Airflow
│  │  ├─ dags                     # DAGs do Airflow
│  │  │  └─ __pycache__           # Cache Python das DAGs
│  │  ├─ logs                     # Logs de execução das DAGs
│  │  └─ plugins                  # Plugins extras do Airflow (operadores, hooks, etc.)
│  ├─ jars                        # JARs externos para Spark (conectores, drivers JDBC)
│  └─ .ipynb_checkpoints          # Checkpoints de notebooks Jupyter
│
└─ storage                        # Data Lake local (dados brutos/intermediários)
   └─ E-Commerce                  # Dataset específico de e-commerce
      └─ .ipynb_checkpoints       # Checkpoints de notebooks





### Passo 2: Criando dockerfile e docker-compose

Dockerfile.spark
Dockerfile.history
.env    > Obs colocar as pastas do seu computador 

criar docker-compose  MAPEANDO SUAS VARIAVEIS DE PASTAS DE VINCULOS COM SEU PC


```bash
cd ""

#conferircd /
dir
ls
# Get-ChildItem -Directory -Recurse | Select-Object FullName

```

```bash
#bild = construir imagens
docker build -f Dockerfile.spark -t eng-spark:3.5 .
docker build -f Dockerfile.history -t eng-spark-history-server:3.5 .

#Criar container personalizado usando imagens geradas no dockerfile

docker compose up -d
#docker compose down
#docker compose up -d --force-recreate


#Conferindo portas

http://localhost:9001/  # minio
http://localhost:8080/  # Spark Master
http://localhost:8081/  # Worker 01
http://localhost:8082/  # Worker 02
http://localhost:8083/  # Worker 03
http://localhost:18080/ # History Server

```


### Passo 3: Testando Spark


### Passo 4: Testar Minio:
```bash
# https://aws.amazon.com/pt/s3/

 
docker exec -it minio  bash

ls
# mc = minio client
mc alias list
mc alias set minio http://localhost:9000 admin admin123

mc alias rm minio # remover da lista 


mc ls minio
mc mb minio/teste7        # cria bucket
mc rb --force minio/teste7

mc mb minio/teste7        # cria bucket

mc mb minio/teste6/raw    # cria bucket/pasta
mc mb minio/teste6/raw/logistic  

mc mb minio/teste6/bronze 
mc mb minio/teste6/silver 
mc mb minio/teste6/gold   # cria bucket/pasta


mc ls minio
mc ls minio/teste6/

mc rb --force minio/project-002/
mc rb --force minio/teste6 # deleta bucket/pasta



#manter este
mc mb minio/project-002
#mc rb --force  minio/project-002/bronze/clientes se prescisar de apagar para teste

# spark-submit '/opt/spark/resources/12.project_minio/01.bronze_clientes.py'

```


```bash


```


### passo 5 bonus azure


```bash


```


#### Docker Hub


```bash
docker logout # sair da conta atual
docker login # con navegador
docker login -u infinitybd # com token 
# token inutilizado : dckr_pat_cjYt-j8kbexemplo


docker images
docker tag minio/minio:latest infinitybd/minio:latest # atribuindo um apelido a imagem local 

docker push infinitybd/minio:latest 

docker pull infinitybd/minio:latest # se tiver no privado , tem que fazer o Login com acesso


```


### VPS  (Virtual Private Server) Servidor Virtual Privado

ambientes virtuais isolados, oferecendo recursos dedicados (como RAM, CPU e armazenamento) e controle total (acesso root)


https://www.hostinger.com/br/servidor-vps
https://contabo.com/en/vps/
https://www.interserver.net/vps/
https://www.digitalocean.com/solutions/vps-hosting
https://www.digitalocean.com/pricing#compute




```bash

# imagem sql server 
docker pull mcr.microsoft.com/mssql/server:2022-latest

docker run -d --name sqlserver -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Sa@12347" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest


#postgreeSQL - 

Test-NetConnection 89.116.73.217 -Port 5432
# aparecer algo como TcpTestSucceeded       : False  a porta esta bloqueda 

sudo ufw allow 5432/tcp # Libere firewall rodar no servidor

```












