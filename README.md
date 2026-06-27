<div align="center">

# OrçaSteel

**Plataforma SaaS de Orçamentos para Light Steel Frame**

[![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)](https://nestjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)](https://prisma.io)
[![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)](https://stripe.com)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com)
[![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)](https://railway.app)

🌐 **[orcasteel.com.br](https://orcasteel.com.br)** &nbsp;·&nbsp; 🇧🇷 Em produção com usuários reais

</div>

---

## O Problema

O mercado de **Light Steel Frame (LSF)** no Brasil ainda opera com planilhas Excel complexas para orçamentação de obras — um processo manual, propenso a erros e sem padronização entre construtores e distribuidores.

O **OrçaSteel** resolve isso com uma plataforma web completa: cálculo automático de materiais por composição, geração de PDF profissional, portal do cliente para aprovação de orçamentos e gestão de equipes de vendas — tudo em um fluxo validado com engenheiros reais do setor.

---

## Screenshots

### Dashboard — Visão geral com métricas e receita

![Dashboard](screenshot-dashboard.png)

---

### Orçamento — Composições com cálculo automático de materiais LSF

![Orçamento](screenshot-orcamento.png)

---

### PDF Gerado — Documento profissional pronto para o cliente

![PDF](screenshot-pdf.png)

---

### Planos — Billing integrado com Stripe

![Planos](screenshot-planos.png)

---

## Funcionalidades

### Para Engenheiros Autônomos
- Orçamentação em 4 etapas: dados do cliente → composições → materiais → revisão
- Cálculo automático de materiais por composição com índices LSF e Manual configuráveis
- Campo **Perímetro do Forro** — aparece dinamicamente apenas em composições de Forro para calcular Tabica em metros lineares diretamente (não por m²)
- PDF profissional gerado server-side com logo, composições, subtotais por categoria e análise de valor por m²
- Preços e margens personalizados por material por usuário (`UserMaterialPrice`)
- Portal do cliente com aprovação de orçamentos

### Para Gestores de Revenda
- Painel consolidado com visão de todos os vendedores e orçamentos da equipe
- Criação e gerenciamento de vendedores com dashboard individual
- Orçamentos ilimitados com separação de dados por vendedor

### Sistema de Planos e Billing
- **Trial de 7 dias ou 3 orçamentos** com modal bloqueante ao expirar
- 6 planos de assinatura + 2 pacotes avulsos integrados ao Stripe
- **Migração bidirecional** autônomo ↔ revenda via webhook com promoção/rebaixamento automático de `role`
- Modal único de migração de documento (CPF → CNPJ) com flag `document_migrated_locked`

### Segurança & Auth
- JWT com sessão única — login em outro dispositivo invalida sessão anterior via `sessionToken`
- OTP por e-mail para redefinição de senha
- LGPD com consentimento explícito e versionamento de termos
- Roles: `ADMIN`, `GESTORREVENDA`, `CLIENT` com guards no NestJS

---

## Arquitetura

```
┌─────────────────────────────────────────────────────┐
│              orcasteel.com.br                       │
│            Next.js 16 (Vercel)                      │
│    App Router · Turbopack · Tailwind CSS            │
└─────────────────────┬───────────────────────────────┘
                      │ REST / HTTPS
┌─────────────────────▼───────────────────────────────┐
│      orcasteel-production.up.railway.app             │
│             NestJS + Prisma ORM                     │
│   JWT Auth · Guards · Interceptors · Swagger        │
└──────┬──────────────┬─────────────────┬─────────────┘
       │              │                 │
┌──────▼──────┐ ┌─────▼──────┐ ┌───────▼───────┐
│ PostgreSQL  │ │   Resend   │ │    Stripe     │
│  (Railway)  │ │  (E-mail)  │ │ (Pagamentos)  │
└─────────────┘ └────────────┘ └───────────────┘
```

**Decisões de arquitetura:**
- **Monorepo** com `frontend/` e `backend/` com deploys independentes
- **Schema-first** com Prisma — alterações via SQL direto em produção para evitar downtime
- **Webhook idempotente** — fallback de lookup por `stripeCustomerId` quando `metadata.userId` não está disponível
- **Sessão única** via `sessionToken` no JWT, validado no `JwtStrategy` a cada request
- **Cálculo server-side** — o frontend nunca calcula preços, apenas exibe

---

## Stack

| Camada | Tecnologia |
|---|---|
| **Frontend** | Next.js 16, TypeScript, Tailwind CSS, Zustand |
| **Backend** | NestJS, TypeScript, Prisma ORM |
| **Banco de Dados** | PostgreSQL 18 |
| **Auth** | JWT (access + refresh tokens), OTP |
| **Pagamentos** | Stripe Checkout + Webhooks |
| **E-mail** | Resend SDK + Zoho Mail (`@orcasteel.com.br`) |
| **Deploy Frontend** | Vercel (CI/CD via GitHub) |
| **Deploy Backend** | Railway (CI/CD via GitHub) |
| **DNS** | Registro.br — MX, SPF, DKIM, aliases |

---

## Modelagem de Dados (principais entidades)

```
User
 ├── planType (trial | starter | profissional | master | revenda_*)
 ├── role (ADMIN | GESTORREVENDA | CLIENT)
 ├── stripeCustomerId / stripeSubscriptionId
 ├── trialEndsAt / documentMigratedLocked
 └── vendedores[] → User (self-relation via revendaId)

Quote
 ├── items[] → QuoteItem
 │    ├── compositionId → Composition
 │    ├── areaM2 / perimForro / lossPercent
 │    └── materialsCost / kgTotal (calculados no backend)
 └── status (RASCUNHO | FINALIZADO | APROVADO)

Composition
 ├── category (PAREDE_EXTERNA | PAREDE_INTERNA | FORRO | LAJE | COBERTURA)
 ├── compositionMaterials[] → Material (idxLsf / idxManual / perdaPct)
 └── marginPercent / kgM2

UserMaterialPrice
 └── override de pricePerUnit e marginPercent por usuário/material
```

---

## Estrutura do Repositório

```
orcasteel/
├── frontend/                    # Next.js 16
│   └── src/app/
│       ├── (auth)/             # Login, registro, OTP
│       ├── dashboard/          # App protegido (layout + sidebar)
│       │   ├── quotes/         # CRUD de orçamentos
│       │   ├── new-quote/      # Fluxo de criação em 4 steps
│       │   ├── planos/         # Billing com Stripe
│       │   └── gestor/         # Painel de revenda
│       ├── admin/              # Área administrativa
│       └── print/[id]/         # Impressão / geração de PDF
│
└── backend/                     # NestJS
    ├── src/
    │   ├── auth/               # JWT, OTP, registro, sessão única
    │   ├── quotes/             # CRUD + engine de cálculo de materiais
    │   ├── compositions/       # Composições e índices LSF/Manual
    │   ├── stripe/             # Checkout, webhooks, portal
    │   ├── notifications/      # Resend + feedback
    │   └── users/              # Perfil, vendedores, migração de documento
    └── prisma/
        └── schema.prisma       # 15+ modelos
```

---

## Destaques Técnicos

**Engine de cálculo de materiais**
O `calcItem` trata diferentemente cada tipo de material: estrutural LSF calculado separadamente com `kgM2`, Tabica em composições de Forro usa `perimForro` (metros lineares) em vez de `areaM2 × índice`, e cada material aplica margem individual + margem da composição em cascata.

**Migração bidirecional de planos**
O webhook do Stripe detecta o `priceId` e promove/rebaixa o usuário automaticamente (`role`, `clientType`, `planType`). Na migração para revenda: dispara modal único de CPF→CNPJ. Na migração reversa: exclui todos os vendedores vinculados.

**Sessão única com beacon de logout**
`navigator.sendBeacon` chama `POST /auth/logout/beacon` ao fechar a aba. O `JwtStrategy` valida o `sessionToken` no banco a cada request — sessão aberta em outro dispositivo é bloqueada imediatamente.

---

## Sobre

Projeto desenvolvido de ponta a ponta em parceria com **Luiz Toledo** (Engenheiro de LSF), que atuou como especialista de domínio e validador das regras de negócio.

**Jayme Caironi** — Desenvolvedor Full Stack

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/jaymecaironi)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/JaymeCaironi)
[![OrçaSteel](https://img.shields.io/badge/OrçaSteel-CC092F?style=flat-square&logo=google-chrome&logoColor=white)](https://orcasteel.com.br)

---

<div align="center">
<sub>Repositório privado · Código disponível para avaliação técnica mediante solicitação</sub>
</div>
