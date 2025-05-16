📦 Componentes Principais <br>
🟣 Entrada do Sistema
* Usuários → API Gateway REST
* Lambda "Pré Validação"
   ↳ Envia para SQS FIFO: Pedidos

***

📥 Fila Principal
* SQS FIFO: Pedidos
  * com DLQ (SQS DLQ FIFO: Pedidos)
* Lambda: Validação de Arquivos (duas instâncias no diagrama, talvez apenas visualmente)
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
  * DynamoDB (arquivo histórico)

***

🧾 Fluxo de Arquivo
* Bucket S3: Data Lake
  * Notificação envia para:
    * SQS: Arquivos JSON (com DLQ)
    * Lambda: Validação de Arquivos
      * Envia para:
        * SNS: Notificação de Erro
        * DynamoDB
        * S3


***

<h2 data-start="655" data-end="720" class="">🧱 CloudFormation vs AWS CDK – Qual é melhor pra você começar?</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Comparativo | CloudFormation (YAML/JSON) | AWS CDK (TypeScript/Python)
-- | -- | --
🧠 Curva de aprendizado | Baixa (é só YAML) | Média (exige linguagem de programação)
🧰 Complexidade inicial | Mais simples | Mais poderoso, mas mais complexo
🔄 Reutilização / Modularização | Limitada | Excelente
🧪 Testes / Incrementos | Sim | Sim
🧩 Integra com GitHub Actions facilmente | Sim | Sim

</div></div>