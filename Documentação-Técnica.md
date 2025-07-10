# 📘 Documentação Técnica – Projeto Kitade

**Versão:** 1.0  
**Data:** 09/07/2025  
**Responsável Técnico:** Adilson Fernandes  
**Equipa Técnica:** UX/UI, Frontend, Backend, QA, DevOps  

---

## 🧭 Visão Geral

**Nome do Projeto:** Kitade  
**Slogan:** O teu dinheiro, do teu jeito  

**Objetivo:**  
Prover uma solução digital de **pagamentos e gestão financeira inclusiva** para o setor informal angolano. Permite que vendedores recebam pagamentos digitais, guardem valores de forma segura e utilizem serviços financeiros **sem conta bancária**, tanto em smartphones quanto em telefones analógicos (USSD).

**Público-alvo:**  
- Zungueiras  
- Mototaxistas  
- Kupapatas  
- População não bancarizada  
- Usuários com baixa literacia digital  

---

## 🛠️ Funcionalidades Principais (MVP)

| Funcionalidade             | Descrição                                                       | Tipo de Utilizador            |
|----------------------------|-----------------------------------------------------------------|--------------------------------|
| **Registo**                | Cadastro via telefone com OTP por SMS                          | Todos                         |
| **Login**                  | Sessão autenticada com número e PIN                             | Todos                         |
| **Geração de QR Code**     | Criar QR único por transação                                    | Todos                         |
| **Geração de Referência**  | Alternativa para quem não tem leitor de QR                     | Todos                         |
| **Histórico de Transações**| Consultar todas as transações                                   | Todos                         |
| **Visualização de Saldo**  | Mostrar saldo atualizado                                       | Todos                         |
| **Modo Offline**           | Operar mesmo com conectividade limitada                        | Todos                         |
| **Integração USSD**        | Menu simplificado em telefones sem internet                    | Telefones básicos             |
| **Interface Simples**      | Design minimalista com ícones e textos acessíveis              | Todos                         |

---

## 🧩 Arquitectura Técnica

[Dispositivos do Utilizador]
├─ App Mobile (React Native)
└─ USSD (Telefones básicos)
↓
[API Gateway / Backend]
└─ Node.js + NestJS
↓
[Base de Dados]
└─ PostgreSQL + Redis
↓
[Painel Web Admin]
└─ React + Tailwind CSS
↓
[Integrações]
└─ Bancos Parceiros / Multicaixa / SMS Provider


---

## 📱 Mobile App

### Framework:
- **React Native**
- Armazenamento local: SQLite ou AsyncStorage

### Telas:
1. Onboarding (Slides educativos)
2. Registo/Login (OTP SMS)
3. Dashboard (Saldo e atalhos)
4. Receber Pagamento (QR Code e Referência)
5. Histórico
6. Perfil/Configurações
7. Ajuda / FAQ

---

## 🔗 Integração USSD

**Principais Ações:**
- Consultar Saldo
- Ver Histórico
- Gerar Referência

**Exemplo de Menu:**

*500#
1 - Ver Saldo
2 - Gerar Referência
3 - Histórico


**Parceria:**
Operadoras móveis (Unitel, Movicel)

---

## 🧠 Regras de Negócio

- Cada utilizador é identificado por número único
- QR Codes e referências têm validade e expiração
- Transações offline são sincronizadas quando houver conexão
- Comissão aplicada apenas em transações entre contas verificadas
- Dados sensíveis são criptografados ponta-a-ponta

---

## ⚙️ Backend/API

**Stack Tecnológico:**
- Node.js + NestJS
- PostgreSQL
- Redis
- Twilio/Parceiro local (SMS)

**Principais Endpoints:**

| Método | Rota                   | Função                                   |
|--------|------------------------|------------------------------------------|
| POST   | `/auth/register`       | Registo de utilizador                    |
| POST   | `/auth/verify`         | Verificação OTP                          |
| GET    | `/user/profile`        | Dados do perfil                          |
| GET    | `/wallet/balance`      | Consultar saldo                          |
| POST   | `/transaction/receive` | Criar referência ou QR                   |
| GET    | `/transaction/history` | Listar transações                        |
| GET    | `/ussd/menu`           | Gerar menu USSD                          |

---

## 🔐 Segurança

- TLS 1.2 nas APIs
- Criptografia AES de dados sensíveis (PIN, tokens)
- Autenticação JWT
- Rate limiting contra abusos
- Monitoramento e logs de auditoria

---

## ⚙️ Deployment & Infraestrutura

- **Mobile:** Google Play e APK direto
- **Backend:** VPS ou Kubernetes (AWS/DigitalOcean)
- **Base de Dados:** PostgreSQL com backups automáticos
- **CI/CD:** GitHub Actions + Docker

---

## ✅ QA e Testes

- Unitários: Jest, React Native Testing Library
- Testes manuais com e sem internet
- Simulação USSD (emuladores e dispositivos reais)
- Beta test com vendedores informais

---

## 📊 Monitorização & Painel Admin

- Painel web com visão de transações
- Alertas de saldo negativo e referências expiradas
- Logs de atividade
- Exportação de relatórios CSV

---

## 🚀 Roadmap Futuro

- Poupança digital
- Microcrédito
- Seguro de saúde
- Painel empresarial
- API pública para parceiros

---

## 📂 Anexos

- Wireframes UX (a criar)
- Diagramas de fluxo de dados
- Termos de uso e política de privacidade
- Manual do utilizador

---

## 🎨 Fluxo de Dados (Visual)


[Cliente Mobile / USSD]
↓
[API Backend]
↓
[Banco Parceiro]


---

## 📄 Considerações Finais

O **Kitade** promove **inclusão financeira real**, com uma solução prática, acessível e segura para o mercado informal angolano.

---

