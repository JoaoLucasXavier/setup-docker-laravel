# Setup Docker para projetos Laravel

![PHP](https://img.shields.io/badge/PHP-7.4--FPM-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-8-FF2D20?logo=laravel&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-alpine-009639?logo=nginx&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.7-4479A1?logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Setup **Docker Compose** para rodar aplicações **Laravel** com **Nginx**, **PHP-FPM**, **MySQL**, **Redis** e um **worker de filas** dedicado. É só copiar os arquivos para um projeto Laravel existente para ter um ambiente completo e padronizado.

> **Origem:** este repositório é um fork do [setup-docker-laravel](https://github.com/especializati/setup-docker-laravel) da **EspecializaTi** (Carlos Ferreira). Uso o setup como referência nos meus estudos de ambientes Docker para Laravel. Esta documentação foi reescrita para explicar a arquitetura e detalhar a execução.

## Serviços

| Serviço  | Imagem                       | Porta no host | Função                                            |
| -------- | ---------------------------- | ------------- | ------------------------------------------------- |
| `app`    | `especializati/laravel-app`  | -             | PHP 7.4-FPM + Composer + extensão Redis           |
| `nginx`  | `nginx:alpine`               | `8989`        | Servidor web / proxy FastCGI para o PHP-FPM       |
| `mysql`  | `mysql:5.7.22`               | `3388`        | Banco de dados (dados persistidos em `.docker/`)  |
| `queue`  | `especializati/laravel-app`  | -             | Worker `php artisan queue:work` (filas no Redis)  |
| `redis`  | `redis:latest`               | -             | Cache, sessões e filas                            |

## Arquitetura

```
                 ┌──────────────────────────── rede "laravel" ────────────────────────────┐
 Navegador :8989 ┼─► nginx ──(FastCGI :9000)──► app (PHP-FPM) ──► mysql :3306             │
                 │                                  │                                     │
                 │                                  └──► redis ◄── queue (queue:work)     │
                 └────────────────────────────────────────────────────────────────────────┘
```

Destaques:

- **Worker de filas separado** do container web, reaproveitando a mesma imagem da aplicação.
- **Redis** como driver de cache, sessão e filas.
- **Usuário não-root** criado no build (`user`/`uid`), alinhado ao usuário do host para evitar problemas de permissão nos volumes.
- **Credenciais do banco lidas do `.env`** do Laravel pelo próprio Docker Compose.

## Estrutura

```
.
├── Dockerfile               # PHP 7.4-FPM, extensões, Composer e Redis
├── docker-compose.yml       # app, nginx, mysql, queue e redis
└── docker/nginx/laravel.conf
```

## Como executar

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) e Docker Compose
- Git

### 1. Clonar este setup e um projeto Laravel

```bash
git clone https://github.com/JoaoLucasXavier/setup-docker-laravel.git
git clone -b 8.x https://github.com/laravel/laravel.git app-laravel
```

> A imagem usa **PHP 7.4**, compatível com o **Laravel 8**. Para versões mais novas do Laravel, troque a imagem base do `Dockerfile` (por exemplo, `php:8.2-fpm`).

### 2. Copiar os arquivos do setup para o projeto

```bash
cp -rf setup-docker-laravel/{Dockerfile,docker-compose.yml,docker} app-laravel/
cd app-laravel/
```

### 3. Criar e configurar o `.env`

```bash
cp .env.example .env
```

```dotenv
APP_NAME=Laravel
APP_URL=http://localhost:8989

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel_user
DB_PASSWORD=secret

CACHE_DRIVER=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis

REDIS_HOST=redis
REDIS_PASSWORD=null
REDIS_PORT=6379
```

> Não use `root` em `DB_USERNAME`: a imagem do MySQL cria esse usuário a partir da variável e não aceita o nome `root`.

### 4. Buildar a imagem e subir os containers

O `Dockerfile` espera o nome e o UID do seu usuário para criar o usuário da aplicação:

```bash
docker compose build --build-arg user=$(whoami) --build-arg uid=$(id -u) app
docker compose up -d
```

### 5. Instalar as dependências e preparar a aplicação

```bash
docker compose exec app composer install
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate
```

### 6. Acessar

| Recurso   | URL / Acesso                                     |
| --------- | ------------------------------------------------ |
| Aplicação | http://localhost:8989                            |
| MySQL     | `localhost:3388` (credenciais definidas no `.env`) |

## Comandos úteis

```bash
docker compose exec app bash            # Terminal no container da aplicação
docker compose logs -f queue            # Logs do worker de filas
docker compose restart queue            # Reinicia o worker após mudanças no código
docker compose down                     # Para os containers
```

## Tecnologias

- Docker / Docker Compose
- PHP 7.4-FPM / Composer
- Laravel
- Nginx
- MySQL 5.7
- Redis

## Créditos

- Setup original: [EspecializaTi / setup-docker-laravel](https://github.com/especializati/setup-docker-laravel), por Carlos Ferreira.
- Fork e documentação: **João Lucas Xavier Gonçalves**, [LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)
