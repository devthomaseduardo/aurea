# Áurea

Plataforma comercial B2B para **precificar projetos**, gerar **propostas**, gerir **clientes/contratos** e operar o pipeline de freelancers e consultores.

```text
Cliente → Precificação → Proposta → Contrato → Resultado
```

**Nome proposto: Valora.** Vem de *valorar*, dar valor ao trabalho, que é o centro do produto: chegar no preço certo e transformar em proposta. Fica só como proposta. O repositório continua como `aurea` até a troca ser aprovada.

**Autor:** [Thomas Eduardo](https://thomaseduardo.com.br)  
**Portfólio:** [thomaseduardo.com.br](https://thomaseduardo.com.br)  
**Repositório:** [github.com/devthomaseduardo/aurea](https://github.com/devthomaseduardo/aurea)

---

## O que é (e o que não é)

| É | Não é |
|---|---|
| SaaS comercial de serviços profissionais | ERP, PDV ou estoque |
| Precificação + proposta + contrato | Sistema de ordem de serviço |
| Workspace para freelancers e pequenas agências | CRM enterprise completo |

Identidade visual: light enterprise (indigo + dourado).

---

## Funcionalidades

| Módulo | Responsabilidade |
|--------|------------------|
| **Dashboard** | Receita, clientes, horas, lucro, atividades |
| **Clientes** | CRUD, busca, filtros, paginação |
| **Calculadora** | Wizard multi-etapas (Zod + RHF) |
| **Propostas** | Status, PDF, duplicar, editar |
| **Contratos** | Pipeline vinculado a propostas |
| **Analytics** | Séries e breakdown de status |
| **Integrações** | Google, GitHub, Stripe, Slack, Notion, WhatsApp |
| **Design System** | Catálogo em `/design-system` |

### Rotas principais

```text
/
/login
/register
/app/dashboard
/app/clients
/app/calculator
/app/proposals
/app/contracts
/app/analytics
/app/integrations
/app/settings
/app/profile
```

---

## Quick Start

```bash
git clone https://github.com/devthomaseduardo/aurea.git
cd aurea
npm install
cp .env.example .env.local
npm run dev
```

Validações:

```bash
npm run lint
npm test
npm run build
```

### Modos de dados

| Modo | Comportamento |
|------|---------------|
| **Local** | Dados de demonstração no `localStorage` (sem Firebase) |
| **Nuvem** | Firebase Auth + Firestore por usuário |

---

## Como funciona

```text
Navegador (React + Vite)
   │
   ├─ modo Local: tudo no localStorage, com dados de demonstração
   └─ modo Nuvem: Firebase Auth + Firestore em users/{uid}/...
                     │
apps/api (Express + firebase-admin), ainda não usada pelo frontend:
   /health, /admin/me, DELETE /admin/account, /analytics/dashboard,
   /analytics/pipeline, /exports/proposal/:id, /webhooks
```

- A calculadora é um assistente em etapas (react-hook-form e Zod) que soma horas por requisito e complexidade, custos e margem, e mostra o resultado com gráfico.
- A proposta nasce do orçamento, ganha situação (rascunho, enviada, vista, aceita, recusada ou vencida), pode ser duplicada e vira PDF no navegador (`html2pdf.js`).
- O contrato fica ligado à proposta aceita.
- O dashboard e o analytics calculam receita, horas, lucro e funil a partir desses dados.

Detalhes em [ARCHITECTURE.md](ARCHITECTURE.md). Publicação na Vercel ou com Docker e Nginx em [DEPLOY.md](DEPLOY.md).

---

## O que ainda não faz

- **Integrações de verdade.** A tela de integrações (Google, GitHub, Stripe, Slack, Notion, WhatsApp) grava uma conexão com `accessToken: 'local-token'`. O botão de conectar chama `pluginsService.connectLive`, que não existe no serviço, então quebra ao clicar.
- **Usar a API.** `apps/api` tem rotas de analytics, exportação, exclusão de conta e webhooks, mas o frontend fala direto com o Firestore e não chama nenhuma delas.
- **Envio da proposta ao cliente.** O PDF é baixado e enviado por fora. Não há link público nem aceite on-line.
- **Cobrança.** Nenhum pagamento é processado.
- **Ignorar código antigo.** Ainda há serviços e telas de um produto de assistência técnica (ordens de serviço com checklist de celular, estoque, aparelhos, garantias, equipe e portal de status) que não estão em nenhuma rota.
- **Componentes de interface em um lugar só.** Os 49 componentes do shadcn existem em `src/components/ui` e de novo em `src/shared/components/ui`.

---

## Situação atual

Último commit na `main` em 15/08/2026. São 110 testes (Vitest e Testing Library) e o CI roda lint, typecheck, testes e build.

---

## Stack

| Camada | Tecnologia |
|--------|------------|
| Linguagem | TypeScript |
| UI | React 18 · React Router 6 · Vite 5 |
| Estilo | Tailwind · shadcn/Radix |
| Estado | Zustand · TanStack Query |
| Forms | react-hook-form · Zod |
| Auth / DB | Firebase Auth + Firestore |
| PDF | html2pdf.js |
| Testes | Vitest + Testing Library |
| Deploy | Vercel / Docker + Nginx |

---

## Direção de produto

Novas funcionalidades devem responder a pelo menos uma destas perguntas:

- Ajuda a precificar melhor?
- Ajuda a organizar o relacionamento com o cliente?
- Ajuda a transformar orçamento em proposta?
- Ajuda a fechar ou acompanhar um contrato?
- Ajuda a entender o desempenho comercial?

---

## Planos atuais

Cada item tem uma issue aberta.

- Consertar a tela de integrações (método inexistente) e decidir quais integrações viram reais.
- Remover o código do produto antigo de assistência técnica.
- Manter os componentes de interface em uma pasta só.
- Ligar o frontend à `apps/api` ou remover a API.
- Não guardar token de acesso de terceiros no `localStorage` nem em documento comum do Firestore.

## Planos futuros

- Link público da proposta com aceite on-line e registro de data e IP.
- Envio da proposta por e-mail a partir do sistema.
- Cobrança da proposta aceita (Pix ou cartão) e controle de recebimentos.
- Modelos de proposta e tabela de preços reaproveitáveis.

---

## Requisitos

- Node.js 18+
- Firebase opcional (ver `.env.example`)

## Licença

**Software proprietário.** Todos os direitos reservados.

Ver [LICENSE](LICENSE). Uso, cópia, modificação ou distribuição sem autorização escrita prévia é proibido.

Contato: [thomaseduardo.com.br](https://thomaseduardo.com.br)
