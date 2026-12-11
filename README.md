# Ecoleta (API em Quarkus)

API REST em Java com Quarkus do Ecoleta, sistema que ajuda a encontrar pontos de coleta de lixo reciclável e saber quais materiais cada um recebe.

## Sobre

A API guarda os pontos de coleta (endereço, coordenadas, telefones, dias e horários de funcionamento e materiais aceitos), os materiais recicláveis e os usuários, e mantém um chat entre o usuário e o ponto de coleta. A busca de pontos aceita texto, filtro por material e ordenação por distância a partir da latitude e longitude do usuário. O banco é PostgreSQL e já vem com pontos de coleta de Palmas (TO) em `import.sql`. É o back-end usado pelo app [ecoleta-mobile](https://github.com/rafaelsdiniz/ecoleta-mobile).

## Funcionalidades

- Cadastro de pontos de coleta com telefones, materiais aceitos, dias e horários de funcionamento e imagem
- Busca de pontos por nome ou endereço, por material e por distância (fórmula de Haversine no banco), com paginação
- Cadastro de materiais recicláveis com imagem
- Upload de imagem de ponto de coleta e de material (multipart)
- Usuários com perfis `USUARIO`, `PONTO_COLETA` e `ADM`; login por e-mail e senha (senha guardada com SHA-256)
- Chat entre usuário e ponto de coleta, com mensagens e listagem de conversas por usuário
- Documentação OpenAPI com Swagger UI
- CORS liberado e porta configurável pela variável `PORT`

## Endpoints principais

| Método | Rota | O que faz |
| --- | --- | --- |
| GET | `/pontos-coleta` | Lista pontos; aceita `term`, `materialId`, `latitude`, `longitude`, `pageNumber` e `pageSize` |
| GET | `/pontos-coleta/{id}` | Detalhe de um ponto de coleta |
| POST | `/pontos-coleta` | Cria um ponto de coleta |
| PUT | `/pontos-coleta/{id}` | Atualiza um ponto de coleta |
| PATCH | `/pontos-coleta/{id}/image/upload` | Envia a imagem do ponto |
| GET | `/materiais` | Lista materiais (paginado) |
| POST | `/materiais` | Cria um material |
| PATCH | `/materiais/{id}/image/upload` | Envia a imagem do material |
| POST | `/usuarios` | Cadastra usuário |
| POST | `/usuarios/login` | Login por e-mail e senha |
| POST | `/chats` | Abre um chat entre usuário e ponto de coleta |
| GET | `/chats/usuario/{usuarioId}` | Conversas do usuário |
| GET | `/chats/todos` | Todas as conversas |
| POST | `/chats/{chatId}/mensagens` | Envia mensagem |
| GET | `/chats/{chatId}/mensagens` | Lista as mensagens do chat |

A especificação completa fica em `/openapi` e o Swagger UI em `/swagger-ui`.

## Tecnologias

- Java 17
- Quarkus 3.15 (Quarkus REST com Jackson, Hibernate ORM com Panache, Hibernate Validator, SmallRye OpenAPI)
- PostgreSQL
- Maven (wrapper incluso)
- Docker (build em duas etapas com Maven e Eclipse Temurin 17)

## Como rodar

Pré-requisitos: JDK 17 e um PostgreSQL. Para subir um banco local com Docker:

```bash
docker run -d --name ecoleta-db -p 5432:5432 \
  -e POSTGRES_DB=ecoleta -e POSTGRES_PASSWORD=<senha> postgres
```

Defina as variáveis de ambiente e rode em modo de desenvolvimento:

```bash
export DB_URL=jdbc:postgresql://localhost:5432/ecoleta
export DB_USER=postgres
export DB_PASSWORD=<senha>
./mvnw quarkus:dev
```

A API sobe em `http://localhost:8080`. As tabelas são criadas pelo Hibernate.

Com Docker:

```bash
docker build -t ecoleta-quarkus .
docker run -p 8080:8080 -e DB_URL=... -e DB_USER=... -e DB_PASSWORD=... ecoleta-quarkus
```

## Variáveis de ambiente

| Variável | Para que serve |
| --- | --- |
| `DB_URL` | URL JDBC do PostgreSQL (`jdbc:postgresql://...`) |
| `DB_USER` | Usuário do banco |
| `DB_PASSWORD` | Senha do banco |
| `PORT` | Porta HTTP (padrão 8080) |

## Estrutura

```
ecoleta-quarkus/
├── Dockerfile
├── pom.xml
└── src/main/
    ├── java/unitins/ecoleta/
    │   ├── dto/          # Request e Response
    │   ├── model/        # PontoColeta, Material, Usuario, Chat, Mensagem, Telefone...
    │   ├── repository/   # inclui a busca por distância
    │   ├── resource/     # endpoints REST
    │   └── service/      # regras de negócio e imagens
    └── resources/
        ├── application.properties
        └── import.sql    # pontos de coleta de Palmas
```

## Projetos relacionados

- App mobile (Flutter): https://github.com/rafaelsdiniz/ecoleta-mobile

---

Desenvolvido por [Rafael Diniz](https://www.rafaeldiniz.dev).
