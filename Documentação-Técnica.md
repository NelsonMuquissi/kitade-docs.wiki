# 📘 Documentação Técnica – Kitade

---

## 🧭 1. Visão Geral do Sistema

**Kitade** é uma plataforma de pagamentos voltada para o setor informal em Angola.

Permite que vendedores **sem conta bancária**:
- Recebam pagamentos digitais (QR Code ou referência).
- Guardem o dinheiro em segurança.
- Realizem levantamentos com agentes.
- Interajam com parceiros financeiros.

### Principais Componentes:
- **App Mobile em React Native**
- **Interface USSD**
- **Backend API**
- **Conta de custódia no Banco Parceiro**
- **Painel Web Admin**
- **Integrações Bancárias e Multicaixa**

---

## 🛠️ 2. Arquitetura do Sistema

[Dispositivos Usuário]
├─ App Mobile (React Native)
└─ USSD (telefones básicos)
↓
[API Gateway / Backend] ↔ [Banco Parceiro / Sistemas Multicaixa]
↓
[Base de Dados + Serviços Internos]
↓
[Dashboard Admin / Financeiro]


### Tecnologias:
- **App Mobile**: React Native (iOS/Android)
- **USSD**: Plataforma Twilio-like
- **Backend/API**: Node.js + Express
- **Banco de Dados**: PostgreSQL + Redis
- **Cache**: Redis
- **Autenticação**: JWT + PIN criptografado
- **Segurança**: TLS 1.2 + AES
- **Admin Web**: React + Material UI
- **Infraestrutura**: AWS ou DigitalOcean

---

## 🔐 3. Fluxos de Transação

### 3.1 Registo de Usuário
1. Inserção do número de telemóvel
2. Recebimento de código OTP (SMS)
3. Definição de PIN de 4 dígitos
4. Criação de perfil digital

---

### 3.2 Receber Pagamento por Referência
1. Gerar referência única (UUID+checksum)
2. Cliente paga via Multicaixa Express / banco
3. Webhook confirma pagamento
4. Backend atualiza saldo e notifica cliente

---

### 3.3 Receber Pagamento via QR Code
1. Gerar QR Code com dados da transação
2. Cliente escaneia no Multicaixa
3. Webhook confirma pagamento
4. Backend atualiza saldo

---

### 3.4 Levantamento no Agente
1. Cliente solicita código de levantamento
2. Apresenta PIN e código ao agente
3. Agente confirma operação
4. Backend atualiza base de dados

---

## 💾 4. Estrutura de Dados (Resumo)

| Tabela        | Campos principais                                                  |
|---------------|--------------------------------------------------------------------|
| `users`       | id, telefone, pin_hash, created_at                                 |
| `wallets`     | user_id, saldo (centavos bigint)                                   |
| `transactions`| tipo, valor, status, timestamps                                    |
| `references`  | id, user_id, valor, estado, created_at                             |
| `qr_codes`    | referencia_id, qr_data, estado, expira_em                          |
| `agent_requests`| user_id, valor, estado                                           |
| `logs`        | eventos de sistema                                                |
| `notifications`| mensagens enviadas                                               |

---

## 🧩 5. Integrações Bancárias

- **Banco Parceiro (conta de custódia)**
  - Receber pagamentos
  - Executar levantamentos via API

- **Multicaixa Express**
  - Leitura de QR / referência
  - Webhooks de confirmação

- **Operadora USSD**
  - Envio e receção de menus
  - Sessões autenticadas

---

## 🔄 6. Cron de Sincronização

Tarefas diárias:
- Reconciliação de entradas e mismatches
- Alertas de saldo negativo
- Relatórios financeiros

---

## 🎯 7. Segurança & Conformidade

- TLS 1.2 em todas as comunicações
- Criptografia AES dos dados sensíveis
- PIN criptografado
- Logs de auditoria completos
- Separação dos dados por usuário
- MFA para painel administrativo
- Conformidade com GDPR / Lei Angolana de Proteção de Dados

---

## 🧪 8. Fluxo de Desenvolvimento

| Etapa             | Atividades Principais                                        |
|-------------------|--------------------------------------------------------------|
| **Requisitos**    | Workshops com vendedores informais                          |
| **Prototipagem**  | UI/UX e validação com usuários reais                        |
| **Desenvolvimento MVP** | App React Native, USSD, Backend, integrações banco       |
| **Testes Internos** | Unitários, API, performance, segurança                     |
| **Piloto**        | 50–100 vendedores em Luanda                                  |
| **Deploy Beta**   | Rollout inicial com suporte local                            |
| **Escala**        | Expansão nacional e novas features                           |

---

## 📊 9. Monitorização & Dashboard

- Painel Admin Web:
  - Visão geral das transações
  - Logs de acesso e eventos
  - Alertas automáticos
  - Relatórios em CSV

---

## 🚀 10. Roadmap Futuro

- **Funcionalidades**:
  - Poupança digital
  - Microcrédito
  - Seguros

- **Expansão**:
  - Cooperativas e bancos parceiros
  - Internacionalização

---

## 🛡️ 11. Considerações Regulatórias

- Mapeamento legal para serviços de pagamento
- Licenças do Banco Nacional de Angola
- Documentação prévia ao piloto

---

## 📎 12. Anexos Técnicos

- Diagramas de sequência (registo, pagamentos, levantamento)
- Definição completa das APIs REST
- Especificação QR Code
- Mapa de erros e mensagens
- Especificação USSD

---

