# Comportamento do Servidor

Esta página descreve como o TEF IP se comporta em situações que afetam a sua integração. Leia antes de implementar os endpoints, principalmente as seções sobre `referenceId` e servidor ocupado.

!!! danger "Leitura obrigatória antes de integrar"
    Guarde a referência da transação para consultar ou solicitar estorno e trate o `503` de servidor ocupado ou app em segundo plano.

---

## Fluxo de uma transação

Ao enviar um pagamento, o TEF IP repassa o comando ao terminal, que interage com o portador do cartão ou exibe o QR Code do PIX. A resposta só chega quando o pagamento é aprovado, recusado ou cancelado, o que pode levar vários segundos dependendo da rede e do adquirente.

Durante esse tempo o terminal fica ocupado e recusa as demais operações (veja [Servidor ocupado](#servidor-ocupado)).

**Sequência:**

1. PDV envia `POST /transaction`
2. TEF IP repassa ao terminal do adquirente
3. Terminal processa (cliente insere cartão, digita senha, confirma PIX…)
4. TEF IP retorna a resposta ao PDV
5. PDV pode enviar a próxima operação

!!! tip "Tempo de resposta"
    Dimensione o timeout do seu cliente HTTP para pelo menos 60 segundos. Transações com cartão físico dependem da interação do cliente no terminal.

---

## Identificação de transações

Para consultar ou estornar uma transação depois, você precisa de um identificador que ligue o seu sistema ao TEF IP: o `referenceId`, informado pelo PDV no momento do pagamento.

Use uma referência única do seu sistema, como o número do pedido ou o UUID da venda. O TEF IP registra essa referência no histórico. Se o PDV omitir o campo, o TEF IP usa o NSU da adquirente ou gera um UUID quando o NSU está vazio ou ausente. O histórico em `GET /transaction` expõe a referência registrada.

Um `referenceId` já registrado é recusado antes de chamar a adquirente: a resposta é `403` com `{"message": "ReferenceId já existe"}`. A recusa só vale para referências gravadas no histórico. Se a cobrança foi aprovada e a gravação falhou, a mesma referência é aceita de novo; veja [Resultado desconhecido](sdks.md#resultado-desconhecido).

---

## Fluxo de uma venda

Uma venda é uma sessão aberta que mostra na tela do terminal os itens, descontos, acréscimos e pagamentos enquanto o PDV monta o pedido. Apenas uma venda pode estar ativa por vez: abrir uma segunda enquanto há uma em aberto retorna `409`. Finalizar ou cancelar a venda descarta a sessão e mostra a tela de resultado.

!!! info "Venda e transação são independentes"
    A venda só alimenta a tela do terminal: não processa o pagamento e não gera cupom nem documento fiscal. A cobrança no cartão ou PIX é feita separadamente via `POST /transaction`, e a impressão via [`/print`](api/print.md).

Veja o [ciclo de vida completo e os endpoints de venda](api/sale.md).

---

## Cancelamento de item vs. exclusão

Ao remover um item de uma venda em aberto, você tem duas opções com comportamentos distintos:

| Ação | Resultado |
|------|-----------|
| Excluir o item | Item removido da venda; some da tela |
| Cancelar o item | Item continua na lista da venda, marcado como cancelado, e deixa de contar no subtotal |

Use o cancelamento quando o cliente deve ver que o item foi cancelado. Use a exclusão quando o item foi adicionado por engano.

---

## Coleta de dados no terminal

O TEF IP pode exibir perguntas no display do terminal (CPF, texto livre, listas, e-mail, CEP…) e coletar respostas sem que o PDV precise de tela própria. A conexão HTTP fica aberta até o usuário confirmar ou cancelar.

Veja os endpoints e tipos de campo disponíveis em [Perguntas (Ask)](api/ask.md).

---

## Servidor ocupado

O TEF IP executa uma operação por vez. Enquanto uma delas está em andamento, o servidor recusa novas requisições.

**Operações que ocupam o terminal:**

| Origem | Operação |
|--------|----------|
| `POST /transaction` | Pagamento |
| `POST /transaction/{referenceId}/reversal` | Estorno |
| `POST /print/image`, `/print/text`, `/print/xml`, `/print/acbr` | Impressão |
| Ordens da [fila](api/card.md) executadas pelo operador | Cobrança, estorno ou impressão |
| Tela do terminal | Pagamento manual, cancelamento pelo histórico de transações, gravação das Configurações, desvinculação do terminal |
| Painel TEF IP | Aplicação de uma configuração enviada pelo painel |

**O que acontece ao enviar uma requisição durante esse período:**

```json
{
  "code": 503,
  "message": "Aplicativo ocupado realizando outra operação, tente mais tarde!"
}
```

**Como verificar se o servidor está livre:**

Use `GET /info` e confira o campo `isBusy`. Se for `true`, aguarde antes de enviar uma nova operação.

!!! tip "Endpoints sempre disponíveis"
    `GET /status`, `GET /info`, `POST /restart`, as rotas públicas (`GET /`, `GET /docs`, `GET /openapi.bundle.yaml`, `GET /logs/viewer`) e as rotas da [fila de ordens](api/card.md) (`/card`) ficam fora do bloqueio por ocupação. A execução de cobranças da fila continua sujeita ao bloqueio de pagamento.

---

## App em segundo plano

Nas cobranças e nos estornos enviados pelo PDV à API direta, o TEF IP aguarda até **15 segundos** pelo retorno ao primeiro plano. Essa espera só ocorre no Android; no Windows o app é sempre tratado como em primeiro plano. Quando o operador inicia um pagamento manual ou um estorno pela tela do terminal, a operação usa o mesmo bloqueio de pagamento e segue sem essa espera.

**O que acontece:**

1. O PDV envia `POST /transaction` ou `POST /transaction/{referenceId}/reversal`.
2. O TEF IP detecta que está minimizado e aguarda até 15 s.
3. Se o app retornar ao primeiro plano dentro do prazo, a operação prossegue normalmente.
4. Se não retornar, o servidor rejeita a requisição com `503`:

```json
{
  "code": 503,
  "message": "Aplicativo em segundo plano. Abra o app para concluir o pagamento."
}
```

No estorno, a mensagem é `Aplicativo em segundo plano. Abra o app para concluir o estorno.`

**Como verificar se o app está em primeiro plano:**

Use `GET /info` e confira o campo `isActive`.

---

## Notificações ao operador

No Android, requisições em `/sale`, `/display`, `/ask`, `/print`, `/notification` e `/transaction`, e requisições `POST` em `/card`, acendem a tela do terminal. As consultas e cancelamentos da fila (`GET` e `DELETE` em `/card`) não acendem. Se o fluxo precisar exibir um alerta para o operador, use [`POST /notification`](api/notification.md) nos terminais com suporte a notificações.

---

## Autenticação da API

Use as credenciais definidas no app, em **Configurações**, tela **API** (campos **Usuário da API** e **Senha da API**). Quando o painel TEF IP define esses valores, os campos ficam bloqueados no app com o aviso "Gerenciado pelo painel".

As rotas públicas são as seguintes.

| Endpoint | Descrição |
|----------|-----------|
| `GET /` | Página inicial |
| `GET /docs` | Swagger UI |
| `GET /openapi.bundle.yaml` | Especificação OpenAPI |
| `GET /logs/viewer` | Interface do visualizador de logs |

Com credenciais configuradas, requisições às demais rotas recebem `401` se a autenticação estiver ausente ou inválida. Se só um dos dois campos estiver preenchido, toda rota protegida responde `401`.

!!! warning "Sem credenciais, a API fica aberta"
    Usuário e senha vêm vazios em uma instalação nova. Com os dois vazios, o servidor local aceita requisições sem autenticação. Configure os dois antes de disponibilizar o terminal na rede.

---

## Comunicação remota

Um sistema na nuvem não alcança o terminal na rede da loja. Para receber requisições desse sistema, o TEF IP pode usar um servidor intermediário, chamado relay, que as encaminha pela internet ao terminal.

- A tela **Comunicação remota** só aparece em **Configurações** nos builds com endereço de relay configurado.
- A opção **Permitir comandos pela internet** exige usuário e senha da API definidos pelo painel TEF IP. Sem eles, o app mostra "Defina usuário e senha da API no painel para usar a comunicação remota".
- A tela mostra o **Endereço para o PDV**, no formato `<relay>/t/<código do terminal>`. O PDV chama `<relay>/t/<código do terminal>/<rota>` (por exemplo, `.../transaction`) com o mesmo Basic Auth da API.
- O comando passa pelo mesmo processamento da rede local: o `503` de [servidor ocupado](#servidor-ocupado) e de [app em segundo plano](#app-em-segundo-plano) continua valendo.

!!! warning "Resposta perdida pelo relay"
    O relay tem um prazo para devolver a resposta ao PDV. Se o prazo vencer depois que o terminal começou a executar o comando, o terminal continua a operação e pode aprovar a cobrança ou o estorno, mas a resposta não chega ao PDV. Trate como [resultado desconhecido](sdks.md#resultado-desconhecido): aguarde o terminal ficar livre, consulte a referência original e não repita a cobrança nem o estorno automaticamente.

Os vídeos abaixo usam credenciais e identificadores fictícios. O estado **Conectado** é simulado na gravação e não representa uma conexão ativa com o relay.

### Configurar no painel TEF IP

No detalhe do terminal, abra **Configuração deste terminal** e informe usuário e senha em **API**. A senha é exibida como segredo.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/relay-configurar-credenciais-no-painel.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

### Ativar no terminal

Depois de cadastrar o usuário e a senha da API no painel, abra **Configurações** no TEF IP e toque em **Comunicação remota**. Ative **Permitir comandos pela internet** e use no PDV o endereço exibido nessa tela.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/relay-ativar-no-terminal.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Veja também [SDKs](sdks.md) para usar o endereço do relay como URL base.

---

## CORS

Por padrão, o middleware CORS aceita requisições de qualquer origem.

- **Origens permitidas:** todas
- **Métodos permitidos:** `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH`
- **Cabeçalhos permitidos:** qualquer
- **Preflight (`OPTIONS`)** recebe `204 No Content` ao chegar ao CORS. A autenticação vem antes: com usuário e senha configurados, o navegador envia o `OPTIONS` sem credenciais, recebe `401` e a chamada direta de outra origem falha.

---

## Fila de ordens

O PDV cria ordens com `POST /card` e o operador as executa na tela inicial do terminal. Os demais vídeos da fila estão em [Fila de Ordens](api/card.md).

Vídeo: uma ordem de pagamento é enviada, cobrada no simulador e consultada. A gravação não representa uma cobrança real, e o PDV de demonstração mostra só parte dos campos das respostas.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/fila-de-comandos-pagamento-e-consulta.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

---

## Imagens na fila de ordens

Em [`POST /card`](api/card.md), o corpo HTTP de qualquer requisição em `/card` tem limite de **1 MiB**.

- **`print_image`:** `payload.image` recebe a imagem em base64, enviada à impressora como foi recebida. A ordem só confere que o valor é base64 válido e não vazio; o único limite de tamanho é o do corpo.
- **`display_image`:** `payload.image` recebe uma URL http(s) ou a imagem em base64, em qualquer formato que o terminal consiga ler. A ordem guarda o valor como foi enviado e só valida o formato (valor fora do formato: `400`). Com URL, o terminal baixa a imagem quando o operador executa a ordem, com limite de **20 MiB**, **15 segundos** e área de até **67.108.864 pixels** no total (largura multiplicada pela altura). Se o download falhar, a ordem termina com falha.

Os mesmos limites de download valem para [`POST /display/image`](api/display.md) com URL, que responde `502` quando o download falha.

## Respostas de erro

A maioria dos erros retorna `{ "code": <status>, "message": "..." }`. Recusas de pagamento (`403`, por exemplo da adquirente ou de `referenceId` repetido) trazem só `{ "message": "..." }`. A falha de Basic Auth responde `401` com o corpo `Unauthorized`. Veja a [Visão Geral de Erros](api/erros.md) para os códigos HTTP.
