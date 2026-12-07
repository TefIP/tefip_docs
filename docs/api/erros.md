# Códigos de Erro

O TEF IP utiliza códigos de status HTTP para indicar sucesso ou falha. A maioria das respostas de erro tem corpo JSON. A falha de Basic Auth retorna `401` com o corpo `Unauthorized`.

## Formato de Erro

```json
{
  "code": 400,
  "message": "Mensagem descritiva do erro"
}
```

---

## Tabela de Referência

| Código | Nome | Significado para o Integrador |
|--------|------|-------------------------------|
| `200` | OK | A operação foi processada com sucesso. |
| `201` | Created | Ordem criada na fila (`POST /card`). |
| `204` | No Content | Sucesso, mas não há conteúdo de retorno (ex.: respostas de CORS). |
| `400` | Bad Request | O corpo da requisição (JSON/XML/Binário) é inválido, faltam campos obrigatórios, o corpo em `/card` passa de 1 MiB ou o cabeçalho `X-Caller-Name` é inválido. |
| `401` | Unauthorized | As credenciais de Basic Auth estão ausentes ou incorretas. |
| `403` | Forbidden | A operação foi recusada pela adquirente ou as permissões são insuficientes (ex.: `/restart` em plataforma não-móvel). |
| `404` | Not Found | Recurso inexistente: venda, item, pagamento, desconto ou acréscimo não encontrado, nenhuma pergunta ativa em `/ask/cancel`, ordem da fila não encontrada ou transação alvo de um estorno na fila não encontrada. |
| `409` | Conflict | Você tentou iniciar uma operação que conflita com o estado atual (ex.: iniciar venda com outra aberta, reutilizar o `referenceId` de uma ordem da fila com outro corpo, cancelar uma ordem em execução ou já concluída). |
| `499` | Cancelled | Pergunta/formulário (`/ask`, `/ask/form`) cancelado pelo usuário ou via `/ask/cancel`. |
| `500` | Internal Error | Ocorreu um erro inesperado no servidor. Verifique os logs do dispositivo. |
| `501` | Not Implemented | Notificação (`POST /notification` ou ordem `notification` da fila) em uma versão do terminal sem suporte a notificações. |
| `502` | Bad Gateway | O terminal não conseguiu baixar uma imagem válida da URL informada em `POST /display/image`. |
| `503` | Service Unavailable | O servidor está ocupado (`isBusy`) ou o aplicativo está em segundo plano (`isActive = false`). |

---

## Sugestões de Tratamento

*   **Tratamento de 503:** Se o terminal estiver ocupado, aguarde a operação em andamento terminar. Se a mensagem indicar segundo plano, a API já esperou até 15 segundos. Peça ao operador para abrir o TEF IP antes de reenviar.
*   **Tratamento de 409 (Conflito):** Se receber 409 ao iniciar uma venda, o seu sistema deve perguntar ao operador se deseja "Recuperar" a venda em aberto ou "Cancelar" a anterior antes de prosseguir.
*   **Tratamento de 401 (Não Autorizado):** Verifique as configurações de usuário e senha no seu sistema e no terminal. Geralmente o padrão é `admin` / senha configurada.
