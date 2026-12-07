# Comportamento do Servidor

Esta página descreve como o TEF IP se comporta em situações que afetam diretamente a sua integração. Leia antes de implementar os endpoints — as decisões aqui (especialmente sobre `referenceId` e o comportamento de servidor ocupado) determinam se sua integração vai funcionar corretamente em produção.

!!! danger "Leitura obrigatória antes de integrar"
    Guarde a referência da transação para consultar ou solicitar estorno e trate o `503` de servidor ocupado ou app em segundo plano.

---

## Fluxo de uma transação

Ao enviar um pagamento, o TEF IP repassa o comando ao terminal, que interage diretamente com o portador do cartão ou exibe o QR Code do PIX. A resposta do servidor só chega quando o pagamento é **aprovado, recusado ou cancelado** — o que pode levar vários segundos dependendo da rede e do adquirente.

Durante esse tempo o servidor fica bloqueado: nenhuma outra operação pode ser enviada até a transação ser concluída.

**Sequência:**

1. PDV envia `POST /transaction`
2. TEF IP repassa ao terminal do adquirente
3. Terminal processa (cliente insere cartão, digita senha, confirma PIX…)
4. TEF IP retorna a resposta ao PDV
5. PDV pode enviar a próxima operação

!!! tip "Tempo de resposta"
    Dimensione o timeout do seu cliente HTTP para pelo menos 60 segundos — transações com cartão físico dependem da interação do cliente no terminal.

---

## Identificação de transações

Para consultar ou estornar uma transação depois, você precisa de um **identificador** que ligue o seu sistema ao TEF IP. Esse identificador — chamado de `referenceId` — é informado pelo PDV no momento do pagamento.

Use uma referência única do seu sistema, como o número do pedido ou o UUID da venda. O TEF IP registra essa referência no histórico. Se o PDV omitir o campo, o TEF IP usa o NSU da adquirente ou gera um UUID quando o NSU está vazio ou ausente. O histórico em `GET /transaction` expõe a referência registrada.

---

## Fluxo de uma venda

Uma venda é uma **sessão aberta** que agrega itens e formas de pagamento antes de ser consolidada. Apenas uma venda pode estar ativa por vez — tentar abrir uma segunda enquanto há uma em aberto retorna `409`.

!!! info "Venda e transação são independentes"
    A venda registra **o quê** foi vendido e **como** foi pago — mas não processa o pagamento financeiro. O débito no cartão ou PIX é feito separadamente via `POST /transaction`.

Veja o [ciclo de vida completo e os endpoints de venda](api/sale.md)

---

## Cancelamento de item vs. exclusão

Ao remover um item de uma venda em aberto, você tem duas opções com comportamentos distintos:

| Ação | Resultado |
|------|-----------|
| Excluir o item | Item removido permanentemente — não aparece no cupom/NF |
| Cancelar o item | Item mantido no histórico como cancelado — consta no cupom/NF com status cancelado |

Use o cancelamento quando o item precisar aparecer no documento fiscal mesmo sem ser cobrado. Use a exclusão quando o item foi adicionado por engano e não deve constar em nenhum documento.

---

## Coleta de dados no terminal

O TEF IP pode exibir perguntas no display do terminal (CPF, texto livre, listas, e-mail, CEP…) e coletar respostas sem que o PDV precise de tela própria. A conexão HTTP fica aberta até o usuário confirmar ou cancelar.

Veja os endpoints e tipos de campo disponíveis em [Perguntas (Ask)](api/ask.md)

---

## Servidor ocupado

O TEF IP processa **uma operação por vez**. Enquanto um pagamento, estorno ou impressão está em andamento, o servidor recusa novas operações.

**Operações que bloqueiam o servidor:**

| Endpoint | Operação |
|----------|----------|
| `POST /transaction` | Pagamento em processamento |
| `POST /transaction/{referenceId}/reversal` | Estorno em processamento |
| `POST /print/image` | Impressão de imagem em andamento |
| `POST /print/text` | Impressão de texto em andamento |
| `POST /print/xml` | Impressão de XML em andamento |
| `POST /print/acbr` | Impressão de conteúdo ACBR em andamento |

**O que acontece ao enviar uma requisição durante esse período:**

```json
{
  "code": 503,
  "message": "Aplicativo ocupado realizando outra operação, tente mais tarde!"
}
```

**Como verificar se o servidor está livre:**

Use `GET /info` para consultar o estado atual. Se o servidor estiver ocupado, aguarde antes de enviar uma nova operação.

!!! tip "Endpoints sempre disponíveis"
    `GET /status`, `GET /info`, `POST /restart` e as rotas da [fila de ordens](api/card.md) (`/card`) ficam fora do bloqueio HTTP por ocupação. A execução de cobranças da fila continua sujeita ao bloqueio de pagamento.

---

## App em segundo plano

Nas cobranças e nos estornos enviados pelo PDV à API direta, o TEF IP aguarda até **15 segundos** pelo retorno ao primeiro plano. Quando o operador inicia um pagamento manual ou um estorno pela tela da maquininha, a operação usa o mesmo bloqueio de pagamento e segue sem essa espera ou uma checagem explícita de primeiro plano antes de chamar a adquirente.

**O que acontece:**

1. O PDV envia `POST /transaction` ou `POST /transaction/{referenceId}/reversal`.
2. O TEF IP detecta que está minimizado e aguarda até 15 s.
3. Se o app retornar ao primeiro plano dentro do prazo, a operação prossegue normalmente.
4. Se não retornar, o servidor rejeita a requisição:

```json
{
  "code": 503,
  "message": "Aplicativo em segundo plano. Abra o app para concluir o pagamento."
}
```

**Como verificar se o app está em primeiro plano:**

Use `GET /info` para consultar o estado atual do aplicativo.

---

## Notificações ao operador

No Android, determinados comandos do PDV acionam o despertar da tela. Se o fluxo precisar exibir um alerta para o operador, use [`POST /notification`](api/notification.md) nos terminais com suporte a notificações.

---

## Autenticação da API

Use as credenciais de **Configurações → API** nas rotas protegidas. As rotas públicas são as seguintes.

| Endpoint | Descrição |
|----------|-----------|
| `GET /` | Página inicial |
| `GET /docs` | Swagger UI |
| `GET /openapi.bundle.yaml` | Especificação OpenAPI |
| `GET /logs/viewer` | Interface do visualizador de logs |

Com credenciais configuradas, requisições às demais rotas recebem `401` se a autenticação estiver ausente ou inválida.
Se o usuário e a senha estiverem ambos vazios, o servidor local permite requisições sem autenticação. Configure os dois antes de disponibilizar o terminal na rede.

---

## CORS

Por padrão, o middleware CORS aceita requisições de qualquer origem.

- **Origens permitidas:** todas
- **Métodos permitidos:** `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH`
- **Headers permitidos:** qualquer
- **Preflight (`OPTIONS`)** recebe `204 No Content` ao chegar ao CORS. A autenticação vem antes e pode devolver `401` em um preflight sem credenciais.

---

## Imagens na fila de ordens

Em [`POST /card`](api/card.md), o corpo HTTP de qualquer requisição em `/card` tem limite de **1 MiB**.

- **`print_image`:** `payload.image` recebe a imagem em base64, enviada à impressora como foi recebida. A ordem só confere que o valor é base64 válido e não vazio; o único limite de tamanho é o do corpo.
- **`display_image`:** `payload.image` recebe uma URL http(s) ou a imagem em base64, em qualquer formato que o terminal consiga ler. A ordem guarda o valor como foi enviado e só valida o formato (valor fora do formato: `400`). Com URL, o terminal baixa a imagem quando o operador executa a ordem — até **20 MiB**, **15 segundos** e **8192 × 8192 pixels** — e, se o download falhar, a ordem termina com falha.

## Respostas de erro

A maioria dos erros retorna `{ "code": <status>, "message": "..." }`. A falha de Basic Auth responde `401` com o corpo `Unauthorized`. Veja a [Visão Geral de Erros](api/erros.md) para os códigos HTTP.
