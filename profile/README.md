# SkaL4ble

Plataforma web para gestão de projetos e equipes, com cadastro e acompanhamento de funcionários e projetos, organização de tickets e tarefas, métricas e integração com GitHub e SonarQube.

O sistema é dividido em dois repositórios:

- **Front-end:** Next.js, React e TypeScript — [SkaL4ble/Front-end](https://github.com/SkaL4ble/Front-end)
- **Back-end:** API ASP.NET Core / C# — [SkaL4ble/Back-end](https://github.com/SkaL4ble/Back-end)

Este documento descreve os pré-requisitos, a configuração das credenciais e como executar os dois projetos localmente. URLs e permissões podem variar conforme as versões instaladas e o ambiente utilizado.

## Pré-requisitos

- Git
- Node.js e npm
- .NET SDK compatível com o projeto
- SQL Server local ou acessível pela rede
- SonarQube instalado e em execução
- `cloudflared` (Cloudflare Tunnel), para permitir que GitHub Actions acesse uma instância local do SonarQube
- OAuth App e Personal Access Token do GitHub, configurados conforme as instruções abaixo

## 1. Configurar SonarQube e Cloudflare Tunnel

### Instalar e iniciar o SonarQube

Instale o SonarQube seguindo a documentação oficial correspondente ao seu sistema operacional ou utilize uma instalação existente. Inicie o servidor e confirme que a interface web abre no navegador. A porta padrão costuma ser `9000`; ajuste os exemplos deste README caso sua instalação use outra porta.

O back-end precisa conseguir acessar o SonarQube. Além disso, se o GitHub Actions executar análise de código, o runner do GitHub também precisa alcançar o servidor.

### Expor uma instância local pelo Cloudflare Tunnel

Instale o `cloudflared` seguindo as instruções oficiais da Cloudflare. Para criar um túnel rápido para uma instância local na porta `9000`, execute:

```bash
cloudflared tunnel --url http://localhost:9000
```

O terminal exibirá uma URL pública HTTPS, normalmente no formato `https://....trycloudflare.com`. Essa URL será acessível externamente. Mantenha o processo do túnel rodando enquanto o SonarQube for usado por serviços externos.

Túneis rápidos são temporários e podem receber outra URL quando recriados. Quando isso ocorrer, atualize `SonarQube__UrlBase` no `.env` do back-end e o secret `SONAR_HOST_URL` do repositório analisado. Para uso persistente, configure um túnel nomeado e um hostname estável no Cloudflare.

> Um túnel público expõe o serviço à internet. Use um ambiente de desenvolvimento, evite dados sensíveis e não exponha serviços além do necessário.

### Gerar o token geral do SonarQube usado pelo back-end

Este é o token configurado no `.env` para o back-end consultar a instância SonarQube.

1. Entre no SonarQube com uma conta que tenha permissão para criar tokens.
2. Abra o menu do usuário e selecione **My Account** (ou **Minha conta**).
3. Acesse a aba **Security** (ou **Segurança**).
4. Em **Generate Tokens**, informe um nome identificável, por exemplo `skal4ble-backend`.
5. Se a versão do SonarQube oferecer tipos de token, escolha o tipo compatível com as chamadas de API realizadas pelo back-end e conceda somente as permissões necessárias. Se tiver dúvida sobre permissões, consulte o administrador da instância.
6. Gere o token e copie-o imediatamente. Não o publique nem o envie ao GitHub.
7. No `.env` do back-end, configure-o como `SonarQube__Token`, junto da URL da instância acessível pelo back-end:
   ```dotenv
   SonarQube__UrlBase="https://SUA-URL-DO-SONARQUBE"
   SonarQube__Token="SEU_TOKEN_GERAL_DO_SONARQUBE"
   ```

### Gerar token de análise para cada projeto

Este token é separado do token geral acima. Ele será usado pelo GitHub Actions para enviar a análise de um projeto ao SonarQube.

1. No SonarQube, abra o projeto que será analisado. Crie o projeto, se necessário, ou use o fluxo de configuração disponibilizado pelo SkaL4ble.
2. Gere um token de análise associado ao projeto, se essa opção estiver disponível na sua versão. Caso contrário, use um token de usuário com as permissões de análise necessárias.
3. Copie o valor assim que for exibido. O SonarQube pode não permitir vê-lo novamente.
4. No GitHub, abra o repositório que contém o código que será analisado e acesse **Settings → Secrets and variables → Actions**.
5. Clique em **New repository secret** e crie o secret:
   - **Name:** `SONAR_TOKEN`
   - **Secret:** o token de análise copiado do SonarQube
6. Crie um segundo secret:
   - **Name:** `SONAR_HOST_URL`
   - **Secret:** a URL pública do SonarQube, por exemplo `https://....trycloudflare.com`
7. Salve os secrets. Não insira tokens diretamente no workflow YAML.

## 2. Configurar credenciais do GitHub

O projeto necessita de duas configurações GitHub distintas: uma **OAuth App** para permitir login e um **Personal Access Token (PAT)** para consultas de linguagens dos repositórios. O OAuth Client ID e Client Secret não são o PAT.

### Criar a OAuth App para login

1. Entre na conta GitHub que administrará a aplicação.
2. Acesse **Settings → Developer settings → OAuth Apps**.
3. Clique em **New OAuth App**.
4. Informe um nome para a aplicação, por exemplo `SkaL4ble Local`.
5. Em **Homepage URL**, para desenvolvimento local, informe `http://localhost:3000`.
6. Em **Authorization callback URL**, informe a rota de callback usada pelo front-end:
   ```text
   http://localhost:3000/github/callback
   ```
   Se o front-end for executado em outro domínio ou porta, use a URL exata desse ambiente. A URL cadastrada no GitHub e o endereço enviado pelo sistema precisam corresponder.
7. Clique em **Register application**.
8. Copie o **Client ID** exibido na página.
9. Clique em **Generate a new client secret** e copie o **Client Secret**. Trate-o como senha: o GitHub não o disponibiliza para uso público e ele não deve ser colocado no front-end.
10. Configure os valores no `.env` do back-end:
    ```dotenv
    GitHub__ClientId="SEU_CLIENT_ID"
    GitHub__ClientSecret="SEU_CLIENT_SECRET"
    GitHub__RedirectUri="http://localhost:3000/github/callback"
    ```
11. Reinicie o back-end depois de editar o `.env`.

O login usa o fluxo OAuth: o usuário autoriza a aplicação e o back-end troca o código temporário recebido do GitHub. **Não gere um PAT para substituir o Client Secret.** Para cada ambiente (local, teste ou produção), revise as URLs de callback autorizadas.

### Gerar o PAT para consultar linguagens de repositórios

Esse token é usado pelo back-end para fazer chamadas autenticadas à API do GitHub e consultar linguagens. Mantenha-o separado das credenciais OAuth.

1. No GitHub, acesse **Settings → Developer settings → Personal access tokens**.
2. Escolha **Fine-grained tokens → Generate new token**. Se o acesso necessário não puder ser concedido com token fine-grained na sua configuração, use um token classic somente com os escopos indispensáveis.
3. Dê um nome que indique o uso, por exemplo `skal4ble-linguagens`.
4. Defina uma expiração. Prefira um prazo limitado e crie lembrete para renovar o token.
5. Em **Resource owner**, selecione a conta ou organização que possui os repositórios consultados.
6. Em **Repository access**, escolha apenas os repositórios necessários. Para repositórios públicos, dê somente as permissões de leitura necessárias para metadados e conteúdo. Para privados, conceda os acessos mínimos exigidos pelas consultas da aplicação.
7. Gere o token e copie-o imediatamente. Não o compartilhe nem o coloque no código-fonte.
8. No `.env` do back-end, configure:
   ```dotenv
   GitHub__Token="SEU_PAT_PARA_CONSULTA_DE_LINGUAGENS"
   GitHub__UserAgent="SkaL4ble-Backend/1.0"
   ```
9. Reinicie o back-end. Se o token expirar ou for revogado, gere outro e substitua o valor no `.env`.

O GitHub altera telas e permissões disponíveis ao longo do tempo. Conceda ao PAT somente leitura e os acessos efetivamente requeridos para os repositórios usados; não conceda permissões de escrita sem uma necessidade específica.

## 3. Preparar o SQL Server

Instale ou disponibilize uma instância do SQL Server e crie/defina a base de dados utilizada pela aplicação. A string de conexão precisa permitir ao back-end alcançar o servidor.

Confira o repositório do back-end para migrations e instruções de schema antes de criar ou atualizar tabelas. Não use dados reais nem uma base de produção durante os testes locais.

## 4. Configurar e executar o back-end

Clone o repositório e entre na pasta do projeto da API:

```bash
git clone https://github.com/SkaL4ble/Back-end.git
cd Back-end/API/API
```

Crie um arquivo `.env` nessa pasta, junto ao projeto da API, e substitua todos os valores de exemplo:

```dotenv
CONNECTION_STRING="Server=localhost;Database=SkaL4ble;Trusted_Connection=True;TrustServerCertificate=True;"

JWT_KEY="gere-uma-chave-segura-com-pelo-menos-32-bytes"
JWT_ISSUER="SkaL4ble"
JWT_AUDIENCE="SkaL4ble"

GitHub__ClientId="SEU_CLIENT_ID_DA_OAUTH_APP"
GitHub__ClientSecret="SEU_CLIENT_SECRET_DA_OAUTH_APP"
GitHub__RedirectUri="http://localhost:3000/github/callback"
GitHub__Token="SEU_PAT_PARA_CONSULTA_DE_LINGUAGENS"
GitHub__UserAgent="SkaL4ble-Backend/1.0"

SonarQube__UrlBase="https://SUA-URL-DO-SONARQUBE"
SonarQube__Token="SEU_TOKEN_GERAL_DO_SONARQUBE"
```

`JWT_KEY` deve ter pelo menos 32 bytes; gere uma chave aleatória e exclusiva para cada ambiente. Ajuste `CONNECTION_STRING` ao endereço, autenticação e nome do banco de dados locais. No .NET, `GitHub__ClientId` equivale à configuração `GitHub:ClientId`; o separador duplo `__` é a forma de representar seções de configuração em variáveis de ambiente.

Não faça commit do `.env`. Confirme que ele está ignorado pelo `.gitignore`; caso não esteja, adicione-o antes de enviar alterações ao Git. Em ambientes compartilhados, use um gerenciador seguro de secrets.

Execute a API:

```bash
dotnet restore
dotnet run
```

A configuração local do repositório prevê `http://localhost:5241` e/ou `https://localhost:7225`, dependendo do perfil escolhido. Confira as mensagens do `dotnet run` e o Swagger para confirmar o endereço efetivo.

## 5. Configurar e executar o front-end

Em outro terminal, clone o front-end:

```bash
git clone https://github.com/SkaL4ble/Front-end.git
cd Front-end/skal4ble
```

Crie `.env.local` na pasta do front-end:

```dotenv
NEXT_PUBLIC_API_URL="http://localhost:5241/"
```

A variável `NEXT_PUBLIC_API_URL` indica o endereço da API usada pelo front-end. Ajuste-a caso esteja usando outro perfil ou endereço. Instale dependências e inicie o servidor de desenvolvimento:

```bash
npm install
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000). Para testar login, confirme que a callback URL da OAuth App e `GitHub__RedirectUri` correspondem à rota `/github/callback` no endereço efetivo do front-end.

## 6. Configurar e executar análise do SonarQube pelo GitHub Actions

1. Inicie o SonarQube e, se estiver rodando localmente, inicie também o Cloudflare Tunnel.
2. Confirme que a URL do SonarQube está acessível externamente. Um runner do GitHub Actions não consegue acessar `localhost` da sua máquina.
3. Configure `SonarQube__UrlBase` e `SonarQube__Token` no `.env` do back-end e reinicie a API.
4. Cadastre/vincule o projeto no SonarQube e obtenha a chave de projeto correta.
5. No repositório GitHub que será analisado, cadastre os Actions secrets `SONAR_TOKEN` e `SONAR_HOST_URL` conforme explicado acima.
6. Use a configuração do SkaL4ble para gerar ou obter o workflow apropriado ao tipo de projeto. Confira a branch monitorada e os comandos do workflow antes de executá-lo.
7. Mantenha o SonarQube e o túnel ativos enquanto o workflow precisar acessar o servidor.

## Estrutura dos repositórios

```text
SkaL4ble/
├── Back-end/       # API ASP.NET Core em C#
└── Front-end/      # Aplicação web Next.js, React e TypeScript
```

Os repositórios são independentes. Execute o back-end e o front-end em terminais separados e mantenha alinhadas as URLs da API, do OAuth e do SonarQube.

## Segurança

- Nunca versione ou compartilhe `.env`, `.env.local`, PATs, tokens do SonarQube, Client Secrets ou chaves JWT.
- Mantenha credenciais separadas: OAuth Client ID/Secret para login, PAT para consultas GitHub, token geral SonarQube para o back-end e token de análise por projeto para GitHub Actions.
- Conceda apenas as permissões necessárias, defina expiração quando possível e revogue tokens expostos ou não utilizados.
- Não exponha tokens em workflows, logs, prints, commits ou código do front-end.
- URLs temporárias do Cloudflare Tunnel são públicas e podem mudar; exponha apenas o serviço necessário.
