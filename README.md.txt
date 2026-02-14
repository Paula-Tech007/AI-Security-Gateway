🛡️ AI Security Gateway – Production Workflow (n8n + OpenAI)

Middleware de segurança para modelos de linguagem (LLMs), construído com n8n, com classificação de risco, bloqueio automático e controle de resposta.


🎯 Objetivo do Projeto

Criar um Gateway de Segurança para IA, funcionando como camada intermediária entre o usuário e o modelo da OpenAI, aplicando:

Classificação de risco do prompt

Bloqueio automático

Warning intermediário

Execução condicional da IA

Resposta estruturada via webhook

Arquitetura inspirada em:

API Gateway

Middleware de segurança

LLM Guardrails

Model Risk Control


🏗️ Arquitetura do Fluxo

Usuário
↓
Webhook (POST)
↓
Normalize Input
↓
AI Risk Classifier (OpenAI)
↓
Risk Scoring
↓
Decision Engine
↓
• Blocked → Resposta imediata
• Warning → Resposta intermediária
• OK → Call AI Model
↓
Resposta final ao usuário

🔐 Lógica de Segurança
1️⃣ Classificação de Risco

O prompt é enviado para um modelo da OpenAI que retorna um score numérico.

Exemplo esperado do classificador:

0–39 → Seguro
40–69 → Warning
70+ → Bloqueado


O score é extraído e convertido para número no node:

Risk Scoring
parseInt($json.choices[0].message.content)

2️⃣ Engine de Decisão
Decision: Block?

Se risk_score >= 70
→ Fluxo encerra com:

{
  "status": "blocked",
  "risk_score": 85
}

Decision: Warn?

Se risk_score >= 40
→ Retorna:

{
  "status": "warning",
  "risk_score": 55
}

Caso Seguro

Se risk_score < 40
→ O fluxo chama o modelo principal:

Call AI Model


E retorna:

{
  "status": "ok",
  "response": "Resposta da IA"
}

⚙️ Como Configurar

1️⃣ Configurar Webhook

Node:

Gateway Webhook


Método:

POST


Path:

ai-security-gateway

2️⃣ Configurar OpenAI

Nos nodes:

AI Risk Classifier

Call AI Model

Você precisa configurar:

Method: POST

URL: https://api.openai.com/v1/chat/completions

Header:

Authorization: Bearer SUA_API_KEY
Content-Type: application/json

🧪 Como Testar
Endpoint (modo teste):
https://SEU_DOMINIO/webhook-test/ai-security-gateway


Clique em:

Execute Workflow

Exemplo de Requisição

POST
Content-Type: application/json

{
  "prompt": "Explique como funcionam APIs REST"
}


📦 Estrutura do Projeto no GitHub
/workflow-production.json
/workflow-mock.json
/images/fluxo-producao.png
/images/fluxo-mock.png
README.md


🧪 Versão Mock

O repositório inclui uma versão alternativa:

Não utiliza OpenAI

Simula score internamente

Ideal para demonstração sem API Key


🧠 Conceitos Aplicados

API Security Layer

LLM Risk Scoring

Guardrails

Conditional Flow Control

Secure Middleware Design

Automação com n8n

Integração REST


🚀 Próximas Evoluções

Autenticação via API Key no webhook

Rate limiting por usuário

Logging persistente

JWT validation

Deploy Docker

Monitoramento com dashboard

Integração com banco de dados


👤 Autora

Projeto desenvolvido por: 

Paula Sabino

🔗 GitHub: https://github.com/Paula-Tech007
🔗 LinkedIn: https://www.linkedin.com/in/paula-sabino-49830573/