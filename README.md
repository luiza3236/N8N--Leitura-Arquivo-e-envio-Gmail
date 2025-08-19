# 📊 Automação de Processos com n8n | Google Sheets + API + IA + Gmail

Este projeto demonstra como utilizei o **n8n** para automatizar a leitura de dados em planilhas do Google Sheets, realizar requisições HTTP, processar o conteúdo em HTML, aplicar transformações e, por fim, gerar respostas com IA e enviar notificações automáticas por e-mail.

---

## 🔄 Fluxo da Automação
O workflow é composto pelas seguintes etapas:

1. **Schedule Trigger** – define os horários de execução automática do fluxo.  
2. **Google Sheets** – realiza a leitura de dados em uma planilha hospedada no Google Drive.  
3. **HTTP Request** – faz requisições para uma API externa e obtém informações complementares.  
4. **HTML** – extrai e trata o conteúdo retornado em formato HTML.  
5. **Edit Fields** – transforma e organiza os dados para o próximo passo.  
6. **Message Model (IA)** – gera respostas inteligentes utilizando modelos de linguagem.  
7. **Gmail** – envia automaticamente mensagens personalizadas com os resultados.

---

## 📸 Screenshot
Exemplo visual do fluxo construído no n8n:

<img width="1660" height="846" alt="image" src="https://github.com/user-attachments/assets/f82c4d67-5639-4f75-9fb8-207453a13f8f" />

https://lulisboa32.app.n8n.cloud/workflow/wGvml5ZFGjuPjNvz
---

## 🚀 Tecnologias Utilizadas
- [n8n](https://n8n.io/) – ferramenta de automação e orquestração  
- Google Sheets API  
- Gmail API  
- Modelos de IA para enriquecimento de dados  

---

## 🌟 Benefícios da Automação
- Eliminação de tarefas manuais repetitivas  
- Integração entre diferentes serviços sem necessidade de código extenso  
- Escalabilidade: o fluxo pode ser facilmente adaptado para outros cenários (financeiros, comerciais ou de atendimento ao cliente)  
- Agilidade no envio de relatórios e alertas em tempo real  

---

## 💼 Caso de Uso Real
Imagine uma equipe financeira que precisa diariamente extrair informações de planilhas, enriquecer os dados via API e enviar relatórios para clientes ou gestores.  
Com este fluxo no **n8n**, todo o processo acontece automaticamente:  

- Os dados são lidos da planilha  
- Tratados e complementados via API  
- Organizados e enriquecidos por IA  
- Enviados por e-mail no formato correto  

Resultado: **mais tempo para análise estratégica, menos tempo gasto em tarefas operacionais**.

---

## 📂 Estrutura do Repositório
