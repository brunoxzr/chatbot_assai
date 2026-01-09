# 🤖 Conecta Assaí — Chatbot Oficial do Município

<p align="center">
  <img src="https://img.shields.io/badge/Status-Em%20Produção-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/WhatsApp-Bot-25D366?style=for-the-badge&logo=whatsapp&logoColor=white">
  <img src="https://img.shields.io/badge/IA-Gemini-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white">
</p>

<p align="center">
  <strong>Assistente virtual oficial do Gov.Assaí</strong><br>
  Orientação inteligente ao cidadão via WhatsApp, com dados oficiais e navegação estruturada de serviços públicos.
</p>

---

## 🌐 Visão Geral

O **Conecta Assaí** é um **chatbot institucional** desenvolvido para a Prefeitura Municipal de Assaí-PR, integrado ao **WhatsApp**, com o objetivo de facilitar o acesso da população aos serviços públicos municipais.

Ele combina:

* Navegação estruturada por serviços públicos
* Busca inteligente em base local
* IA generativa com regras institucionais rígidas
* Linguagem simples, segura e objetiva

---

## 🧠 Tecnologias Utilizadas

| Camada         | Tecnologia                           |
| -------------- | ------------------------------------ |
| Bot WhatsApp   | whatsapp-web.js                      |
| IA Generativa  | Google Gemini (gemini-1.5-flash)     |
| Backend        | Node.js                              |
| Banco de Dados | PostgreSQL                           |
| API Interna    | Express                              |
| Autenticação   | LocalAuth                            |
| Segurança      | Prompt seguro + controle de contexto |

---

## 🧭 Funcionalidades

### 📌 Menu Guiado

* Navegação por **Grupos → Categorias → Serviços**
* Interface baseada em números (acessível a qualquer público)

### 🔎 Busca Inteligente

* Busca por termos livres
* Resultados organizados com hierarquia institucional

### 🤖 IA Institucional

* Respostas baseadas exclusivamente em **fontes oficiais**
* Nunca inventa dados
* Informa quando algo está desatualizado ou incerto
* Sempre indica site oficial ou telefone

### 🛡️ Segurança e Confiabilidade

* Não acessa dados pessoais
* Não expõe rotas administrativas
* Proteção contra *prompt injection*
* Limite de contexto para evitar vazamento de informação

---

## 🧩 Arquitetura

```text
WhatsApp
   │
   ▼
Conecta Assaí Bot
   │
   ├── Navegação (PostgreSQL)
   │     ├── Grupos
   │     ├── Categorias
   │     └── Serviços
   │
   ├── IA Gemini
   │     └── Prompt institucional seguro
   │
   └── Resposta ao cidadão
```

---

## 🗄️ Estrutura do Banco de Dados

```text
grupo_de_servicos
├── id
├── nome
├── emoji

categoria_de_servicos
├── id
├── nome
├── emoji
├── id_grupo

servicos
├── id
├── nome
├── link
├── id_categoria
```

---

## ⚙️ Variáveis de Ambiente

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=senha
DB_DATABASE=gov_assai

GEMINI_API_KEY=sua_chave_google
```

---

## 🚀 Como Executar

### 1️⃣ Instalar dependências

```bash
npm install
```

### 2️⃣ Iniciar o bot

```bash
node index.js
```

### 3️⃣ Conectar ao WhatsApp

* O QR Code será exibido no terminal
* Escaneie com o WhatsApp Web
* Bot pronto para uso

---

## 🧪 Exemplos de Uso

* `menu` → volta ao menu principal
* `1` → navega por serviços
* `IPTU` → busca direta
* Perguntas livres → resposta via IA institucional

---

## 🏛️ Contexto Institucional

* **Município:** Assaí / PR
* **Órgão:** Prefeitura Municipal de Assaí
* **Plataforma:** Gov.Assaí
* **Site Oficial:** [https://assai.pr.gov.br](https://assai.pr.gov.br)
* **Portal Gov:** [https://gov.assai.pr.gov.br](https://gov.assai.pr.gov.br)
* **Transparência:** [https://transparencia.betha.cloud/#/yyGw8hIiYdv6bs-avrzVUg==](https://transparencia.betha.cloud/#/yyGw8hIiYdv6bs-avrzVUg==)

---

## 📜 Licença

Projeto institucional de uso público e educacional.

Desenvolvido para modernização do atendimento digital do município de Assaí-PR.
