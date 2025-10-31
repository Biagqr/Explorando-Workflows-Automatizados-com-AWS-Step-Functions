# Workflow Automatizado com AWS Step Functions

## 📌 Objetivo
Este projeto demonstra a criação de um **workflow automatizado** utilizando **AWS Step Functions** para orquestrar diversos serviços AWS (Lambda, SQS, SNS, DynamoDB).  
O exemplo implementado simula o **processamento de pedidos de e-commerce**, garantindo validação, armazenamento e notificações automáticas.

---

## 🛠 Serviços Utilizados
| Serviço | Função |
|---------|-------|
| **AWS Step Functions** | Orquestra o workflow e decisões lógicas. |
| **AWS Lambda** | Valida os pedidos recebidos. |
| **Amazon SQS** | Gerencia filas de pedidos pendentes e inválidos. |
| **Amazon SNS** | Envia notificações para clientes. |
| **Amazon DynamoDB** | Armazena informações dos pedidos. |

---

## 📂 Estrutura do Repositório
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/6c5526a0-a07a-4ae7-9f01-8923a2de18a7" />

---

## 📝 Funcionamento do Workflow

**Fluxo de Processamento:**
1. Pedido chega na fila **PedidosPendentes** (SQS).
2. Step Function chama a Lambda `ValidarPedido`.
3. Lambda avalia se o pedido é válido:
   - ✅ Válido → Salva no **DynamoDB** → Notifica o cliente via **SNS**.
   - ❌ Inválido → Envia para fila **PedidosInvalidos** (SQS).

**Decisão no Step Functions:**
- Estado `Choice` avalia o status do pedido (`válido` ou `inválido`) e direciona para o próximo passo adequado.

---

## ⚙️ Como Testar

1. **Clonar o repositório**
```bash

def lambda_handler(event, context):
    """
    Lambda para validar pedidos recebidos.
    """

    pedido = event.get('pedido', {})
    
    # Validação simples: pedido deve ter valor > 0
    if pedido.get('valor', 0) > 0:
        return {
            "status": "válido",
            "pedido": pedido
        }
    else:
        return {
            "status": "inválido",
            "pedido": pedido
        }

{
  "Comment": "Workflow de processamento de pedidos",
  "StartAt": "ValidarPedido",
  "States": {
    "ValidarPedido": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:ValidarPedido",
      "Next": "PedidoValido?"
    },
    "PedidoValido?": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.status",
          "StringEquals": "válido",
          "Next": "SalvarNoDynamoDB"
        }
      ],
      "Default": "EnviarFilaErro"
    },
    "SalvarNoDynamoDB": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:putItem",
      "Parameters": {
        "TableName": "Pedidos",
        "Item": {
          "pedido_id": { "S.$": "$.pedido.id" },
          "valor": { "N.$": "$.pedido.valor" }
        }
      },
      "Next": "NotificarCliente"
    },
    "NotificarCliente": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:REGION:ACCOUNT_ID:NotificacoesPedidos",
        "Message.$": "$.pedido.id"
      },
      "End": true
    },
    "EnviarFilaErro": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sqs:sendMessage",
      "Parameters": {
        "QueueUrl": "https://sqs.REGION.amazonaws.com/ACCOUNT_ID/PedidosInvalidos",
        "MessageBody.$": "$.pedido.id"
      },
      "End": true
    }
  }
}


