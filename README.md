UrbanConnect

API REST para gerenciamento de linhas de transporte público,
desenvolvida como MVP de um sistema de mobilidade urbana. A aplicação
utiliza Java, Spring Boot, PostgreSQL e autenticação stateless com JWT.
Escopo desta versão: cadastro, consulta, atualização e exclusão de
linhas de transporte, além de autenticação por usuário de
demonstração. Funcionalidades como gerenciamento de usuários
persistidos, veículos, itinerários, pontos de parada, horários,
viagens e integração com mapas não fazem parte da implementação atual.

Sumário
- Visão geral
- Tecnologias
- Arquitetura
- Funcionalidades
- Pré-requisitos
- Configuração do banco de dados
- Configuração da aplicação
- Execução
- Documentação da API
- Endpoints
- Exemplos de requisição
- Tratamento de erros
- Testes
- Limitações e próximos passos
- Licença
Visão geral
O UrbanConnect é um MVP backend voltado ao gerenciamento de linhas de
transporte público. Seu objetivo nesta etapa é disponibilizar uma API
REST para operações básicas sobre linhas, com autenticação e separação
entre domínio, aplicação, infraestrutura e apresentação.
Escopo implementado
- Autenticação e emissão de token JWT para um usuário de demonstração.
- Operações CRUD de linhas de transporte.
- Consulta paginada.
- Validação de dados e regras de negócio.
- Tratamento centralizado de exceções.
Fora do escopo atual
- Cadastro e gerenciamento de usuários persistidos.
- Gerenciamento de veículos e empresas operadoras.
- Cadastro de itinerários, pontos de parada e horários.
- Planejamento e acompanhamento de viagens.
- Integração com mapas ou serviços de geolocalização.

O projeto adota uma organização inspirada na Arquitetura Hexagonal
(Ports and Adapters). A separação em camadas busca manter as regras de
negócio independentes dos detalhes de infraestrutura e dos mecanismos de
transporte HTTP.

Observação: os nomes infraestutura e secutiry foram mantidos
conforme aparecem na estrutura documentada do projeto. Recomenda-se
corrigir a grafia para infrastructure e security em uma
refatoração, atualizando também os pacotes e imports correspondentes.

Fluxo de uma requisição
Cliente HTTP
    |
    v
Presentation (Controller)
    |
    v
Application (Use Case)
    |
    v
Domain (Repository Port)
    ^
    |
Infrastructure (Persistence Adapter)
    |
    v
Spring Data JPA / Hibernate
    |
    v
PostgreSQL
O domínio define a porta de persistência, enquanto a infraestrutura
fornece sua implementação. Dessa forma, as regras de negócio não
precisam depender diretamente do Spring Data JPA.
Funcionalidades
Autenticação
- Login com usuário e senha de demonstração.
- Emissão de token JWT.
- Proteção dos endpoints de linhas por autenticação Bearer Token.
Gerenciamento de linhas
- Cadastro de linha com código, nome, origem e destino.
- Listagem paginada.
- Consulta por identificador UUID.
- Atualização de nome, origem, destino e situação (ativa/inativa).
- Exclusão de linha.
- Normalização do código para letras maiúsculas.
- Prevenção de códigos duplicados.
- Validação de campos obrigatórios e limites de tamanho.
Pré-requisitos
- JDK compatível com a versão efetiva de compilação configurada no
  projeto.
- PostgreSQL.
- Git, caso deseje clonar o repositório.
O repositório inclui mvnw e mvnw.cmd. Portanto, não é necessário
instalar o Maven globalmente.
Compatibilidade Java: há uma divergência no pom.xml: a
propriedade java.version está configurada como 25, enquanto o
maven-compiler-plugin utiliza release 21. Confira e alinhe essas
configurações antes de definir a versão do JDK necessária para o
build. Consulte também a seção Limitações e próximos
passos.

Configuração do banco de dados
A aplicação utiliza PostgreSQL por padrão e espera um banco chamado
urbanconnect.
1. Criar usuário e banco
Execute os comandos abaixo com um usuário administrador do PostgreSQL:
CREATE USER urbanconnect WITH PASSWORD 'urbanconnect';
CREATE DATABASE urbanconnect OWNER urbanconnect;
2. Criar a tabela
Atenção: embora o Flyway esteja configurado, o repositório fornecido
não contém scripts de migração em src/main/resources/db/migration.
Além disso, o Hibernate está configurado com ddl-auto: validate,
portanto a tabela precisa existir antes da inicialização da aplicação.

Para o mapeamento atualmente documentado de LinhaJpaEntity, crie a
tabela:
CREATE TABLE linhas (
    id UUID PRIMARY KEY,
    codigo VARCHAR(20) NOT NULL,
    nome VARCHAR(120) NOT NULL,
    origem VARCHAR(120) NOT NULL,
    destino VARCHAR(120) NOT NULL,
    ativa BOOLEAN NOT NULL,
    CONSTRAINT uk_linhas_codigo UNIQUE (codigo)
);
Configuração da aplicação
As configurações abaixo podem ser sobrescritas por variáveis de
ambiente:
  Variável                Valor padrão                                      Descrição
  DB_URL                jdbc:postgresql://localhost:5432/urbanconnect   URL JDBC do PostgreSQL

  DB_USERNAME           urbanconnect                                    Usuário do banco

  DB_PASSWORD           urbanconnect                                    Senha do banco

  SERVER_PORT           8080                                            Porta HTTP da aplicação

  JWT_SECRET            Chave de desenvolvimento definida no YAML         Segredo utilizado para
assinar tokens JWT

  JWT_EXPIRATION_MS     3600000                                         Validade do token em
milissegundos (1 hora)

  DEMO_USERNAME         admin                                           Usuário de demonstração
DEMO_PASSWORD         admin123                                        Senha de demonstração
Recomendações de segurança
- Defina um JWT_SECRET forte, exclusivo e armazenado em um
  gerenciador de segredos.
- Substitua as credenciais padrão do banco de dados.
- Não utilize as credenciais de demonstração em ambientes expostos.
- Não versione segredos ou senhas reais no repositório.
Os valores apresentados são destinados exclusivamente à execução local e
à demonstração.
Execução
1. Preparar o banco
Configure o PostgreSQL e crie o banco e a tabela conforme descrito em
Configuração do banco de dados.
2. Definir as variáveis de ambiente
Se necessário, configure as variáveis descritas na seção Configuração
da aplicação. Para execução local, os
valores padrão podem ser utilizados, desde que o banco esteja preparado.
3. Iniciar a aplicação
Linux/macOS
./mvnw spring-boot:run
Windows (PowerShell ou Prompt de Comando)
mvnw.cmd spring-boot:run
Após a inicialização, a API estará disponível em:
http://localhost:8080
Gerar o pacote
./mvnw clean package
Executar o JAR
java -jar target/urbanconnect-0.0.1-SNAPSHOT.jar
Documentação da API
Com a aplicação em execução, acesse:

  Recurso        Endereço
  Swagger UI     http://localhost:8080/swagger-ui.html
OpenAPI JSON   http://localhost:8080/v3/api-docs
Health check   http://localhost:8080/actuator/health

A documentação OpenAPI descreve o esquema de segurança Bearer JWT
utilizado pelos endpoints protegidos.
Endpoints
Autenticação
  Método            Endpoint               Acesso            Descrição
  POST            /api/v1/auth/login   Público           Autentica o
usuário e retorna
um token JWT
Linhas
Todos os endpoints desta seção exigem o cabeçalho:
Authorization: Bearer <token>
  Método     Endpoint                Descrição
  POST     /api/v1/linhas        Cadastra uma linha
GET      /api/v1/linhas        Lista linhas com paginação
GET      /api/v1/linhas/{id}   Consulta uma linha pelo UUID
PUT      /api/v1/linhas/{id}   Atualiza uma linha
DELETE   /api/v1/linhas/{id}   Exclui uma linha
Paginação
A listagem utiliza paginação do Spring Data. Os parâmetros usuais são:
- page: índice da página, iniciado em zero.
- size: quantidade de registros por página.
- sort: campo e direção da ordenação.
O tamanho padrão documentado é 20 registros, com ordenação por codigo.
Exemplos de requisição
Os exemplos utilizam curl. Substitua SEU_TOKEN e UUID_DA_LINHA
pelos valores retornados pela API.
1. Autenticar e obter o token
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'
A resposta contém accessToken, tokenType (com valor Bearer) e
expiresIn (validade em segundos). Utilize accessToken nas chamadas
protegidas.
2. Cadastrar uma linha
curl -X POST http://localhost:8080/api/v1/linhas \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "codigo": "C001",
    "nome": "Centro - Terminal",
    "origem": "Centro",
    "destino": "Terminal"
  }'
3. Listar linhas
curl -X GET "http://localhost:8080/api/v1/linhas?page=0&size=20&sort=codigo,asc" \
  -H "Authorization: Bearer SEU_TOKEN"
4. Consultar uma linha pelo ID
curl -X GET http://localhost:8080/api/v1/linhas/UUID_DA_LINHA \
  -H "Authorization: Bearer SEU_TOKEN"
5. Atualizar uma linha
curl -X PUT http://localhost:8080/api/v1/linhas/UUID_DA_LINHA \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "Centro - Terminal Rodoviário",
    "origem": "Centro",
    "destino": "Terminal Rodoviário",
    "ativa": true
  }'
6. Excluir uma linha
curl -X DELETE http://localhost:8080/api/v1/linhas/UUID_DA_LINHA \
  -H "Authorization: Bearer SEU_TOKEN"
Em caso de sucesso, a exclusão retorna HTTP 204 No Content.
Tratamento de erros
A API possui tratamento global para os principais cenários:
  Código HTTP                         Situação
  400 Bad Request                   Dados recebidos inválidos ou erro
de validação

  401 Unauthorized                  Token ausente, inválido ou
autenticação não fornecida

  404 Not Found                     Linha não encontrada

  409 Conflict                      Código duplicado ou conflito de
integridade
422 Unprocessable Entity          Violação de regra de negócio
As respostas de erro incluem data/hora, status, descrição, mensagem,
caminho da requisição e, quando aplicável, detalhes dos campos
inválidos.
Testes
Execute a suíte automatizada com:
./mvnw test
O projeto inclui dependências de teste do Spring Boot, Spring Security,
JUnit 5 e Testcontainers. A cobertura efetiva deve ser verificada e
ampliada para contemplar:
- Regras e modelos do domínio.
- Casos de uso da aplicação.
- Adaptador de persistência.
- Autenticação e validação do JWT.
- Endpoints REST e cenários de erro.
A presença de dependências de teste, por si só, não garante que todos
esses cenários estejam cobertos.
Limitações e próximos passos
Os itens abaixo são pontos identificados na documentação e na
configuração descrita do repositório. Devem ser verificados no código
antes de qualquer implantação.
1. Versionamento do banco: adicionar uma migração inicial, por
   exemplo V1__create_linhas.sql, para que a estrutura seja criada de
   forma reproduzível pelo Flyway.
2. Versão do Java: alinhar java.version e
   maven-compiler-plugin.release no pom.xml (atualmente 25 e 21,
   respectivamente).
3. Autenticação: substituir o usuário de demonstração em memória
   por um fluxo de usuários persistidos, caso isso faça parte do escopo
   futuro.
4. Segurança: remover credenciais e segredos padrão de ambientes
   não locais e utilizar variáveis de ambiente ou um gerenciador de
   segredos.
5. Testes automatizados: ampliar e documentar a cobertura de
   domínio, aplicação, infraestrutura, segurança e API.
6. Expansão funcional: avaliar a inclusão de veículos, itinerários,
   paradas, horários e viagens conforme a evolução do produto.
7. Organização dos pacotes: corrigir os nomes infraestutura e
   secutiry, se confirmados no código, para infrastructure e
   security.
Antes de considerar o MVP pronto para produção, valide o build, a
inicialização com um banco limpo, as migrações, a configuração de
segurança e a execução dos testes em um ambiente equivalente ao de
implantação.
