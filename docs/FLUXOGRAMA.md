# Fluxograma do sistema Dataelytics

Este documento mostra como os usuários, a aplicação web, a API e os serviços de dados se conectam. Os diagramas são renderizados pelo GitHub como Mermaid.

## 1. Arquitetura e implantação

```mermaid
flowchart LR
    U[Gestor, expedidor e usuário comum] --> WEB
    D[Motorista no celular] --> WEB

    subgraph FRONT[Frontend - React, TypeScript e Vite]
        WEB[Aplicação web e telas operacionais]
        AUTH[Login, sessão e controle de rotas por perfil]
        CLIENT[Cliente HTTP /api com token Bearer]
        PAGES[Dashboard, expedição, produção, estoque, logística, rastreabilidade, NPS e TV]
        WEB --> AUTH
        WEB --> PAGES
        AUTH --> CLIENT
        PAGES --> CLIENT
    end

    subgraph RUN[Como a aplicação é servida]
        LOCAL[Desenvolvimento local: proxy Vite para FastAPI :3001]
        VERCEL[Vercel: frontend estático e rewrite /api/*]
        ENTRY[api/index.py encaminha para backend-python/main.py]
    end

    CLIENT -->|Execução local: /api| LOCAL
    LOCAL --> API
    CLIENT -->|Deploy: /api/*| VERCEL
    VERCEL --> ENTRY
    ENTRY --> API

    subgraph BACK[Backend principal - FastAPI]
        API[Middleware CORS e limite de requisições]
        ROUTERS[Rotas: auth, indicadores, expedição, produção, estoque, ingestão, NPS e IA]
        RBAC[Validação de token e permissões nas operações protegidas]
        METRICS[metrics_engine: snapshot operacional canônico]
        API --> ROUTERS
        ROUTERS --> RBAC
        ROUTERS --> METRICS
    end

    ROUTERS --> DBCLIENT
    METRICS --> DBCLIENT
    subgraph DATA[Persistência selecionada pelo backend]
        DBCLIENT[Cliente de dados]
        DB[(Supabase PostgreSQL)]
        SQLITE[(SQLite local: alternativa sem credenciais Supabase)]
        DBCLIENT -->|Credenciais Supabase configuradas| DB
        DBCLIENT -->|Sem credenciais em ambiente local| SQLITE
    end

    ROUTERS --> GEMINI[Google Gemini API: respostas do Copiloto]
    METRICS --> GEMINI

    NOTE[backend/ contém uma implementação Node separada; deploy Vercel e instruções atuais apontam para backend-python/FastAPI.]
    NOTE -. observação .-> BACK
```

**Leitura rápida:** o navegador não acessa o Supabase diretamente. A aplicação chama a API FastAPI; a API valida as operações protegidas e lê/grava dados no Supabase ou, em desenvolvimento sem credenciais, no SQLite local. No Vercel, as chamadas `/api/*` são direcionadas ao adaptador Python serverless.

## 2. Autenticação e autorização

```mermaid
flowchart TD
    START([Usuário abre o sistema]) --> LOGIN[Tela /login envia e-mail e senha para /api/auth/login]
    LOGIN --> USERDB[(Tabela usuarios)]
    USERDB --> VALID{Usuário ativo e senha válida?}
    VALID -->|Não| DENY[Login recusado; exibe erro]
    VALID -->|Sim| TOKEN[API assina token de sessão]
    TOKEN --> STORE[Frontend guarda token e perfil no localStorage]
    STORE --> NAV[Usuário navega para uma rota protegida]
    NAV --> SESSION{Sessão autenticada?}
    SESSION -->|Não| LOGIN
    SESSION -->|Sim| PROFILE{Perfil pode acessar esta rota?}
    PROFILE -->|Não| HOME[Redireciona para a página inicial permitida]
    PROFILE -->|Sim| PAGE[Exibe a tela autorizada]
    PAGE --> REQUEST[Cliente envia chamadas à API com Bearer token]
    REQUEST --> APIAUTH{Endpoint exige autenticação/perfil?}
    APIAUTH -->|Sim| CHECK[FastAPI valida token e regra de acesso]
    CHECK -->|Válido| ACTION[Executa operação permitida]
    CHECK -->|Inválido ou sem permissão| ERROR[Retorna erro 401/403]
    APIAUTH -->|Não| ACTION

    subgraph ROLES[Perfis e escopo de telas]
        G[Gestor: acesso administrativo e operacional]
        E[Expedidor: expedição, produção, estoque e rastreabilidade]
        C[Comum: início, NPS e modo TV]
    end
    PROFILE -. compara com .-> ROLES
```

A interface também valida a sessão existente consultando `/api/auth/me` ao restaurar o acesso. O backend aplica as dependências de autenticação e perfil nos endpoints que as exigem; rotas públicas e de leitura não devem ser interpretadas como protegidas apenas por este diagrama.

## 3. Fluxo operacional e atualização dos indicadores

```mermaid
flowchart TD
    SOURCE{Como os dados entram?}
    EXCEL[Importação de planilha Excel]
    UI[Registro e atualização pelas telas operacionais]
    COALA[Endpoint demonstrativo mock-coala<br/>simula lote; não é conector COALA real]
    SOURCE --> EXCEL
    SOURCE --> UI
    SOURCE --> COALA

    EXCEL --> VALIDATE[API valida formato, colunas, datas e valores]
    VALIDATE --> SAVE[(Persistência das expedições, produção, estoque e demais registros)]
    UI --> SAVE
    COALA --> SAVE

    SAVE --> ENGINE[metrics_engine calcula snapshot por data e planta]
    ENGINE --> VIEWS[Dashboard, histórico, modo TV e indicadores das telas]
    ENGINE --> AICTX[Contexto operacional para o Copiloto IA]
    AICTX --> GEMINI[Gemini gera análise e recomendações]
    GEMINI --> AIUSER[Resposta exibida no painel de IA]

    SAVE --> LOADS[Carga de expedição planejada]
    LOADS --> CHECKIN[Motorista registra chegada/check-in na doca]
    CHECKIN --> DELIVERY[Motorista confere dados e confirma a baixa da entrega]
    DELIVERY --> UPDATE[API atualiza expedição e registra a saída na produção uma única vez]
    UPDATE --> SAVE

    SAVE --> STOCK[Estoque: consulta e movimentações]
    SAVE --> NPS[NPS: registro e acompanhamento de avaliações]
```

### Componentes envolvidos

- **Indicadores:** `/api/indicadores/resumo` usa o `metrics_engine` para compor uma visão canônica filtrada por data e planta; as telas e o Copiloto consomem a mesma base de cálculo.
- **Expedição e entrega:** as cargas são acompanhadas no painel e na tela do motorista. A confirmação da entrega atualiza o status e sincroniza o peso expedido com a produção, evitando uma saída duplicada quando a carga já foi concluída.
- **Ingestão:** há importação de Excel para expedições e produção. `mock-coala` é explicitamente uma simulação para demonstração, não uma integração com o barramento COALA.
- **IA:** gestores e expedidores podem consultar o Copiloto com a data e a planta selecionadas. A API usa os indicadores operacionais canônicos como contexto e consulta o Gemini.
- **Inicialização:** o FastAPI pode preparar dados demonstrativos conforme as variáveis de ambiente de seed; esses dados são distintos de uma integração operacional externa.

## Referências no código

- Frontend e rotas: `frontend/src/App.tsx`, `frontend/src/contexts/AuthContext.tsx`
- Cliente de API: `frontend/src/lib/supabase.ts`
- API e middlewares: `backend-python/main.py`
- Adaptador serverless: `api/index.py` e `vercel.json`
- Indicadores canônicos: `backend-python/app/core/metrics_engine.py`
- Persistência: `backend-python/app/core/supabase_client.py`
- Deploy: `DEPLOY_VERCEL.md`
