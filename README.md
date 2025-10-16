# EaDuck - Sistema de Educação a Distância

Este projeto é um sistema completo de educação a distância desenvolvido com Java Spring Boot no backend e Angular no frontend.

## 🏗️ Arquitetura

- **Backend**: Java Spring Boot com PostgreSQL
- **Frontend**: Angular com TypeScript
- **Banco de Dados**: PostgreSQL
- **Containerização**: Docker e Docker Compose

## 🚀 Como executar o projeto

### Pré-requisitos

- Docker Desktop instalado
- Git instalado

### Instalação e execução

1. **Clone o repositório**:
   ```bash
   git clone <endereço-do-repositório>
   cd <nome-do-repositório>
   ```

2. **Execute os containers**:
   ```bash
   docker compose up -d
   ```

3. **Acesse as aplicações**:
   - Frontend: http://localhost:4200
   - Backend API: http://localhost:8080
   - Banco PostgreSQL: localhost:5432

## 📁 Estrutura do Projeto

```
├── EaDuck/
│   ├── backend/          # API Java Spring Boot
│   │   ├── src/
│   │   ├── Dockerfile
│   │   └── pom.xml
│   └── frontend/         # Aplicação Angular
│       ├── src/
│       ├── Dockerfile
│       └── package.json
├── docker-compose.yml    # Configuração dos containers
└── README.md
```

## 🐳 Comandos Docker úteis

- **Ver logs dos containers**:
  ```bash
  docker compose logs -f
  ```

- **Parar os containers**:
  ```bash
  docker compose down
  ```

- **Rebuildar e subir**:
  ```bash
  docker compose up -d --build
  ```

- **Ver status dos containers**:
  ```bash
  docker compose ps
  ```

## 🔧 Configuração do Ambiente

### Variáveis de Ambiente

O projeto utiliza as seguintes variáveis de ambiente:

- `SPRING_DATASOURCE_URL`: URL de conexão com o PostgreSQL
- `SPRING_DATASOURCE_USERNAME`: Usuário do banco
- `SPRING_DATASOURCE_PASSWORD`: Senha do banco
- `POSTGRES_DB`: Nome do banco de dados
- `POSTGRES_USER`: Usuário do PostgreSQL
- `POSTGRES_PASSWORD`: Senha do PostgreSQL

## 📝 Funcionalidades

- Sistema de autenticação
- Gerenciamento de usuários
- Salas de aula virtuais
- Sistema de notificações
- Chat em tempo real
- Upload de arquivos
- Tema claro/escuro

## 🛠️ Desenvolvimento

Para desenvolvimento local, você pode:

1. Executar apenas o banco de dados:
   ```bash
   docker compose up postgres -d
   ```

2. Executar o backend e frontend localmente com suas IDEs favoritas.

## 📞 Suporte

Para dúvidas ou problemas, abra uma issue no repositório.

## 📄 Licença

Este projeto está sob a licença MIT.
