# HestIA

**Plataforma de governança e uso responsável de inteligência artificial nas empresas.**

O HestIA reúne políticas internas, registros de uso de IA e indicadores de maturidade em uma só aplicação. Colaboradores podem consultar orientações e registrar como usam ferramentas de IA. Gestores acompanham o uso e a conformidade em seus departamentos. Administradores gerenciam as políticas, os acessos e os conteúdos da empresa.

O projeto foi desenvolvido no **Projeto Integrado IV da ESPM**, no curso de **Ciência de Dados e Negócios (Sistemas de Informação)**.

## Funcionalidades

| Área | O que o HestIA oferece |
| --- | --- |
| Governança | Cadastro de empresas, departamentos e usuários, gestão das ferramentas de IA, versionamento de políticas e registro de ciência pelos colaboradores. |
| Uso e conformidade | Registro de usos de IA, avaliação conforme critérios da política, tratamento de não conformidades e trilha de auditoria. |
| Indicadores e relatórios | Painéis de uso e maturidade de IA, acompanhamento por departamento e exportação em CSV dos relatórios de uso e de maturidade. |
| Assistente com RAG | Busca semântica em fontes autorizadas pela empresa para apoiar a consulta de orientações internas, com controle de acesso por perfil. |
| Capacitação | Trilhas de aprendizagem, microtreinamentos, avaliações e acompanhamento de progresso com missões e XP. |
| Alertas | Serviço dedicado para classificar ocorrências e apoiar o acompanhamento de indicadores. |

## Arquitetura

```mermaid
flowchart LR
    Pessoa["Navegador"] --> Web["Interface web · Express e EJS"]
    Web --> API["API REST · Spring Boot"]
    API --> Banco[("PostgreSQL · pgvector")]
    API --> Alertas["Serviço de alertas · Node.js"]
    API --> OpenAI["OpenAI · RAG"]
```

| Caminho | Tecnologia e responsabilidade |
| --- | --- |
| [`src/`](src/) | Java 21, Spring Boot, Spring Data JPA e Flyway. API, regras de negócio e migrações do banco. |
| [`Front-End/`](Front-End/hestia-prototipo-sprint1-atualizado/) | Node.js 22, Express, EJS e Axios. Interface web, sessões e comunicação com a API. |
| [`alert-service/`](alert-service/) | Serviço de alertas em Node.js. |
| [`model/optimization/`](model/optimization/) | Modelo de otimização em Python, com cenários e testes próprios. |
| [`docs/`](docs/) | Documentação de arquitetura, entregas e guias de demonstração. |

## Executar localmente

**Pré-requisitos** — Git e Docker com Compose. No Windows, inicie o Docker Desktop antes de executar os comandos no PowerShell.

```bash
git clone https://github.com/tec-ricardo/HestIA.git
cd HestIA
docker compose up -d --build
docker compose ps
```

O Compose de desenvolvimento inicia o PostgreSQL, a API, a interface web e o serviço de alertas. A API é iniciada com o perfil `demo`, que prepara dados fictícios. Assim que os serviços estiverem prontos, use uma das contas descritas no [guia de demonstração](docs/demo/DEMO-SPRINT-3.md).

| Serviço | Endereço local |
| --- | --- |
| Aplicação web | <http://localhost:3000/acesso> |
| API interativa (Swagger UI) | <http://localhost:8080/swagger-ui/index.html> |
| Saúde da API | <http://localhost:8080/actuator/health> |
| Saúde do serviço de alertas | <http://localhost:3001/health> |

Se a porta `5432` estiver ocupada, defina `POSTGRES_PORT=5433` em um arquivo `.env` na raiz. A API no Compose continua acessando o banco pela porta interna `5432`.

### Habilitar o assistente de IA

Para usar a busca semântica e a geração de respostas, configure `OPENAI_API_KEY` no ambiente ou no arquivo `.env` local. Use [`.env.example`](.env.example) como referência e mantenha a chave fora do Git. Depois, recarregue a configuração do backend:

```bash
docker compose up -d backend
```

O perfil de demonstração prepara conteúdo de exemplo. Para consultar uma política no assistente, a fonte precisa estar publicada, autorizada e indexada no banco da instância. O [guia de RAG](docs/scrum/RAG-PREPARAR-OUTRO-PC.md) mostra como preparar e verificar a política de demonstração.

### Executar componentes separadamente

Para desenvolver com o backend e a interface fora dos contêineres, instale **Java 21** e **Node.js 22**. Na raiz, inicie as dependências:

```bash
docker compose up -d postgres alert-service
```

Inicie a API com o perfil de demonstração:

- **Windows (PowerShell)** — `.\mvnw.cmd spring-boot:run '-Dspring-boot.run.profiles=demo'`
- **Linux ou macOS** — `./mvnw spring-boot:run -Dspring-boot.run.profiles=demo`

Em outro terminal, na raiz do projeto, inicie a interface:

```bash
cd Front-End/hestia-prototipo-sprint1-atualizado
npm ci
npm start
```

Nesse modo, o processo Java lê as variáveis do ambiente do terminal. Se você alterou a porta do banco, ajuste também `DB_URL` nesse ambiente.

## Testes

| Componente | Diretório | Comando |
| --- | --- | --- |
| Backend | Raiz | `.\mvnw.cmd test` no Windows ou `./mvnw test` no Linux e macOS |
| Interface web | `Front-End/hestia-prototipo-sprint1-atualizado/` | `npm ci` e `npm test` |
| Alertas | `alert-service/` | `npm ci` e `npm test` |
| Otimização | `model/optimization/` | `python -m unittest -v` |

A [CI do GitHub Actions](.github/workflows/ci.yml) executa essas suítes e disponibiliza um PostgreSQL com pgvector para os testes de integração do backend.

## Documentação e contribuição

- [Arquitetura e publicação](docs/arquitetura/release-sprint4.md) — componentes, contratos e configuração do ambiente de publicação.
- [Modelo de otimização](docs/optimization/SCRUM-136-modelo-consolidado.md) — formulação e cenários.
- [Prática A1 · US02](docs/a1/US02-BDD-ATDD.md) — critérios e testes para cadastro de departamentos.
- [Como contribuir](CONTRIBUTING.md) — branches, commits, pull requests e fluxo de revisão.

## Licença

O código é disponibilizado sob a [licença MIT](LICENSE).
