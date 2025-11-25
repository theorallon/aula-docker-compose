# Docker Compose PostgreSQL

Este projeto configura um ambiente de banco de dados PostgreSQL utilizando Docker Compose.

## Descrição

O arquivo `docker-compose.yml` define um serviço PostgreSQL pronto para uso, com persistência de dados configurada.

## Pré-requisitos

Certifique-se de ter instalado em sua máquina:

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## Como Executar

1.  **Iniciar o serviço:**

    Abra o terminal na pasta do projeto e execute:

    ```bash
    docker-compose up -d
    ```

    Isso baixará a imagem do PostgreSQL (se não estiver presente) e iniciará o container em segundo plano.

2.  **Parar o serviço:**

    Para parar e remover os containers, execute:

    ```bash
    docker-compose down
    ```

## Configurações do Banco de Dados

As credenciais e configurações definidas no `docker-compose.yml` são:

*   **Host:** `localhost`
*   **Porta:** `5432`
*   **Usuário (`POSTGRES_USER`):** `admin`
*   **Senha (`POSTGRES_PASSWORD`):** `senha123`
*   **Banco de Dados (`POSTGRES_DB`):** `meu-banco`

## Estrutura de Arquivos

*   `docker-compose.yml`: Arquivo de orquestração dos containers.
*   `data/`: Diretório mapeado para persistência dos dados do PostgreSQL (criado automaticamente após a primeira execução).
