## 📦 Componentes Principais <br>
🔵 **Entrada 1 — Frontend (tempo real)**
1. API Gateway (REST) recebe pedido
2. Lambda de Pré-Validação valida estrutura básica
3. Envia para a SQS FIFO: Pedidos (mantém ordem)
4. Lambda de Validação Profunda consome da fila
5. Se ok, publica no EventBridge (Custom Bus)
6. EventBridge direciona eventos para filas específicas (ex: Altera Pedido, Cancela Pedido)
7. Outras Lambdas processam e armazenam no DynamoDB principal

🟢 **Entrada 2 — S3 (lote/batch)**
1. Arquivos JSON são enviados para um bucket S3
2. Um evento dispara a Lambda de Validação de Lote.
3. Lambda:
* ✅ Valida os dados
* 🟥 Em caso de erro: envia para SNS (notificação)
* 📥 Se OK:
    * Grava o histórico no DynamoDB Histórico
    * Envia para a mesma SQS FIFO de pedidos (seguindo o mesmo fluxo da entrada 1)

***

📥 Fila Principal
* SQS FIFO: Pedidos
  * com DLQ (SQS DLQ FIFO: Pedidos)
* Lambda envia para EventBridge

***

🔁 Processamento Assíncrono
* EventBridge (Custom Event Bus)
  * Dispara para SQS:
    * Cancela Pedido → Lambda
    * Altera Pedido → Lambda
    * Pedidos Pendentes → Lambda
      * Com DLQs associadas para cada fila (SQS DLQ...)

***

🗃️ Persistência
* Lambda final insere no:
  * DynamoDB (pedido)

***

## 🧱 CloudFormation vs AWS CDK – Qual é melhor pra você começar?

Comparativo | CloudFormation (YAML/JSON) | AWS CDK (TypeScript/Python)
--- | :---: | :---:
🧠 **Curva de aprendizado** | Baixa (é só YAML) | Média (exige linguagem de programação)
🧰 **Complexidade inicial** | Mais simples | Mais poderoso, mas mais complexo
🔄 **Reutilização / Modularização** | Limitada | Excelente
🧪 **Testes / Incrementos** | Sim | Sim
🧩 **Integra com GitHub Actions facilmente** | Sim | Sim
