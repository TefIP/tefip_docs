# Fila de Ordens

Use a fila para deixar ordens de cobrança, estorno, impressão, pergunta, notificação ou exibição para o operador. As ordens aparecem na tela inicial do TEF IP e só são executadas quando o operador toca nelas. Se a execução falhar, a ordem volta para a fila com uma mensagem que explica o motivo.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

---

## Como funciona

O PDV cria a ordem com um `referenceId` próprio e usa essa mesma referência para acompanhar a ordem:

| Ação | Requisição |
|------|------------|
| Criar | `POST /card` |
| Consultar | `GET /card/{referenceId}` |
| Cancelar uma ordem pendente | `DELETE /card/{referenceId}` |
| Concluir por fora do terminal | `POST /card/{referenceId}/complete` |
| Estornar a cobrança de uma ordem | `POST /card` com `type: "reversal"` e `payload.cardReferenceId` |

O `id` da resposta é gerado pelo terminal e é apenas informativo: nenhuma requisição o usa.

- **Referência na URL:** codifique o `referenceId` para URL (percent-encoding). Espaço vira `%20`, `/` vira `%2F`, `#` vira `%23`, `?` vira `%3F` e `%` vira `%25`. Por exemplo, a referência `Mesa 12/A` fica `/card/Mesa%2012%2FA`. As referências `.` e `..` não podem ser usadas na URL.
- **Limite do corpo:** qualquer requisição em `/card` aceita corpo de até 1 MiB. Acima disso, a resposta é `400`, inclusive em `GET`, `DELETE` e `/complete`.
- **Servidor ocupado:** as rotas `/card` respondem mesmo com um pagamento em andamento, sem o `503` de [servidor ocupado](../comportamento.md#servidor-ocupado). A cobrança de uma ordem, quando o operador a executa, continua sujeita ao bloqueio de pagamento.
- **Tela do terminal:** no Android, `POST /card` e `POST /card/{referenceId}/complete` acordam a tela. `GET` e `DELETE` não acordam, então a consulta periódica não liga o visor.
- **Retenção:** a ordem e o seu `referenceId` ficam guardados até a limpeza automática: 7 dias após o estado final para ordens não financeiras e 90 dias para `payment` e `reversal`. Depois disso, a consulta responde `404`.

!!! info "Origem das transações da fila"
    Cobranças e estornos executados pela fila são registrados no histórico com `chargeOrigin` ou `reversalOrigin` igual a `terminal`, porque quem os executa é o operador. A fila não usa o cabeçalho `X-Caller-Name`. Veja [Transações](transaction.md#identificacao-da-origem).

!!! note "Vídeos de demonstração"
    Os vídeos usam o simulador e dados fictícios. Nenhuma cobrança real é feita. O PDV de demonstração mostra só parte dos campos de cada resposta; o formato completo está em [Modelo da ordem](#modelo-da-ordem).

Vídeo: ciclo de uma ordem de pagamento. O PDV cria a ordem com a forma definida (PIX), o operador cobra no simulador e o PDV consulta o resultado.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-visao-geral.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

---

## Como interpretar o resultado

O `status` sozinho não diz se houve cobrança ou estorno. Uma ordem volta a `pending` depois de uma falha, inclusive em casos em que o dinheiro já pode ter sido movimentado. Em ordens `payment` e `reversal`, leia `lastAttempt.outcome` e `lastAttempt.message` antes de pedir ao operador que execute de novo.

Conforme a mensagem, a ordem **pode ser executada de novo**:

- `Pagamento não aprovado pela adquirente.` ou `Estorno não aprovado pela adquirente.`: houve recusa, cancelamento ou erro informado pelo SDK da adquirente.
- `Aplicativo em segundo plano. Abra o app para concluir o pagamento.` (no estorno, `concluir o estorno.`): a adquirente não foi chamada. Abra o app e execute de novo.

Com as mensagens abaixo, **confira antes de executar de novo**:

- `Cobrança aprovada, mas não foi gravada. Verifique antes de executar novamente.`: a cobrança foi aprovada e o terminal não a gravou. Executar de novo gera outra cobrança.
- `Estorno aprovado, mas não foi gravado. Verifique antes de executar novamente.`: o estorno foi aprovado e o terminal não o gravou.
- `Execução interrompida pelo reinício. Verifique antes de executar novamente.` ou `Execução interrompida. Verifique antes de executar novamente.`: a execução parou no meio, sem registro local do fim. O resultado é desconhecido.
- Qualquer outra mensagem de falha: o texto não informa se a adquirente concluiu a operação. Trate o resultado como desconhecido.

Nos casos de resultado incerto, consulte a transação em [`GET /transaction/{referenceId}`](transaction.md#get-transactionreferenceid) com a referência certa, que não é a `referenceId` da ordem:

- Em `payment`, use `lastAttempt.attemptId`: a fila cobra com essa referência.
- Em `reversal`, use a referência da transação original.

Um `404` não prova que não houve cobrança, porque a transação pode não ter sido gravada. Nesse caso, confira na adquirente pelo valor e pelo horário. Em uma execução interrompida pelo reinício, `lastAttempt.finishedAt` é a hora em que o app voltou e a cobrança é anterior a ela: procure a partir de `createdAt` da ordem.

Se a cobrança ou o estorno se confirmar, encerre a ordem com [`POST /card/{referenceId}/complete`](#post-cardreferenceidcomplete), para que o operador não a execute de novo.

---

## POST /card

Cria uma ordem na fila do terminal.

**Corpo da requisição**

```json
{
  "referenceId": "PDV-PAG-001",
  "type": "payment",
  "description": "Mesa 12",
  "payload": {
    "amount": 60.00,
    "tPag": "03",
    "installments": 1,
    "installmentType": "single"
  }
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `referenceId` | string | Sim | Chave de idempotência do PDV, de 1 a 64 caracteres, única por terminal enquanto a ordem existir |
| `type` | string | Sim | Tipo da ordem (ver tabela abaixo) |
| `description` | string | Não | Texto exibido na ordem para o operador, até 80 caracteres. Nunca é registrado em log |
| `payload` | object | Sim | Conteúdo da ordem; o formato depende de `type` |

**Tipos de ordem**

| `type` | O que o operador executa | `payload` |
|--------|--------------------------|-----------|
| `payment` | Cobrança | [Pagamento](#pagamento-payment) |
| `reversal` | Estorno de uma transação deste terminal | [Estorno](#estorno-reversal) |
| `print_text` | Impressão de texto formatado | Mesmo corpo de [`POST /print/text`](print.md) em `content` |
| `print_image` | Impressão de imagem | `image` em base64 |
| `print_xml` | Impressão de DANFE a partir do XML | `xml` |
| `print_acbr` | Impressão de layout ACBr | `content` |
| `ask` | Pergunta ao operador | Mesmo corpo de [`POST /ask`](ask.md) |
| `ask_form` | Formulário ao operador | Mesmo corpo de [`POST /ask/form`](ask.md) |
| `notification` | Notificação local | Mesmo corpo de [`POST /notification`](notification.md) |
| `display_text` | Texto em tela cheia | Mesmo corpo de [`POST /display/text`](display.md) |
| `display_image` | Imagem em tela cheia | `image` (URL ou base64) e `showCloseButton` |

!!! tip "Reenvio da mesma ordem"
    Use um `referenceId` novo para cada ordem. Se a resposta se perder, reenvie `POST /card` com o mesmo corpo e o mesmo `referenceId`: no mesmo terminal e enquanto a ordem existir, a resposta é `200` com a ordem já criada, sem criar outra. Com um corpo diferente, a resposta é `409`.

### Pagamento (`payment`)

```json
{
  "referenceId": "PDV-PAG-002",
  "type": "payment",
  "description": "Pedido 42",
  "payload": {
    "amount": 150.00,
    "tPag": "03",
    "installments": 3,
    "installmentType": "seller"
  }
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `amount` | number | Sim | Valor em reais, mínimo `0.01`, com no máximo duas casas decimais (como em `/transaction`) |
| `tPag` | string | Não | `03` crédito, `04` débito, `10` vale alimentação, `11` vale refeição, `13` vale combustível, `17` PIX |
| `installments` | int | Não | Número de parcelas, no mínimo `1` (padrão: `1`). Com `installmentType` `single`, a cobrança é feita em uma parcela |
| `installmentType` | string | Não | `single` à vista (padrão), `seller` parcelado sem juros, `buyer` parcelado com juros |
| `details` | object | Não | Parâmetros da adquirente, como em `/transaction` |

- Sem `tPag` (ausente ou `null`), o terminal abre a tela "Forma de pagamento" quando o operador toca na ordem, e a cobrança é à vista.
- `installmentType` `seller` ou `buyer` exige `tPag`; sem ele, a resposta é `400` e a ordem não é criada.
- Qualquer outro `tPag` (como `01`, `02`, `05`, `99` ou texto vazio) responde `400` e a ordem não é criada.
- O operador pode cobrar várias ordens de pagamento juntas em uma única transação. Nesse caso, todas as ordens do grupo compartilham o mesmo `result.charge`.

Vídeo: forma de pagamento escolhida no terminal. A ordem é criada sem `tPag`, o operador escolhe débito e a consulta mostra `tPag` igual a `04`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-escolha-forma-de-pagamento.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: cobrança agrupada. O operador seleciona duas ordens e cobra R$ 49,90 em uma transação. As consultas mostram o mesmo `nsu` e os `groupReferenceIds`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-cobranca-agrupada.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

### Estorno (`reversal`)

Informe uma única referência para o estorno: a da ordem de pagamento ou a da transação. O TEF IP localiza a cobrança ao criar a ordem de estorno.

Pela ordem de pagamento:

```json
{
  "referenceId": "PDV-EST-001",
  "type": "reversal",
  "description": "Estornar a cobrança da mesa 12",
  "payload": { "cardReferenceId": "PDV-PAG-001" }
}
```

Pela transação:

```json
{
  "referenceId": "PDV-EST-002",
  "type": "reversal",
  "description": "Estornar a cobrança do pedido 42",
  "payload": { "transactionReferenceId": "PDV-TRANSACAO-042" }
}
```

| Campo | Descrição |
|-------|-----------|
| `cardReferenceId` | `referenceId` de uma ordem de pagamento deste terminal já concluída por uma cobrança |
| `transactionReferenceId` | Referência de uma única transação deste terminal (`409` se houver mais de uma) |

Vídeo: pagamento e estorno. Uma ordem de pagamento é cobrada e, depois, uma ordem `reversal` com `cardReferenceId` estorna a cobrança no simulador.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-pagamento-e-estorno.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

### Impressão (`print_text`, `print_image`, `print_xml`, `print_acbr`)

```json
{
  "referenceId": "PDV-IMP-001",
  "type": "print_text",
  "description": "Imprimir a senha de retirada",
  "payload": {
    "content": [
      { "line": { "content": "Retirada de pedidos", "customization": { "font_size": 16, "alignment": 1 } } },
      { "line": { "content": "Senha A042", "customization": { "font_size": 24, "alignment": 1 } } }
    ]
  }
}
```

| `type` | `payload` |
|--------|-----------|
| `print_text` | `content`: JSON de impressão (lista ou objeto, como o corpo de `/print/text`). Texto é recusado |
| `print_image` | `image`: imagem em base64, enviada à impressora como foi recebida (igual a `POST /print/image`). A ordem só confere que é base64 válido e não vazio; o único limite de tamanho é o do corpo (1 MiB) |
| `print_xml` | `xml`: XML da nota fiscal, validado na criação |
| `print_acbr` | `content`: layout ACBr, validado na criação |

```json
{
  "referenceId": "PDV-IMP-004",
  "type": "print_acbr",
  "description": "Imprimir o pedido para retirada",
  "payload": { "content": "</ce><n>Pedido 42</n>\nRetire no balcão" }
}
```

### Pergunta e formulário (`ask`, `ask_form`)

O `payload` é o mesmo corpo de [`POST /ask`](ask.md) e [`POST /ask/form`](ask.md). As respostas do operador aparecem em `result.answers`.

```json
{
  "referenceId": "PDV-PER-001",
  "type": "ask",
  "description": "Escolher o modo de entrega",
  "payload": {
    "parameters": { "showCancelButton": true },
    "question": {
      "id": 1,
      "type": "LIST",
      "question": "Como o pedido será entregue?",
      "required": true,
      "options": [
        { "id": 1, "name": "Retirada no balcão" },
        { "id": 2, "name": "Entrega na mesa" }
      ]
    }
  }
}
```

```json
{
  "referenceId": "PDV-PER-002",
  "type": "ask_form",
  "description": "Informar os dados da entrega",
  "payload": {
    "parameters": { "buttonText": "Confirmar entrega", "showCancelButton": true },
    "questions": [
      { "id": 1, "type": "NUMBER", "question": "Qual é o número da mesa?", "required": true },
      { "id": 2, "type": "TEXT", "question": "Alguma observação sobre a entrega?", "maxLength": 80 }
    ]
  }
}
```

Vídeo: pergunta com opções. O operador executa a ordem `ask`, escolhe uma entre três formas de entrega e o PDV consulta a resposta.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-pergunta-com-opcoes.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: formulário de perguntas. A ordem `ask_form` pede o número da mesa e a forma de recebimento. A tela aponta o campo obrigatório sem resposta, e a consulta traz as duas respostas.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-formulario-de-perguntas.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

### Notificação (`notification`)

Disponível nas versões do terminal com suporte a notificações locais; nas demais, a resposta é `501`.

```json
{
  "referenceId": "PDV-NOT-001",
  "type": "notification",
  "description": "Avisar que o pedido está pronto",
  "payload": {
    "title": "Pedido 42",
    "message": "O pedido está pronto para retirada no balcão."
  }
}
```

### Exibição (`display_text`, `display_image`)

```json
{
  "referenceId": "PDV-TELA-001",
  "type": "display_text",
  "description": "Exibir instruções de retirada",
  "payload": {
    "content": [
      { "line": { "content": "Pedido 42", "customization": { "font_size": 24, "alignment": 1 } } },
      { "line": { "content": "Retire seu pedido no balcão.", "customization": { "font_size": 16, "alignment": 1 } } }
    ],
    "showCloseButton": true
  }
}
```

```json
{
  "referenceId": "PDV-TELA-003",
  "type": "display_image",
  "description": "Exibir uma imagem hospedada",
  "payload": {
    "image": "https://example.com/promocao.png",
    "showCloseButton": true
  }
}
```

| Campo de `display_image` | Descrição |
|--------------------------|-----------|
| `image` | Imagem em base64 ou URL HTTP ou HTTPS. Veja as regras abaixo da tabela |
| `showCloseButton` | Exibe o botão de fechar sobre a imagem (padrão: `true`) |

Na imagem por URL, use até 2048 caracteres, sem usuário nem senha. Ao criar a ordem, o TEF IP valida só o formato do valor e o guarda como foi enviado. O download acontece quando o operador executa a ordem, com limite de 20 MiB, 15 segundos e 67.108.864 pixels no total (largura multiplicada pela altura). Se o download falhar, a ordem termina com falha. Vale qualquer formato de imagem que o terminal consiga ler.

**Resposta 201** (ordem criada) **ou 200** (reenvio do mesmo corpo)

```json
{
  "id": "0193a5b4-7c1e-7d2a-9f00-000000000001",
  "referenceId": "PDV-PAG-001",
  "type": "payment",
  "status": "pending",
  "description": "Mesa 12",
  "amount": 60.00,
  "createdAt": 1763560000,
  "updatedAt": 1763560000,
  "lastAttempt": null
}
```

Veja todos os campos em [Modelo da ordem](#modelo-da-ordem).

**Resposta 409** (referência reutilizada com outro corpo)

```json
{ "code": 409, "message": "referenceId já utilizado com dados diferentes" }
```

**Erros**

| Código | Quando |
|--------|--------|
| `400` | JSON inválido, dados da ordem recusados (`"Requisição inválida: ..."`, incluindo `payload.tPag` fora dos valores aceitos ou parcelamento sem `tPag`), `payload` inválido de `ask`, `ask_form` e `display_text`, XML de `print_xml` ou layout de `print_acbr` inválidos, ou corpo maior que 1 MiB |
| `404` | `"Transação de origem não encontrada"`: alvo do estorno inexistente |
| `409` | `"referenceId já utilizado com dados diferentes"`, `"Terminal não ativado"` ou `"Referência de transação ambígua"` |
| `500` | Corpo que não é um objeto JSON ou campo com tipo ou valor inválido (`"Erro inesperado ocorreu!"`) |
| `501` | Ordem `notification` em uma versão do terminal sem notificações |

```json
{
  "code": 400,
  "message": "Requisição inválida: payload.tPag é obrigatório quando payload.installmentType é seller ou buyer"
}
```

Vídeo: exibir texto. O operador executa a ordem `display_text`, fecha a tela e a consulta mostra `completed`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-exibir-texto.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/card \
         -d '{"referenceId":"PDV-PAG-001","type":"payment","description":"Mesa 12","payload":{"amount":60.00,"tPag":"03"}}'
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final order = await TefIP.instance.card.post(
      request: CardRequestModel.payment(
        referenceId: 'PDV-PAG-001',
        description: 'Mesa 12',
        payload: CardPaymentPayloadModel(
          amount: 60.00,
          type: TefIPCardPaymentType.credit, // omita para o operador escolher no terminal
        ),
      ),
    );
    print(order.status); // TefIPCardStatus.pending
    ```

=== "JavaScript"

    ```js
    // @tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import { CardRequest, TefIP, TefIPCardPaymentType } from '@tefip/sdk';

    const tefip = new TefIP({
      baseUrl: 'http://localhost:9050',
      username: 'admin',
      password: '1234',
    });

    const order = await tefip.card.post(CardRequest.payment({
      referenceId: 'PDV-PAG-001',
      description: 'Mesa 12',
      payload: {
        amount: 60.00,
        tPag: TefIPCardPaymentType.credit, // omita para o operador escolher no terminal
      },
    }));
    console.log(order.status); // 'pending'
    ```

=== "PHP"

    ```php
    <?php
    // tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    require __DIR__ . '/vendor/autoload.php';

    use TefIP\Enum\CardPaymentType;
    use TefIP\Model\Card\CardRequest;
    use TefIP\TefIP;

    $tefip = new TefIP(
        baseUrl: 'http://localhost:9050',
        username: 'admin',
        password: '1234',
    );

    $order = $tefip->card->post(CardRequest::payment(
        referenceId: 'PDV-PAG-001',
        amount: 60.00,
        tPag: CardPaymentType::Credit, // omita para o operador escolher no terminal
        description: 'Mesa 12',
    ));
    echo $order->status->value, PHP_EOL; // pending
    ```

=== "Java"

    ```java
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.Card;
    import br.com.tefip.sdk.CardPayment;
    import br.com.tefip.sdk.CardPaymentType;
    import br.com.tefip.sdk.CardRequest;
    import br.com.tefip.sdk.TefIPClient;
    import java.math.BigDecimal;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    CardPayment payment =
        CardPayment.builder(new BigDecimal("60.00"))
            .paymentType(CardPaymentType.CREDIT) // omita para o operador escolher no terminal
            .build();
    Card order =
        tefip.card().post(CardRequest.payment("PDV-PAG-001", payment).withDescription("Mesa 12"));
    System.out.println(order.getStatus()); // CardStatus.PENDING
    ```

=== "Kotlin"

    ```kotlin
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.CardPayment
    import br.com.tefip.sdk.CardPaymentType
    import br.com.tefip.sdk.CardRequest
    import br.com.tefip.sdk.TefIPClient
    import java.math.BigDecimal

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val payment = CardPayment.builder(BigDecimal("60.00"))
        .paymentType(CardPaymentType.CREDIT) // omita para o operador escolher no terminal
        .build()
    val order = tefip.card().post(CardRequest.payment("PDV-PAG-001", payment).withDescription("Mesa 12"))
    println(order.status) // CardStatus.PENDING
    ```

=== "C#"

    ```csharp
    // TefIP.Sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    using System;
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var order = await tefip.Card.PostAsync(CardRequest.Payment(
        "PDV-PAG-001",
        60.00m,
        CardPaymentType.Credit, // omita para o operador escolher no terminal
        description: "Mesa 12"));
    Console.WriteLine(order.Status); // Pending
    ```

**Ordens no SDK Dart**

Cada tipo tem uma fábrica de `CardRequestModel`, que fixa o `type` e monta o `payload`:

| `type` | Fábrica |
|--------|---------|
| `payment` | `CardRequestModel.payment(referenceId:, payload: CardPaymentPayloadModel(...))` |
| `reversal` | `CardRequestModel.reversalByCard(referenceId:, cardReferenceId:)` ou `CardRequestModel.reversalByTransaction(referenceId:, transactionReferenceId:)` |
| `print_text` | `CardRequestModel.printText(referenceId:, content:)` |
| `print_image` | `CardRequestModel.printImage(referenceId:, image:)` |
| `print_xml` | `CardRequestModel.printXml(referenceId:, xml:)` |
| `print_acbr` | `CardRequestModel.printAcbr(referenceId:, content:)` |
| `ask` | `CardRequestModel.ask(referenceId:, payload: AskSingleQuestionRequestModel(...))` |
| `ask_form` | `CardRequestModel.askForm(referenceId:, payload: AskFormRequestModel(...))` |
| `notification` | `CardRequestModel.notification(referenceId:, payload: NotificationRequestModel(...))` |
| `display_text` | `CardRequestModel.displayText(referenceId:, payload: DisplayTextRequestModel(...))` |
| `display_image` | `CardRequestModel.displayImage(referenceId:, payload: DisplayImageRequestModel(...))` |

Todas aceitam `description:` opcional. `CardRequestModel.payment` lança `ArgumentError` antes de enviar a requisição quando `installmentType` é `seller` ou `buyer` sem `type`, ou quando `amount` não é positivo ou tem mais de duas casas decimais. `get`, `delete` e `complete` lançam `ArgumentError` para referência vazia, `.` ou `..`.

---

## GET /card/{referenceId}

Consulta o estado e o resultado da ordem criada com este `referenceId`. Feita para consulta periódica: responde mesmo com um pagamento em andamento e não acorda a tela.

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `referenceId` | string | O mesmo `referenceId` enviado no `POST /card` (não o `id` da resposta), codificado para URL |

**Resposta 200**

```json
{
  "id": "0193a5b4-7c1e-7d2a-9f00-000000000001",
  "referenceId": "PDV-0091",
  "type": "payment",
  "status": "completed",
  "description": "Mesa 12",
  "amount": 60.00,
  "createdAt": 1763560000,
  "updatedAt": 1763560100,
  "lastAttempt": {
    "attemptId": "0193a5b4-7c1e-7d2a-9f00-0000000000a1",
    "outcome": "succeeded",
    "message": null,
    "finishedAt": 1763560100
  },
  "result": {
    "charge": {
      "transactionReferenceId": "0193a5b4-7c1e-7d2a-9f00-0000000000a1",
      "chargedTotal": 100.00,
      "groupCardIds": ["0193a5b4-7c1e-7d2a-9f00-000000000001", "0193a5b4-7c1e-7d2a-9f00-000000000002"],
      "groupReferenceIds": ["PDV-0091", "PDV-0092"],
      "nsu": "123",
      "cAut": "456",
      "tBand": "01",
      "tPag": "03",
      "acquirer": "Getnet",
      "installments": 1,
      "installmentType": "single"
    }
  }
}
```

No exemplo, o operador cobrou duas ordens juntas (`PDV-0091` e `PDV-0092`) em uma única transação de R$ 100,00.

**Resposta 404**

```json
{ "code": 404, "message": "Ordem não encontrada" }
```

Ocorre quando não há ordem com esse `referenceId` neste terminal, quando a ordem já foi removida pela limpeza automática ou quando o terminal não está ativado. Um corpo maior que 1 MiB responde `400`.

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         http://localhost:9050/card/PDV-0091
    ```

=== "Dart"

    ```dart
    // o SDK codifica o referenceId na URL
    final order = await TefIP.instance.card.get(referenceId: 'PDV-0091');
    print(order.status);                // TefIPCardStatus.completed
    print(order.lastAttempt?.outcome);  // TefIPCardAttemptOutcome.succeeded
    print(order.result?.charge?.nsu);
    ```

=== "JavaScript"

    ```js
    // o SDK codifica o referenceId na URL
    const order = await tefip.card.get('PDV-0091');
    console.log(order.status); // 'completed'
    console.log(order.lastAttempt?.outcome); // 'succeeded'
    console.log(order.result?.charge?.nsu);
    ```

=== "PHP"

    ```php
    <?php
    // o SDK codifica o referenceId na URL
    $order = $tefip->card->get('PDV-0091');
    echo $order->status->value, PHP_EOL; // completed
    echo $order->lastAttempt?->outcome->value, PHP_EOL; // succeeded
    echo $order->result?->charge?->nsu, PHP_EOL;
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.Card;
    import br.com.tefip.sdk.CardChargeResult;
    import br.com.tefip.sdk.CardLastAttempt;
    import br.com.tefip.sdk.CardResult;

    // o SDK codifica o referenceId na URL
    Card order = tefip.card().get("PDV-0091");
    System.out.println(order.getStatus()); // CardStatus.COMPLETED
    System.out.println(
        order.getLastAttempt()
            .map(CardLastAttempt::getOutcome)
            .orElse(null)); // CardAttemptOutcome.SUCCEEDED
    System.out.println(
        order.getResult()
            .flatMap(CardResult::getCharge)
            .flatMap(CardChargeResult::getNsu)
            .orElse(null));
    ```

=== "Kotlin"

    ```kotlin
    // o SDK codifica o referenceId na URL
    val order = tefip.card().get("PDV-0091")
    println(order.status) // CardStatus.COMPLETED
    println(order.lastAttempt.map { it.outcome }.orElse(null)) // CardAttemptOutcome.SUCCEEDED
    println(order.result.flatMap { it.charge }.flatMap { it.nsu }.orElse(null))
    ```

=== "C#"

    ```csharp
    using System;

    // o SDK codifica o referenceId na URL
    var order = await tefip.Card.GetAsync("PDV-0091");
    Console.WriteLine(order.Status);               // Completed
    Console.WriteLine(order.LastAttempt?.Outcome); // Succeeded
    Console.WriteLine(order.Result?.Charge?.Nsu);
    ```

---

## DELETE /card/{referenceId}

Cancela uma ordem pendente. A ordem não é apagada: fica com `status` `cancelled` e o `referenceId` continua reservado. Responde mesmo com um pagamento em andamento.

Vídeo: cancelar uma ordem pendente. O PDV cria uma ordem no débito, cancela e confirma o estado `cancelled` na consulta.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-cancelar-pendente.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `referenceId` | string | O mesmo `referenceId` enviado no `POST /card`, codificado para URL |

**Resposta 200**

A ordem com `status` `cancelled`, também quando ela já estava cancelada. Mesmo formato do [Modelo da ordem](#modelo-da-ordem).

**Erros**

| Código | Quando |
|--------|--------|
| `400` | Corpo da requisição maior que 1 MiB |
| `404` | `"Ordem não encontrada"`: referência sem ordem neste terminal, ordem já removida pela limpeza automática ou terminal não ativado |
| `409` | `"Ordem em execução"` ou `"Ordem já concluída"` |

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X DELETE http://localhost:9050/card/PDV-0091
    ```

=== "Dart"

    ```dart
    final order = await TefIP.instance.card.delete(referenceId: 'PDV-0091');
    print(order.status); // TefIPCardStatus.cancelled
    ```

=== "JavaScript"

    ```js
    const order = await tefip.card.delete('PDV-0091');
    console.log(order.status); // 'cancelled'
    ```

=== "PHP"

    ```php
    <?php
    $order = $tefip->card->delete('PDV-0091');
    echo $order->status->value, PHP_EOL; // cancelled
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.Card;

    Card order = tefip.card().delete("PDV-0091");
    System.out.println(order.getStatus()); // CardStatus.CANCELLED
    ```

=== "Kotlin"

    ```kotlin
    val order = tefip.card().delete("PDV-0091")
    println(order.status) // CardStatus.CANCELLED
    ```

=== "C#"

    ```csharp
    using System;

    var order = await tefip.Card.DeleteAsync("PDV-0091");
    Console.WriteLine(order.Status); // Cancelled
    ```

---

## POST /card/{referenceId}/complete

Marca uma ordem pendente como concluída por fora do terminal, por exemplo quando o cliente pagou em outro caixa. A ordem `pending` passa a `completed` com `result.resolvedExternally` igual a `true`; esse campo identifica a ordem encerrada por esta rota, sem resultado gravado pela execução no terminal.

Uma ordem que já estava concluída responde `200` com o status atual e o resultado gravado. Se ela foi concluída no terminal, o resultado traz, por exemplo, `result.charge` ou `result.answers`. Se foi concluída por esta rota, repetir a chamada mantém `result.resolvedExternally` igual a `true`. A requisição não tem corpo.

Vídeo: concluir por fora do terminal. O PDV cria uma ordem pendente, conclui por esta rota e a consulta mostra `resolvedExternally` igual a `true`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/fila-de-ordens-conclusao-externa.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `referenceId` | string | O mesmo `referenceId` enviado no `POST /card`, codificado para URL |

**Resposta 200**

```json
{
  "id": "0193a5b4-7c1e-7d2a-9f00-000000000003",
  "referenceId": "PDV-0093",
  "type": "payment",
  "status": "completed",
  "description": "Mesa 7",
  "amount": 45.90,
  "createdAt": 1763560000,
  "updatedAt": 1763560200,
  "lastAttempt": null,
  "result": { "resolvedExternally": true }
}
```

**Erros**

| Código | Quando |
|--------|--------|
| `400` | Corpo da requisição maior que 1 MiB |
| `404` | `"Ordem não encontrada"`: referência sem ordem neste terminal, ordem já removida pela limpeza automática ou terminal não ativado |
| `409` | `"Ordem em execução"` ou `"Ordem cancelada"` |

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X POST http://localhost:9050/card/PDV-0093/complete
    ```

=== "Dart"

    ```dart
    final order = await TefIP.instance.card.complete(referenceId: 'PDV-0093');
    print(order.result?.resolvedExternally); // true
    ```

=== "JavaScript"

    ```js
    const order = await tefip.card.complete('PDV-0093');
    console.log(order.result?.resolvedExternally); // true
    ```

=== "PHP"

    ```php
    <?php
    $order = $tefip->card->complete('PDV-0093');
    var_export($order->result?->resolvedExternally); // true
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.Card;
    import br.com.tefip.sdk.CardResult;

    Card order = tefip.card().complete("PDV-0093");
    System.out.println(
        order.getResult().flatMap(CardResult::getResolvedExternally).orElse(null)); // true
    ```

=== "Kotlin"

    ```kotlin
    val order = tefip.card().complete("PDV-0093")
    println(order.result.flatMap { it.resolvedExternally }.orElse(null)) // true
    ```

=== "C#"

    ```csharp
    using System;

    var order = await tefip.Card.CompleteAsync("PDV-0093");
    Console.WriteLine(order.Result?.ResolvedExternally); // True
    ```

---

## Modelo da ordem

Todas as rotas `/card` respondem com a ordem. Datas em segundos desde a época Unix.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | string | UUIDv7 gerado pelo terminal. Informativo; aparece em `result.charge.groupCardIds` |
| `referenceId` | string | Referência enviada pelo PDV |
| `type` | string | Tipo da ordem |
| `status` | string | `pending`, `executing`, `completed`, `reversed` ou `cancelled` |
| `description` | string | Texto da ordem; ausente quando não informado |
| `amount` | number | Valor em reais (apenas `payment`) |
| `createdAt` | int | Criação da ordem |
| `updatedAt` | int | Última alteração |
| `lastAttempt` | object | Última execução; `null` se a ordem nunca foi executada |
| `result` | object | Resultado; ausente quando não há |

**Valores de `status`**

| Valor | Descrição |
|-------|-----------|
| `pending` | Aguardando o operador. A ordem também volta a este valor depois de uma falha ou interrupção; veja [Como interpretar o resultado](#como-interpretar-o-resultado) |
| `executing` | O operador está executando a ordem |
| `completed` | Ordem concluída |
| `reversed` | Ordem de pagamento concluída cuja transação foi estornada por qualquer caminho: pela fila, por [`POST /transaction/{referenceId}/reversal`](transaction.md#post-transactionreferenceidreversal) ou pelo histórico no terminal. É derivado, não gravado |
| `cancelled` | Cancelada por `DELETE /card/{referenceId}` |

**`lastAttempt`**

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `attemptId` | string | Identificador da execução. Em `payment`, é também a referência da transação no histórico |
| `outcome` | string | `inFlight`, `succeeded`, `failed` ou `interrupted` |
| `message` | string | Motivo da falha ou interrupção. É sempre um texto fixo do TEF IP, nunca o texto da adquirente; uma recusa é `"Pagamento não aprovado pela adquirente."` ou `"Estorno não aprovado pela adquirente."` |
| `finishedAt` | int | Fim da execução |

**`result`**

| Campo | Presente em | Descrição |
|-------|-------------|-----------|
| `charge` | `payment` | Cobrança que concluiu a ordem, compartilhada pelas ordens cobradas juntas |
| `reversal` | `reversal` | `transactionReferenceId` estornada e `alreadyReversed` (a transação já estava estornada) |
| `answers` | `ask`, `ask_form` | Respostas do operador, no mesmo formato de [`POST /ask`](ask.md) |
| `resolvedExternally` | qualquer tipo | `true` quando a ordem foi concluída por `POST /card/{referenceId}/complete` ou pelo operador |

**`result.charge`**

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `transactionReferenceId` | string | Referência da transação no [histórico](transaction.md#get-transactionreferenceid) |
| `chargedTotal` | number | Total cobrado em reais (soma das ordens do grupo) |
| `groupCardIds` | array | `id` das ordens cobradas juntas |
| `groupReferenceIds` | array | `referenceId` das ordens cobradas juntas, na mesma sequência de `groupCardIds` |
| `nsu`, `cAut`, `tBand`, `tPag`, `acquirer` | string | Dados da adquirente; podem ser `null` |
| `installments` | int | Número de parcelas |
| `installmentType` | string | `single`, `seller` ou `buyer` |
