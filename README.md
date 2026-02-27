👁️ Controle de Presença Inteligente por Visão Computacional

Sistema de controle de acesso e registro de presença para obras utilizando reconhecimento facial.
O objetivo é garantir que apenas trabalhadores cadastrados tenham entrada validada, automatizando o ponto e gerando alertas para acessos não autorizados.

🎯 Objetivo do Projeto

Construtoras que trabalham com mão de obra terceirizada frequentemente enfrentam dificuldades para controlar quem realmente está presente na obra.
Este projeto propõe uma solução baseada em visão computacional que:

identifica pessoas na entrada da obra

valida cadastro de trabalhadores

registra presença automaticamente

gera alertas para pessoas não cadastradas

integra dados com processos operacionais (ex.: alimentação, folha)

🧱 Arquitetura Geral

O sistema é dividido em quatro componentes principais:

🎥 Captura

Câmera posicionada na entrada da obra

Responsável por capturar imagens/frames de entrada

🧠 Visão Computacional

Detecção facial

Extração de embeddings

Comparação com base cadastrada

🗄️ Backend

Cadastro de trabalhadores

Armazenamento de embeddings

Registro de presença

Geração de alertas

📱 Notificação

Envio de foto e alerta quando pessoa não cadastrada é detectada

Integração com WhatsApp ou outros canais

🔄 Fluxo do Sistema

Pessoa entra no campo de visão da câmera

Sistema detecta rosto

Embedding facial é gerado

Comparação com base cadastrada

Decisão:

✅ Reconhecido → registra presença

⚠️ Não reconhecido → salva imagem + envia alerta

🧑‍💻 Equipes
🌐 Web

Responsável por interface, cadastro e visualização operacional.

Estrutura de telas

Dashboard de entradas

Alertas

Controle de permissões

📊 Dados / Visão Computacional

Responsável pelo pipeline de reconhecimento e estruturação de dados.

Processamento de imagens

Embeddings faciais

Banco de dados

Integração com backend