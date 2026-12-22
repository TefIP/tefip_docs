# Primeira venda com cobrança

Roteiro do início ao fim: mostrar a venda na tela do terminal, cobrar e encerrar. Antes de começar, siga os [Primeiros Passos](getting-started.md). Para testar sem cobrar de verdade, use o [emulador](emulator.md).

A venda e a cobrança são independentes. As rotas `/sale` só atualizam a tela do terminal, e quem cobra é `POST /transaction`. O seu sistema continua sendo o registro da venda.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](comportamento.md#autenticacao-da-api).

Os exemplos usam cURL. Cada página da [referência da API](api/transaction.md) traz as mesmas chamadas nas outras linguagens.

---

## 1. Abrir a venda

```bash
curl -u admin:1234 \
     -H "Content-Type: application/json" \
     -X POST http://localhost:9050/sale \
     -d '{}'
```

Só pode existir uma venda aberta. Se houver outra, a resposta é `409`. Veja [POST /sale](api/sale.md#post-sale).

---

## 2. Adicionar os itens

Envie um item por vez. O `total` de cada item é calculado pelo seu sistema.

```bash
curl -u admin:1234 \
     -H "Content-Type: application/json" \
     -X POST http://localhost:9050/sale/item \
     -d '{"id":"item-1","code":"789","description":"Cafe","quantity":2,"unitPrice":7.50,"total":15.00}'
```

Veja [POST /sale/item](api/sale.md#post-saleitem).

---

## 3. Guardar a referência e cobrar

Antes de enviar a cobrança, grave no seu sistema o `referenceId`, o valor e a modalidade junto ao pedido. Use uma referência nova para cada cobrança.

```bash
curl -u admin:1234 \
     -H "Content-Type: application/json" \
     -X POST http://localhost:9050/transaction \
     -d '{"tPag":"17","amount":15.00,"referenceId":"PEDIDO-1001"}'
```

A resposta só chega quando o cliente conclui o pagamento no terminal. Enquanto isso, as rotas de venda, transação, impressão, visor e pergunta respondem `503`. Veja [Servidor ocupado](comportamento.md#servidor-ocupado).

---

## 4. Tratar a resposta

| Resposta | O que significa | O que fazer |
|----------|-----------------|-------------|
| `200` | Cobrança aprovada | Guarde `nsu`, `cAut` e `txid` e siga para o passo 5 |
| `400` | Requisição inválida; nada foi cobrado | Corrija o corpo e envie de novo |
| `401` | Credenciais ausentes ou incorretas; nada foi cobrado | Confira usuário e senha |
| `403` com `ReferenceId já existe` | Já há uma transação gravada com essa referência | Consulte a referência antes de decidir |
| `403` com outra mensagem | Pagamento recusado ou cancelado | Mantenha o pedido em aberto. Uma nova cobrança usa um novo `referenceId` |
| `503` com `code` `503` e mensagem de ocupado ou de segundo plano | O próprio terminal recusou; nada foi cobrado | Aguarde ou abra o app e envie de novo |
| `408`, qualquer outro `5xx`, tempo esgotado ou conexão perdida | Resultado desconhecido | Siga [Se a resposta se perder](#se-a-resposta-se-perder) |

---

## 5. Informar o pagamento e finalizar

Depois da aprovação, mostre o pagamento na tela e encerre a venda.

```bash
curl -u admin:1234 \
     -H "Content-Type: application/json" \
     -X POST http://localhost:9050/sale/payment \
     -d '{"id":"pgto-1","tPag":"17","value":15.00}'

curl -u admin:1234 \
     -H "Content-Type: application/json" \
     -X POST http://localhost:9050/sale/finalize \
     -d '{"message":"Obrigado!"}'
```

Veja [POST /sale/payment](api/sale.md#post-salepayment) e [POST /sale/finalize](api/sale.md#post-salefinalize).

---

## Se a resposta se perder

Não envie a cobrança de novo. Mantenha o pedido pendente, aguarde o terminal ficar livre e consulte a referência:

```bash
curl -u admin:1234 \
     http://localhost:9050/transaction/PEDIDO-1001
```

- Se a transação aparecer, confira o valor, o tipo e `transactionStatus`. Com `paid`, siga para o passo 5.
- Se a consulta falhar, responder `404` ou mostrar um estado inconclusivo, confirme no terminal ou na adquirente. O terminal grava a transação depois da resposta da adquirente, então um `404` não prova que não houve cobrança.

---

## Desistência depois do pagamento

Estorne a cobrança. Com o estorno confirmado, cancele a venda se ela ainda estiver aberta; depois do `finalize`, `/sale/cancel` responde `404`.

```bash
curl -u admin:1234 \
     -X POST http://localhost:9050/transaction/PEDIDO-1001/reversal

curl -u admin:1234 \
     -H "Content-Type: application/json" \
     -X POST http://localhost:9050/sale/cancel \
     -d '{}'
```

Se o resultado do estorno ficar desconhecido, consulte a mesma referência e verifique se a transação consta como `cancelled` antes de tentar de novo. Veja [Estorno](api/transaction.md#post-transactionreferenceidreversal).
