# MODAFLEX - Arquitetura AWS Serverless

Este projeto apresenta a arquitetura **serverless** da aplicação MODAFLEX, construída sobre serviços da **Amazon Web Services (AWS)**.  
O objetivo é demonstrar como integrar diferentes componentes da AWS para criar uma solução escalável, segura e de baixo custo.

---

## 🚀 Visão Geral

A aplicação é composta por:
- **Front-end**: Web App (React) e Mobile App (React Native).
- **Back-end**: API REST gerenciada pelo API Gateway e funções Lambda.
- **Banco de Dados**: DynamoDB (NoSQL).
- **Autenticação e Segurança**: Cognito, IAM, WAF, KMS.
- **Monitoramento**: CloudWatch e X-Ray.
- **Entrega de Conteúdo**: CloudFront + S3.
- **Pagamentos**: Integração com Stripe.

---

## 🗂️ Arquitetura

Fluxo principal:
1. Usuários acessam via Web/Mobile.
2. CloudFront distribui conteúdo e aplica WAF.
3. Cognito autentica usuários.
4. API Gateway recebe requisições e aciona Lambda.
5. Lambda processa lógica e interage com DynamoDB e Stripe.
6. CloudWatch e X-Ray monitoram desempenho.
7. IAM e KMS garantem segurança e criptografia.

---

## ✅ Benefícios

- 100% Serverless  
- Escalabilidade automática  
- Pagamento sob demanda (pay-per-use)  
- Segurança nativa da AWS  

---

## 📊 Diagrama

O diagrama da arquitetura está disponível na pasta `/docs/diagramas`.

---

## 🔧 Tecnologias Utilizadas

- **AWS CloudFront**
- **AWS WAF**
- **AWS Cognito**
- **AWS API Gateway**
- **AWS Lambda**
- **AWS S3**
- **AWS DynamoDB**
- **AWS CloudWatch**
- **AWS X-Ray**
- **AWS IAM**
- **AWS KMS**
- **Stripe**

---

## 📌 Como Executar

Este repositório contém apenas a documentação e diagramas da arquitetura.  
Para executar a aplicação, é necessário provisionar os serviços na AWS e configurar o front-end React.

---

## 👨‍💻 Autor

Projeto desenvolvido por ** Leoneogmes coelho ** como parte dos estudos de **AWS Cloud Practitioner**.


05/02/2026
