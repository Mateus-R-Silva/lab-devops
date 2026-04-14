# Infraestrutura Jenkins 

Este repositório contém as configurações necessárias para provisionar uma infraestrutura base do Jenkins utilizando Docker Compose. O setup inclui um container do Jenkins na versão Long Term Support (LTS), configurado para persistência de dados e com permissões para execução de containers Docker (Docker in Docker - DinD).

##  Como executar

### Pré-requisitos

*   **Docker:** Certifique-se de que o Docker Engine está instalado e em execução na sua máquina host.
*   **Docker Compose:** O Docker Compose também deve estar instalado (geralmente já vem integrado nas versões mais recentes do Docker Desktop).

### Passos para iniciar

1.  **Clone o repositório** (se aplicável, ou apenas acesse o diretório onde o `docker-compose.yml` está).
2.  **Inicie os containers:**
    Abra um terminal no diretório do projeto (`infra-jenkins`) e execute o seguinte comando:
    ```bash
    docker-compose up -d
    ```
    *(O parâmetro `-d` executa os containers em segundo plano - detached mode).*

3.  **Acesse o Jenkins:**
    Abra o seu navegador web e acesse:
    [http://localhost:8080](http://localhost:8080)

###  Primeira senha de administrador (Initial Admin Password)

Na primeira vez que o Jenkins for iniciado, ele solicitará uma senha de administrador. Para obter esta senha, você pode ler os logs do container do Jenkins:

```bash
docker logs jenkins-master
```
Procure por um bloco de texto semelhante a este nos logs:
```
*************************************************************
*************************************************************
*************************************************************

Jenkins initial setup is required. An admin user has been created and a password generated.
Please use the following password to proceed to installation:

[SENHA_AQUI]

This may also be found at: /var/jenkins_home/secrets/initialAdminPassword

*************************************************************
*************************************************************
*************************************************************
```
Copie a `[SENHA_AQUI]` e cole na tela inicial do Jenkins no navegador.

##  Estrutura e Configurações

*   `docker-compose.yml`: Arquivo principal que define o serviço do Jenkins. Ele inclui comentários detalhados linha a linha explicando cada configuração.
*   `jenkins_data/`: Diretório que será criado automaticamente na máquina host na primeira execução para garantir a **persistência dos dados** (configurações, plugins, jobs, histórico, etc.).

### Principais configurações adotadas no Docker Compose:

*   **Imagem LTS:** Uso da imagem oficial `jenkins/jenkins:lts` para maior estabilidade.
*   **Acesso Root & Privileged:** O container roda como usuário `root` e no modo `privileged: true`. Além disso, o socket do Docker host (`/var/run/docker.sock`) é mapeado para dentro do container. **Isso é feito para permitir que o Jenkins execute pipelines que criam e interagem com outros containers Docker (Docker in Docker).**
*   **Portas:** A porta `8080` é utilizada para a interface gráfica da web, e a porta `50000` é utilizada para a comunicação interna de agentes/nodes do Jenkins.
*   **Restart Unless-Stopped:** O container foi configurado para iniciar automaticamente se o serviço Docker for reiniciado ou caso ocorra alguma falha, a menos que você pare o container manualmente (`docker-compose stop`).
