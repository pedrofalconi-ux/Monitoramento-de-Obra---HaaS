# 👁️ Controle de Presença Inteligente por Visão Computacional

Sistema de controle de acesso e registro de presença para obras utilizando **reconhecimento facial**.
O objetivo é garantir que apenas trabalhadores cadastrados tenham entrada validada, automatizando o ponto e gerando alertas para acessos não autorizados.

---

## 🎯 Objetivo do Projeto

Construtoras que trabalham com mão de obra terceirizada frequentemente enfrentam dificuldades para controlar quem realmente está presente na obra.
Este projeto propõe uma solução baseada em visão computacional que:

* identifica pessoas na entrada da obra
* valida cadastro de trabalhadores
* registra presença automaticamente
* gera alertas para pessoas não cadastradas
* integra dados com processos operacionais (ex.: alimentação, folha)

---

## 🧱 Arquitetura Geral

O sistema é dividido em quatro componentes principais:

### 🎥 Captura

* Câmera posicionada na entrada da obra
* Responsável por capturar imagens/frames de entrada

### 🧠 Visão Computacional

* Detecção facial
* Extração de embeddings
* Comparação com base cadastrada

### 🗄️ Backend

* Cadastro de trabalhadores
* Armazenamento de embeddings
* Registro de presença
* Geração de alertas

### 📱 Notificação

* Envio de foto e alerta quando pessoa não cadastrada é detectada
* Integração com WhatsApp ou outros canais

---

## 🔄 Fluxo do Sistema

1. Pessoa entra no campo de visão da câmera
2. Sistema detecta rosto
3. Embedding facial é gerado
4. Comparação com base cadastrada
5. Decisão:

* ✅ Reconhecido → registra presença
* ⚠️ Não reconhecido → salva imagem + envia alerta

---

## 🧑‍💻 Equipes

### 🌐 Web

Responsável por interface, cadastro e visualização operacional.

* Estrutura de telas
* Dashboard de entradas
* Alertas
* Controle de permissões

### 📊 Dados / Visão Computacional

Responsável pelo pipeline de reconhecimento e estruturação de dados.

* Processamento de imagens
* Embeddings faciais
* Banco de dados
* Integração com backend

---

## 🧪 Fase Atual

Fase 1 — Descoberta e Arquitetura

* Estudo do estado da arte em reconhecimento facial
* Definição do fluxo operacional
* Desenho da arquitetura conceitual
* Levantamento de requisitos técnicos

Objetivo da fase: **viabilizar uma prova de conceito funcional.**

---

## 🚀 Próxima Meta (POC)

Primeira demonstração esperada:

* Cadastro de uma pessoa
* Captura pela câmera
* Reconhecimento facial
* Registro de entrada
* Alerta para pessoa desconhecida

---

## ⚠️ Desafios Técnicos

* Iluminação em obra
* Uso de EPI (capacete, óculos)
* Qualidade das fotos de cadastro
* Latência de reconhecimento
* Privacidade e LGPD

---

## 🛠️ Tecnologias em Avaliação

* Python
* OpenCV
* InsightFace / FaceNet / DeepFace
* MongoDB / Postgres
* Angular
* API REST
* WhatsApp Business API

---

## 📌 Visão de Produto

O sistema foi concebido para iniciar como solução para obras, mas com potencial de expansão para:

* controle de acesso industrial
* portarias inteligentes
* fábricas
* SaaS de presença por reconhecimento facial

---

## 📄 Status

🟡 Em desenvolvimento — fase de pesquisa e definição técnica.

---

## 🤝 Organização

* Documentação e decisões: Notion
* Comunicação: Grupo oficial do projeto
* Repositório: este projeto

---

## 📬 Contato

Projeto desenvolvido pelo time Connecta em parceria com a Brascon.
"# Portifolio" 
