Welcome to the club-subscriptions-api wiki!
# 📄 Product Requirements Document (PRD)

## Projeto: Club Subscriptions API

**Repositório:** `club-subscriptions-api`  
**Data:** 08/05/2025

---

## 🧭 Visão Geral

A **Club Subscriptions API** é uma API RESTful que gerencia um clube de assinaturas digitais. O principal fluxo consiste em permitir que um usuário realize um pagamento, e assim que o pagamento for confirmado, ele receba automaticamente um e-mail com o conteúdo contratado.

---

## 🎯 Objetivos

- Automatizar o fluxo de compra e entrega de conteúdo.
- Confirmar pagamento via integração com gateway.
- Enviar e-mail de confirmação com conteúdo ao usuário.
- Registrar e expor informações de assinaturas para administração.

---

## 👥 Tipos de Usuário

### 1. Usuário Assinante

- Realiza pagamento
- Recebe conteúdo por e-mail
- (Opcional) Acessa painel de histórico

### 2. Administrador (opcional)

- Cria/edita/exclui planos
- Consulta métricas e dados de usuários

---

## 🔄 Fluxo do Usuário

1. Usuário escolhe um plano no frontend.
2. Realiza o pagamento via gateway (ex: Stripe, Pagar.me).
3. API recebe webhook de confirmação do pagamento.
4. API envia e-mail automático com o conteúdo adquirido.
5. (Opcional) Usuário pode visualizar histórico de assinaturas.

---

## ⚙️ Funcionalidades

### 1. Autenticação

- Cadastro e login com e-mail/senha (JWT)
- Middleware de autorização

### 2. Gestão de Planos

- Listar planos disponíveis
- Criar/editar/excluir planos (admin)
- Associar conteúdo a cada plano

### 3. Integração com Pagamento

- Criar link de checkout
- Receber webhooks de pagamento aprovado
- Registrar transação e status

### 4. Entrega de Conteúdo

- Enviar e-mail de confirmação com link, anexo ou texto
- Armazenar registros de entrega por usuário

### 5. Painel do Usuário

- Visualizar assinaturas e status
- Histórico de compras
- Cancelamento (caso de planos recorrentes)

---

## 🛠️ Tecnologias Sugeridas

- **Backend:** Node.js + TypeScript (NestJS ou Express)
- **Banco de Dados:** PostgreSQL ou MongoDB
- **Pagamentos:** Stripe, MercadoPago ou Pagar.me
- **E-mails:** Resend, SendGrid ou Nodemailer
- **Deploy:** Vercel, Railway, Render ou VPS

---

## 📬 Modelo de E-mail

**Assunto:** 🎁 Seu conteúdo exclusivo chegou!

**Corpo:**
Olá, [Nome]!

Obrigado pela sua assinatura. Seu conteúdo já está disponível:

👉 [Link para o conteúdo]

Se precisar de algo, estamos por aqui.
Equipe Club Subscriptions

---

## 📈 Métricas (Admin)

- Total de pagamentos confirmados
- Receita total por plano
- Lista de e-mails enviados
- Assinaturas ativas x canceladas

---

## 🔒 Segurança

- Proteção com JWT
- Webhooks verificados com chave secreta
- Validação de dados com DTOs

---

## 🗂️ Estrutura de Diretórios (sugestão NestJS)

src/
├── auth/
├── users/
├── plans/
├── subscriptions/
├── payments/
├── emails/
├── common/
└── main.ts