# Códigos de Erro

O TEF IP usa códigos de status HTTP para indicar sucesso ou falha. A maioria das respostas de erro tem corpo JSON. A falha de Basic Auth retorna `401` com o corpo `Unauthorized` em texto.

## Formato de Erro

```json
{
  "code": 400,
  "message": "Mensagem descritiva do erro"
}
```

Variações:

- **`400`:** algumas rotas têm mensagens próprias (como `Nenhuma imagem enviada`). Nas demais, a mensagem começa com `Requisição inválida: ` seguida do detalhe (JSON malformado, valor fora das regras, corpo de `/card` acima de 1 MiB, cabeçalho `X-Caller-Name` inválido). Pela comunicação remota (relay), essa mensagem é apenas `Requisição inválida`.
- **`403` de pagamento ou estorno recusado:** o corpo tem só `message`, sem `code`: `{"message": "..."}`. O `403` de `/restart` segue o formato padrão.
- **`500` inesperado:** `{"code": -1, "message": "Erro inesperado ocorreu!"}`. O `code` é `-1`, não `500`.

---

## Tabela de Referência

| Código | Nome | Significado para o integrador |
|--------|------|-------------------------------|
| `200` | OK | A operação foi processada com sucesso. |
| `201` | Created | Ordem criada na fila (`POST /card`). |
| `204` | No Content | Resposta ao preflight de CORS (`OPTIONS`). |
| `400` | Bad Request | O corpo da requisição (JSON, XML ou binário) é inválido, um valor está fora das regras (como `amount` em `POST /transaction`), o corpo em `/card` passa de 1 MiB ou o cabeçalho `X-Caller-Name` é inválido. Um campo ausente ou com tipo errado pode responder `500` em vez de `400`, conforme a rota. |
| `401` | Unauthorized | As credenciais de Basic Auth estão ausentes ou incorretas. |
| `403` | Forbidden | A adquirente recusou o pagamento ou o estorno, o `referenceId` de `POST /transaction` já está registrado no terminal (`ReferenceId já existe`) ou `/restart` foi chamado fora de Android e iOS. |
| `404` | Not Found | Recurso inexistente: venda, item, pagamento, desconto ou acréscimo não encontrado, nenhuma pergunta ativa em `/ask/cancel`, ordem da fila não encontrada, transação não encontrada em `GET /transaction/{referenceId}` ou `POST /transaction/{referenceId}/reversal`, ou transação alvo de um estorno na fila não encontrada. |
| `409` | Conflict | A operação conflita com o estado atual. Veja os exemplos abaixo da tabela |
| `499` | Cancelled | Pergunta ou formulário (`/ask`, `/ask/form`) cancelado pelo usuário ou por `/ask/cancel`. |
| `500` | Internal Error | Erro inesperado no servidor. Em cobrança e estorno, o resultado é desconhecido: não repita sem conferir no terminal ou na adquirente. Verifique os logs do dispositivo. |
| `501` | Not Implemented | Notificação (`POST /notification` ou ordem `notification` da fila) em uma versão do terminal sem suporte a notificações. |
| `502` | Bad Gateway | O terminal não conseguiu baixar uma imagem válida da URL informada em `POST /display/image`. |
| `503` | Service Unavailable | O servidor está ocupado (`isBusy`) ou o aplicativo está em segundo plano (`isActive = false`). |

A API responde `409` nas seguintes situações, entre outras:

- Já há uma venda aberta e o PDV tenta iniciar outra.
- O PDV tenta criar uma ordem em um terminal não ativado ou reutiliza o `referenceId` de uma ordem com outro corpo.
- A referência informada em uma ordem de estorno é ambígua.
- O PDV tenta cancelar uma ordem em execução ou já concluída, ou concluir uma ordem cancelada.

---

## Sugestões de Tratamento

*   **503:** se o terminal estiver ocupado, aguarde a operação em andamento terminar. Se a mensagem indicar segundo plano, a API já esperou até 15 segundos; peça ao operador para abrir o TEF IP antes de reenviar.
*   **409 ao iniciar uma venda:** pergunte ao operador se deseja recuperar a venda em aberto ou cancelar a anterior antes de prosseguir.
*   **401:** confira o usuário e a senha configurados no seu sistema e em **Configurações**, na seção **API** do terminal.
*   **500 em cobrança ou estorno:** confirme o resultado no terminal ou na adquirente antes de tentar de novo.
