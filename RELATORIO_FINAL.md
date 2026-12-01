# FixItNow — documentação do sistema

**Versão documentada:** código-fonte recebido no pacote `TCC-2026----FixItNow`
**Data da documentação:** 30/11/2026

## 1. Visão geral

O FixItNow é uma aplicação web para organizar solicitações de serviços de manutenção entre empresas e profissionais autônomos. A plataforma reúne cadastro e autenticação, catálogo de serviços e profissionais, abertura e acompanhamento de chamados, registro de pagamentos, avaliações e recursos de perfil.

A aplicação é composta por uma interface web e uma API REST. A interface apresenta as funcionalidades conforme o tipo de conta autenticada. A API valida os dados recebidos, aplica as regras de acesso e persiste as informações em banco relacional.

## 2. Perfis de usuário

### Empresa

A empresa pode criar e acessar sua conta, consultar o catálogo, abrir solicitações de manutenção, acompanhar os pedidos, registrar informações de pagamento vinculadas a uma solicitação e avaliar atendimentos concluídos. Também pode consultar e atualizar seu perfil e sua foto. A área de seleção de profissionais permite registrar interesse ou rejeição por profissionais autônomos ativos.

### Profissional autônomo

O profissional pode criar e acessar sua conta, manter dados de perfil, consultar solicitações atribuídas, atualizar informações permitidas do atendimento e acompanhar os pedidos recebidos. Pode consultar avaliações associadas aos atendimentos sob seu escopo.

As operações sobre solicitações, avaliações e pagamentos são limitadas pela conta autenticada e pela relação do usuário com o recurso. O identificador da empresa ou do profissional associado a uma operação é determinado pelo contexto autenticado sempre que aplicável.

## 3. Funcionalidades da aplicação

### 3.1 Acesso e navegação

A página inicial apresenta o portal Sophia. A partir dele, o visitante acessa a entrada do FixItNow, seleciona o tipo de conta, realiza login ou segue para o cadastro de empresa ou profissional autônomo. As rotas internas exigem uma sessão local; sem sessão, o usuário é direcionado à página inicial.

O login utiliza a API e um token de acesso Laravel Sanctum. O encerramento de sessão solicita a revogação do token e remove a sessão local. A escolha de tipo de conta no login é compatibilizada com o tipo associado à conta.

### 3.2 Painel e pedidos

O painel apresenta indicadores e solicitações da conta autenticada. A tela de pedidos do profissional lista solicitações recebidas, apresenta contadores e permite atualizar o status permitido. A lista é atualizada periodicamente, a cada 15 segundos.

Os status reconhecidos pela interface incluem `Pendente`, `Aberta`, `Em andamento`, `Concluída`, `Finalizada`, `Não aceita` e `Cancelada`. A API normaliza grafias antigas contempladas pelas regras do sistema. A alteração de status é enviada ao servidor e a interface apresenta o retorno da operação.

### 3.3 Abertura e histórico de solicitações

Empresas autenticadas podem registrar chamados com dados de contato, local, tipo de serviço, prioridade, preço estimado, data preferencial, descrição, serviço e profissional selecionados. A empresa associada ao registro corresponde à conta autenticada.

O histórico apresenta solicitações e permite filtrar os registros por serviço/categoria, data e status. O valor exibido é uma estimativa do chamado, com possibilidade de uso do preço do serviço como referência quando não há preço informado; não constitui comprovante de pagamento.

### 3.4 Serviços, empresas e profissionais

O catálogo permite consultar serviços, empresas e profissionais. Operações de criação, atualização e exclusão nos recursos protegidos dependem de autenticação e das regras de titularidade. Serviços podem ser relacionados a profissionais por meio do recurso de associação serviço/autônomo.

O cadastro de conta, com credenciais, é distinto do registro direto de perfil no catálogo: as rotas de autenticação criam a conta de acesso; as rotas de catálogo gerenciam os registros de perfil segundo as regras de autorização da API.

### 3.5 Avaliações

A avaliação está associada a uma solicitação. A empresa responsável pode avaliar uma solicitação concluída/finalizada com nota inteira de 1 a 5 e comentário opcional de até 5.000 caracteres. Cada solicitação comporta uma avaliação. A empresa responsável pode editar nota e comentário sem alterar a solicitação vinculada; profissionais autorizados podem consultar avaliações dos atendimentos relacionados.

### 3.6 Pagamentos

O sistema mantém registros informativos de pagamento vinculados a solicitações, com valor, método e status. A empresa responsável pela solicitação pode consultar e manter esses registros conforme as permissões da API. O recurso **não processa cobrança, não movimenta dinheiro e não confirma liquidação bancária**.

### 3.7 Perfil e foto

O perfil autenticado pode ser consultado e sua descrição pode ser atualizada. A foto é enviada em formato JPEG, PNG ou WebP, com limite de 2 MB, e vinculada ao perfil da conta. O arquivo é armazenado pelo mecanismo de storage do Laravel.

### 3.8 Seleção de profissionais (swipe)

A funcionalidade de swipe é destinada a empresas. Ela lista profissionais autônomos ativos que ainda não receberam uma decisão daquela empresa. A empresa registra uma ação `like` ou `dislike` para um profissional; a API conserva a decisão associada à empresa e ao profissional.

### 3.9 Configurações e acessibilidade

A interface oferece preferências de aparência e acessibilidade, incluindo modo claro/escuro, tamanho de texto e contraste. As preferências ficam no armazenamento local do navegador e não são sincronizadas entre dispositivos.

## 4. Regras de negócio e acesso

- Cadastro e login são públicos; após autenticação, as rotas protegidas recebem `Authorization: Bearer <token>`.

- As leituras de catálogo de serviços, empresas, profissionais e associações serviço/profissional são públicas; suas operações de alteração exigem autenticação.

- Solicitações e pagamentos são acessados por rotas autenticadas e respeitam o vínculo entre o recurso e a empresa/profissional autorizado.

- Apenas empresas podem criar solicitações e avaliações nos termos previstos pelas regras do recurso; atualizações de solicitações dependem do papel e da atribuição.

- A empresa não pode alterar sua identidade associada a uma solicitação por meio do payload.

- A avaliação conserva a solicitação original e há unicidade de avaliação por solicitação.

- Um pagamento é um registro informativo. A API não integra adquirentes, bancos ou gateways.

- Campos, formatos, relacionamentos e valores são validados pela API. Respostas de erro seguem os códigos HTTP adequados ao caso, incluindo 401 (não autenticado), 403 (sem autorização), 404 (recurso não encontrado ou fora do escopo), 409 (conflito/duplicidade) e 422 (validação).

## 5. API REST

O prefixo dos endpoints é `/api`. As rotas abaixo refletem `src/backend/routes/api.php` no pacote recebido.

| Recurso | Métodos e caminhos | Acesso geral |
| --- | --- | --- |
| Cadastro e login | `POST /auth/empresa/cadastro`, `POST /auth/autonomo/cadastro`, `POST /auth/login` | Público |
| Sessão | `POST /auth/logout` | Autenticado; revoga o token atual |
| Serviços | `GET /servicos`, `GET /servicos/{id}`, `POST /servicos`, `PUT /servicos/{id}`, `DELETE /servicos/{id}` | Leituras públicas; alterações autenticadas |
| Empresas | `GET /empresas`, `GET /empresas/{id}`, `POST /empresas`, `PUT /empresas/{id}`, `DELETE /empresas/{id}` | Leituras públicas; alterações autenticadas e autorizadas |
| Profissionais | `GET /autonomos`, `GET /autonomos/{id}`, `POST /autonomos`, `PUT /autonomos/{id}`, `DELETE /autonomos/{id}` | Leituras públicas; alterações autenticadas e autorizadas |
| Solicitações | `GET /solicitacoes`, `POST /solicitacoes`, `GET /solicitacoes/{id}`, `PUT /solicitacoes/{id}`, `DELETE /solicitacoes/{id}` | Autenticado; escopo por conta e papel |
| Pagamentos | `GET /pagamentos`, `POST /pagamentos`, `GET /pagamentos/{id}`, `PUT /pagamentos/{id}`, `DELETE /pagamentos/{id}` | Autenticado; empresa autorizada |
| Associação serviço/profissional | `GET /servicos-autonomos`, `GET /servicos-autonomos/{id_servico}/{id_autonomo}`, `POST /servicos-autonomos`, `PUT /servicos-autonomos/{id_servico}/{id_autonomo}`, `DELETE /servicos-autonomos/{id_servico}/{id_autonomo}` | Leituras públicas; alterações autenticadas |
| Swipe de profissionais | `GET /swipe-funcionarios`, `POST /swipe-funcionarios` | Autenticado; exclusivo para empresas |
| Avaliações | `GET /avaliacoes`, `POST /avaliacoes`, `GET /avaliacoes/{id}`, `PUT /avaliacoes/{id}`, `DELETE /avaliacoes/{id}` | Autenticado; escopo por vínculo e titularidade |
| Perfil | `GET /perfil`, `PUT /perfil` | Autenticado; próprio perfil |
| Foto do perfil | `POST /perfil/foto` | Autenticado; próprio perfil |

Use `Accept: application/json`; envie corpo JSON nas operações correspondentes. Para upload de foto, use `multipart/form-data` com o campo `foto`. As regras específicas de campos e autorização são definidas pelos controladores da API.

## 6. Estrutura de dados

As principais entidades persistidas são:

| Entidade | Finalidade |
| --- | --- |
| `users` | Credenciais, tipo de conta e vínculo com o perfil de empresa ou autônomo |
| `empresas` | Dados e descrição da empresa, foto e informações de titularidade do perfil |
| `autonomos` | Dados do profissional, descrição, foto, disponibilidade e carga horária |
| `servicos` | Catálogo de serviços, categoria, descrição, preço e estado ativo |
| `solicitacaos` | Chamados, dados de contato, local, serviço/profissional, datas, status, resposta e preço estimado |
| `pagamentos` | Registros de pagamento e vínculo com solicitação |
| `servico_autonomos` | Associação entre serviços e profissionais, identificada pelas chaves relacionadas |
| `avaliacaos` | Nota e comentários associados à solicitação |
| `swipes_funcionarios` | Decisões de empresas sobre profissionais autônomos |
| `personal_access_tokens` | Tokens de sessão emitidos pelo Sanctum |
| `notificacoes` | Estrutura de notificações associadas a usuários, conforme o modelo e as migrações do projeto |

A estrutura do banco é criada e atualizada pelas migrações Laravel. O pacote contém uma migração para dados padrão de serviços e alterações de estrutura relativas a solicitações, perfis, pagamentos, avaliações, seleção de profissionais, resposta de atendimento, notificações, carga horária e normalização de status.

## 7. Tecnologias e organização

- **Frontend:** React 19, Vite, React Router, Tailwind CSS e Axios.

- **Backend:** PHP 8.2+, Laravel 12, Eloquent ORM e Laravel Sanctum.

- **Banco de dados:** SQLite para execução local simples ou MySQL configurado no ambiente.

- **Arquivos:** fotos de perfil armazenadas pelo Laravel em `storage`.

O frontend está em `src/frontend`. As páginas ficam em `src/frontend/src/Pages`, componentes reutilizáveis em `Components`, preferências globais em `Context` e chamadas auxiliares em `lib`. O backend está em `src/backend`; rotas em `routes/api.php`, controladores em `app/Http/Controllers`, modelos em `app/Models` e migrações em `database/migrations`.

## 8. Instalação e execução local

### Requisitos

Node.js 20.19+ ou 22.12+, npm, PHP 8.2+, Composer e extensões PHP requeridas pelo Laravel. Para SQLite, habilite `pdo_sqlite`/`sqlite3`; para MySQL, `pdo_mysql`.

### Backend

Na pasta `src/backend`:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan storage:link
php artisan serve --host=127.0.0.1 --port=8000
```

Para SQLite local, configure no `.env`:

```
DB_CONNECTION=sqlite
DB_DATABASE=database/database.sqlite
APP_URL=http://localhost:8000
```

Se o arquivo do banco não existir, crie-o antes das migrações. Para MySQL, configure host, porta, banco, usuário e senha em `.env` antes de migrar.

### Frontend

Em outro terminal, na pasta `src/frontend`:

```bash
npm ci
npm run dev
```

O Vite informa o endereço local da interface. No desenvolvimento, `VITE_API_URL` pode ficar vazio quando o proxy local estiver configurado. Para ambientes em que frontend e API usam origens diferentes, configure `VITE_API_URL` com a URL da API (incluindo `/api`) antes de gerar o build.

### Verificações locais

```bash
# Backend
cd src/backend
php artisan route:list --path=api
php artisan test

# Frontend
cd src/frontend
npm run lint
npm run test
npm run build
```

## 9. Configuração de implantação

Configure `APP_URL`, `APP_DEBUG=false`, a conexão do banco, CORS para a origem real do frontend e `VITE_API_URL` antes do build. O servidor web deve expor a pasta `src/backend/public` como raiz do Laravel, manter escrita em `storage` e `bootstrap/cache`, e disponibilizar o armazenamento público de fotos por meio de `php artisan storage:link`.

Em atualizações de uma instalação existente, mantenha o `.env`, a `APP_KEY`, o banco e os arquivos de `storage/app/public`. Faça backup antes de executar migrações. Não utilize `migrate:fresh` ou `db:wipe` em um banco com dados que devam ser preservados.

## 10. Limites funcionais

- O registro de pagamento não é uma operação financeira e não confirma pagamento em instituição externa.

- As preferências de acessibilidade ficam no navegador e não acompanham o usuário entre dispositivos.

- A API aplica autenticação e autorização por recurso; a configuração de produção ainda depende de domínio, CORS, banco, armazenamento e parâmetros do ambiente de implantação.

- O conteúdo descreve o código incluído no pacote. Não afirma que o sistema esteja publicado ou conectado a um servidor de produção.