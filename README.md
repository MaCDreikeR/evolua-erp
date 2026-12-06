# Evolua ERP — vitrine técnica

SaaS de gestão para pequenos negócios (barbearias, salões e prestadores de serviço), feito por mim do zero: app mobile, web e backend. Está em produção, com assinantes pagantes.

> O código-fonte do produto é privado. Este repositório mostra a arquitetura, as decisões técnicas e trechos representativos (simplificados, sem segredos).

**Produto no ar**

- Site: [evoluaerp.com.br](https://www.evoluaerp.com.br)
- App Store: [Evolua ERP](https://apps.apple.com/br/app/evolua-erp/id6762388778)
- Google Play: [Evolua ERP](https://play.google.com/store/apps/details?id=com.macdreiker.business)

<p align="center">
  <img src="docs/img/dashboard.jpg" width="23%" alt="Painel inicial" />
  <img src="docs/img/agenda.jpg" width="23%" alt="Agenda" />
  <img src="docs/img/comandas.jpg" width="23%" alt="Comandas e vendas do dia" />
  <img src="docs/img/faturamento.jpg" width="23%" alt="Faturamento" />
</p>
<p align="center"><sub>Painel inicial · Agenda · Comandas · Faturamento (dados de demonstração)</sub></p>

## O que o produto faz

É uma plataforma única para negócios de serviço e de alimentação. Os módulos se conectam entre si (um atendimento gera comissão, baixa de estoque e lançamento financeiro).

**Atendimento e agenda**
- Agenda com cálculo automático de duração por serviço, detecção de conflito por profissional e lembretes automáticos.
- Agendamento online pelo cliente, com sinal/pagamento antecipado.
- Cadastro de clientes com detecção de duplicados, aniversariantes e funil de retenção (reativação de clientes que sumiram).
- Recepção, atendimento clínico e anamnese com modelos e histórico.
- Pacotes de serviços, procedimentos e ofertas.

**Vendas e financeiro**
- PDV (inclusive modo expresso), comandas, orçamentos e crediário.
- Comissões e repasses por profissional, despesas e faturamento.
- Emissão de NF-e/NFC-e, relatório de notas e entrada de NF-e do fornecedor.
- Cobrança de assinatura e pagamentos de clientes finais, com vários gateways.

**Estoque e compras**
- Estoque de produtos, fornecedores, entradas e consignações.
- Insumos com movimentações e vínculo aos serviços/pratos, para baixa automática.

**Alimentação e pedidos online**
- Cardápio digital, pedidos online (catálogo, opcionais, cupons, aparência e formas de pagamento) e tela de cozinha.
- Página pública de cada empresa, por subdomínio.

**Atendimento por IA e automação**
- Atendente virtual no WhatsApp que agenda e responde dúvidas (Google Gemini), com caixa de conversas dentro do app.
- Automações de mensagens, notificações push e relatórios periódicos (insights semanais e mensais).

**Gestão e plataforma**
- Painel de análises e indicadores.
- Usuários e permissões por perfil, multiempresa (cada empresa isolada das demais).
- Login com Google e Apple, assinatura dentro do app (Apple IAP), mini-tours de primeiro acesso e suporte integrado.
- Funciona com sincronização local de dados para reduzir falhas de conexão.

## Stack

| Camada | Tecnologias |
|---|---|
| Mobile | React Native, Expo (Expo Router), React Query |
| Web | Next.js, Vercel |
| Backend | Supabase: PostgreSQL, RLS, Auth, Edge Functions (Deno), PL/pgSQL |
| Pagamentos | Stripe, Asaas, Mercado Pago (OAuth), InfinitePay, Apple IAP |
| IA | Google Gemini, com guardrails de prompt e controle de tokens |
| Qualidade e entrega | TypeScript, Playwright (e2e), Jest, GitHub Actions, EAS Build |

## Arquitetura

```mermaid
flowchart LR
  subgraph Clientes
    M[App mobile<br/>React Native]
    W[Web<br/>Next.js]
    Z[WhatsApp]
  end
  M --> API
  W --> API
  Z --> EF
  subgraph Supabase
    API[PostgREST + Auth] --> DB[(PostgreSQL<br/>RLS por empresa)]
    EF[Edge Functions<br/>Deno] --> DB
    CR[Crons] --> EF
  end
  GW[Stripe, Asaas, Mercado Pago,<br/>InfinitePay, Apple IAP] -- webhooks --> EF
  EF --> IA[Google Gemini]
  EF --> NF[Emissão de NF-e]
```

## Decisões técnicas

**Multi-tenant com RLS, não só filtro no app.** O app conversa direto com o banco pela API, então qualquer filtro feito só no cliente poderia ser contornado. O isolamento entre empresas é aplicado no próprio PostgreSQL:

```sql
-- Toda tabela de negócio tem estabelecimento_id; a política compara com a empresa do usuário logado.
CREATE POLICY "tenant_insert" ON "public"."insumos"
FOR INSERT TO "authenticated"
WITH CHECK ("estabelecimento_id" = "public"."get_auth_estabelecimento_id"());

CREATE POLICY "tenant_update" ON "public"."insumos"
FOR UPDATE TO "authenticated"
USING ("estabelecimento_id" = "public"."get_auth_estabelecimento_id"());
```

A função `get_auth_estabelecimento_id()` lê a empresa do JWT (rápido) e, se não houver, consulta a tabela de usuários.

**Webhooks tratados como entrada não confiável.** Todo webhook de pagamento valida a origem antes de qualquer efeito (assinatura no Stripe, token no Asaas, que recusa a chamada se o segredo não estiver configurado). Os efeitos são idempotentes, porque os gateways reenviam eventos:

```ts
// Simplificado
const signature = req.headers.get('Stripe-Signature');
const secret = Deno.env.get('STRIPE_WEBHOOK_SECRET');
if (!signature || !secret) return new Response('missing signature', { status: 400 });

const body = await req.text();
let event;
try {
  event = await stripe.webhooks.constructEventAsync(body, signature, secret);
} catch {
  return new Response('invalid signature', { status: 400 }); // sem assinatura válida, nada é processado
}
// ...efeitos via upsert, ou marcando o evento como processado
```

- InfinitePay e Apple IAP: o id do evento é gravado; evento já visto é ignorado.
- Pedidos e agendamentos: a mudança para "pago" é uma atualização atômica condicional, então uma duplicata não faz nada.

**Agenda: conflito por intervalo, não por horário de início.** Um agendamento colide com outro do mesmo profissional se os intervalos se sobrepõem:

```ts
const colide = slotInicio < agendamentoFim && slotFim > agendamentoInicio;
```

O término de cada agendamento vem da soma das durações dos serviços, e os horários são tratados em `America/Sao_Paulo` para evitar o erro clássico de fuso entre servidor e app.

**IA com limites.** O agente do WhatsApp não decide disponibilidade: ela vem do serviço de agenda. Há guardrail contra prompt injection, cache de perguntas frequentes (que também reduz custo) e contagem de tokens por empresa.

**Operação.** Crons para lembretes, retenção de clientes e relatórios periódicos; CI com EAS Build; backup automático do banco; testes e2e dos fluxos principais.

## O que eu melhoraria (e estou fazendo)

Ser claro sobre as limitações faz parte do trabalho:

- **Testes automatizados dos fluxos de pagamento.** Hoje a cobertura principal é e2e dos fluxos de tela; falta teste de unidade/integração para assinatura inválida, evento duplicado e evento fora de ordem.
- **Funções `SECURITY DEFINER` sem `search_path` fixo.** Estou auditando e corrigindo para evitar sequestro de função por objetos em outros schemas.
- **Histórico de migrations longo (300+).** O plano é consolidar em um snapshot e manter só as novas.
- **Repositório e ambientes.** Migrar de pastas separadas para um repositório com branches (`main` e `develop`) e deploy por ambiente.

## Sobre mim

Pacífico Pereira Borges — desenvolvedor full-stack, vindo de suporte técnico e hardware. Construí o Evolua do zero e faço também o suporte aos clientes.

- LinkedIn: [linkedin.com/in/pacifico-borges](https://linkedin.com/in/pacifico-borges)
- E-mail: borgespereira87@gmail.com
