# Transações

Endpoints para processar pagamentos, consultar histórico e realizar estornos.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

---

!!! note "Vídeos de demonstração"
    Os vídeos usam o simulador e dados fictícios. Nenhuma cobrança real é feita.

Vídeo: fluxo completo. O PDV cobra R$ 34,90 em PIX, consulta a transação, estorna e consulta o histórico.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/pagamentos-cobrar-estornar-e-consultar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

---

## POST /transaction

Inicia um pagamento no terminal. Se outra operação exclusiva estiver em andamento, o endpoint retorna `503`.

!!! info "App em segundo plano"
    Se o TEF IP estiver minimizado, ele aguarda até 15 segundos pelo retorno ao primeiro plano antes de chamar a adquirente. Se o prazo expirar, responde `503`. Veja [App em segundo plano](../comportamento.md#app-em-segundo-plano).

Vídeo: cobrar. O PDV envia `POST /transaction` com `X-Caller-Name`, a cobrança é aprovada no simulador e o PDV recebe `tPag`, `nsu` e `cAut`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/pagamentos-cobrar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "tPag": "17",
  "amount": 50.00,
  "referenceId": "pedido-001",
  "installments": 1,
  "installmentType": "single",
  "details": {}
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `tPag` | string | Sim | Tipo de pagamento (ver tabela abaixo) |
| `amount` | number | Sim | Valor em reais, maior que zero e com no máximo duas casas decimais. Por exemplo, `25.90` representa R$ 25,90. Fora disso, a resposta é `400` e nada é enviado à adquirente |
| `referenceId` | string | Não | Identificador externo para conciliação, consulta e estorno. Use o número do pedido ou o UUID da venda, sem espaços, acentos, `/`, `?`, `#` ou `%`: o TEF IP não decodifica a referência na URL de consulta e de estorno. Uma referência já registrada no terminal responde `403` |
| `installments` | int | Não | Número de parcelas (padrão: `1`). Com `installmentType` `single`, a cobrança é feita em uma parcela |
| `installmentType` | string | Não | Modalidade de parcelamento (padrão: `"single"`) |
| `details` | object | Não | Metadados adicionais da transação |

!!! warning "referenceId é necessário para estornos"
    Se o PDV omitir `referenceId`, o TEF IP registra o NSU da adquirente como referência ou gera um UUID quando o NSU está vazio ou ausente. Consulte `GET /transaction` para obter a referência registrada.

**Cabeçalhos**

| Cabeçalho | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `X-Caller-Name` | Não | Nome da integração que chama a API, por exemplo o nome do seu PDV (`Caixa Loja 1`). Veja [Identificação da origem](#identificacao-da-origem) |

**Valores de `tPag`**

| Valor | Descrição |
|-------|-----------|
| `"01"` | Dinheiro |
| `"03"` | Crédito |
| `"04"` | Débito |
| `"05"` | Cartão-presente |
| `"10"` | Vale alimentação |
| `"11"` | Vale refeição |
| `"13"` | Vale combustível |
| `"17"` | PIX |
| `"99"` | Desconhecido |

**Valores de `installmentType`**

| Valor | Descrição |
|-------|-----------|
| `"single"` | Pagamento à vista (padrão) |
| `"seller"` | Parcelado pelo lojista (sem juros ao comprador) |
| `"buyer"` | Parcelado pelo comprador (juros ao comprador) |

**Exemplo de requisição: vale-alimentação (`tPag` `"10"`)**

```json
{
  "tPag": "10",
  "amount": 80.00,
  "referenceId": "pedido-002",
  "installments": 1,
  "installmentType": "single"
}
```

```bash
curl -u admin:1234 \
     -H "Content-Type: application/json" \
     -X POST http://localhost:9050/transaction \
     -d '{"tPag":"10","amount":80.00,"referenceId":"pedido-002"}'
```

Para vale-refeição use `"tPag": "11"`; para vale-combustível, `"tPag": "13"`. O restante do corpo é igual.

**Resposta 200**

```json
{
  "nsu": "123456",
  "cnpj": "05481336000137",
  "cAut": "123456",
  "txid": null,
  "tBand": "01",
  "tPag": "17",
  "details": {},
  "acquirer": "Stone"
}
```

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `nsu` | string | Número sequencial único gerado pela adquirente |
| `cnpj` | string | CNPJ da adquirente ou do emissor retornado pelo terminal |
| `cAut` | string | Código de autorização, presente em crédito e débito; `null` em PIX |
| `txid` | string | Identificador da transação, presente apenas em PIX; `null` nos demais tipos |
| `tBand` | string | Bandeira do cartão retornada pela adquirente |
| `tPag` | string | Código do tipo de pagamento (ver tabela de `tPag`) |
| `details` | object | Dados adicionais retornados pela adquirente |
| `acquirer` | string | Nome da adquirente que processou a transação |

Todos os campos podem ser `null`, conforme a adquirente.

**Resposta 400** (cabeçalho `X-Caller-Name` inválido)

```json
{
  "code": 400,
  "message": "Requisição inválida: X-Caller-Name inválido: use de 1 a 64 caracteres entre letras, números, espaço, \".\", \"-\" e \"_\"."
}
```

**Resposta 400** (`amount` inválido)

```json
{
  "code": 400,
  "message": "Requisição inválida: amount deve ser maior que zero e ter no máximo duas casas decimais"
}
```

Um corpo que não é JSON também responde `400` com a mensagem iniciada por `Requisição inválida:`. Pela comunicação remota (relay), a mensagem de `400` é apenas `Requisição inválida`.

**Resposta 403** (pagamento recusado)

Recusa ou cancelamento na adquirente, com a mensagem retornada por ela. O corpo tem só `message`, sem `code`:

```json
{
  "message": "ReferenceId já existe"
}
```

O exemplo acima é a resposta para um `referenceId` que já está registrado no terminal. Nesse caso, nada é enviado à adquirente.

**Resposta 500** (resultado desconhecido)

```json
{
  "code": -1,
  "message": "Erro inesperado ocorreu!"
}
```

Erro inesperado no terminal. Inclui o caso em que a adquirente aprovou a cobrança e a gravação no terminal falhou, por isso não repita a cobrança automaticamente: confirme no terminal ou na adquirente antes de cobrar de novo. Veja [como tratar resultado desconhecido](../sdks.md#resultado-desconhecido) em cada SDK.

**Resposta 503** (outra operação em andamento)

```json
{
  "code": 503,
  "message": "Aplicativo ocupado realizando outra operação, tente mais tarde!"
}
```

**Resposta 503** (app em segundo plano)

```json
{
  "code": 503,
  "message": "Aplicativo em segundo plano. Abra o app para concluir o pagamento."
}
```

Nos dois casos de `503`, nada foi enviado à adquirente.

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -H "X-Caller-Name: Caixa Loja 1" \
         -X POST http://localhost:9050/transaction \
         -d '{"tPag":"17","amount":50.00,"referenceId":"pedido-001"}'
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final result = await TefIP.instance.transaction.post(
      transactionRequest: TransactionRequestModel(
        type: TefIPTransactionType.pix,
        amount: 50.00,
        referenceId: 'pedido-001',
      ),
      callerName: 'Caixa Loja 1', // opcional, enviado como X-Caller-Name
    );
    print(result.nsu);          // NSU da adquirente
    print(result.txid);         // preenchido em PIX
    print(result.cAut);         // preenchido em crédito/débito
    ```

=== "JavaScript"

    ```js
    // @tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import { TefIP, TefIPTransactionType } from '@tefip/sdk';

    const tefip = new TefIP({
      baseUrl: 'http://localhost:9050',
      username: 'admin',
      password: '1234',
    });

    const result = await tefip.transaction.post(
      {
        tPag: TefIPTransactionType.pix,
        amount: 50.00,
        referenceId: 'pedido-001',
      },
      { callerName: 'Caixa Loja 1' }, // opcional, enviado como X-Caller-Name
    );
    console.log(result.nsu); // NSU da adquirente
    console.log(result.txid); // preenchido em PIX
    console.log(result.cAut); // preenchido em crédito/débito
    ```

=== "PHP"

    ```php
    <?php
    // tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    require __DIR__ . '/vendor/autoload.php';

    use TefIP\Enum\TransactionType;
    use TefIP\Model\Transaction\TransactionRequest;
    use TefIP\TefIP;

    $tefip = new TefIP(
        baseUrl: 'http://localhost:9050',
        username: 'admin',
        password: '1234',
    );

    $result = $tefip->transaction->post(
        new TransactionRequest(
            tPag: TransactionType::Pix,
            amount: 50.00,
            referenceId: 'pedido-001',
        ),
        callerName: 'Caixa Loja 1', // opcional, enviado como X-Caller-Name
    );
    echo $result->nsu, PHP_EOL; // NSU da adquirente
    echo $result->txid, PHP_EOL; // preenchido em PIX
    echo $result->cAut, PHP_EOL; // preenchido em crédito/débito
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/transaction')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json', 'X-Caller-Name' => 'Caixa Loja 1')
    req.basic_auth('admin', '1234')
    req.body = { tPag: '17', amount: 50.00, referenceId: 'pedido-001' }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.MoneyCallOptions;
    import br.com.tefip.sdk.TefIPClient;
    import br.com.tefip.sdk.TransactionRequest;
    import br.com.tefip.sdk.TransactionResponse;
    import br.com.tefip.sdk.TransactionType;
    import java.math.BigDecimal;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    TransactionRequest request =
        TransactionRequest.builder(TransactionType.PIX, new BigDecimal("50.00"))
            .referenceId("pedido-001")
            .build();
    // callerName é opcional, enviado como X-Caller-Name
    TransactionResponse result =
        tefip.transaction().post(request, MoneyCallOptions.callerName("Caixa Loja 1"));
    System.out.println(result.getNsu().orElse(null)); // NSU da adquirente
    System.out.println(result.getTxid().orElse(null)); // preenchido em PIX
    System.out.println(result.getCAut().orElse(null)); // preenchido em crédito/débito
    ```

=== "Kotlin"

    ```kotlin
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.MoneyCallOptions
    import br.com.tefip.sdk.TefIPClient
    import br.com.tefip.sdk.TransactionRequest
    import br.com.tefip.sdk.TransactionType
    import java.math.BigDecimal

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val request = TransactionRequest.builder(TransactionType.PIX, BigDecimal("50.00"))
        .referenceId("pedido-001")
        .build()
    val result = tefip.transaction().post(
        request,
        MoneyCallOptions.callerName("Caixa Loja 1"), // opcional, enviado como X-Caller-Name
    )
    println(result.nsu.orElse(null)) // NSU da adquirente
    println(result.txid.orElse(null)) // preenchido em PIX
    println(result.cAut.orElse(null)) // preenchido em crédito/débito
    ```

=== "C#"

    ```csharp
    // TefIP.Sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    using System;
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var result = await tefip.Transaction.PostAsync(
        new TransactionRequest(TransactionType.Pix, 50.00m, "pedido-001"),
        callerName: "Caixa Loja 1"); // opcional, enviado como X-Caller-Name
    Console.WriteLine(result.Nsu);  // NSU da adquirente
    Console.WriteLine(result.Txid); // preenchido em PIX
    Console.WriteLine(result.CAut); // preenchido em crédito/débito
    ```

---

## GET /transaction

Lista todas as transações registradas no terminal. Durante um pagamento ou outra operação exclusiva, responde `503` como as demais rotas sujeitas ao [servidor ocupado](../comportamento.md#servidor-ocupado).

Vídeo: consultar. Um pagamento aprovado é consultado por `GET /transaction/{referenceId}` e depois no histórico, por `GET /transaction`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/pagamentos-consultar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

Array com os registros do histórico. Cada registro tem os mesmos campos retornados por [`GET /transaction/{referenceId}`](#get-transactionreferenceid). O valor em `amount` está em reais e as datas usam segundos desde a época Unix.

```json
[
  {
    "referenceId": "pedido-001",
    "type": "debit",
    "transactionStatus": "paid",
    "installmentType": "single",
    "amount": 25.9,
    "installments": 1,
    "nsu": "123456",
    "cnpj": "00000000000000",
    "cAut": "123456",
    "tBand": "01",
    "tPag": "04",
    "txid": null,
    "acquirer": "Stone",
    "createdAt": 1764600000,
    "updatedAt": 1764600000,
    "cancelledAt": null,
    "paymentDetails": {},
    "reversalDetails": null,
    "chargeOrigin": "api",
    "chargeIdentification": "Caixa Loja 1",
    "reversalOrigin": null,
    "reversalIdentification": null
  }
]
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         http://localhost:9050/transaction
    ```

=== "Dart"

    ```dart
    final transactions = await TefIP.instance.transaction.getAll();
    for (final t in transactions) {
      print(t.nsu);
    }
    ```

=== "JavaScript"

    ```js
    const transactions = await tefip.transaction.getAll();
    for (const transaction of transactions) {
      console.log(transaction.nsu);
    }
    ```

=== "PHP"

    ```php
    <?php
    $transactions = $tefip->transaction->getAll();
    foreach ($transactions as $transaction) {
        echo $transaction->nsu, PHP_EOL;
    }
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/transaction')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.TransactionRecord;
    import java.util.List;

    List<TransactionRecord> transactions = tefip.transaction().getAll();
    for (TransactionRecord transaction : transactions) {
      System.out.println(transaction.getNsu().orElse(null));
    }
    ```

=== "Kotlin"

    ```kotlin
    val transactions = tefip.transaction().getAll()
    for (transaction in transactions) {
        println(transaction.nsu.orElse(null))
    }
    ```

=== "C#"

    ```csharp
    using System;

    var transactions = await tefip.Transaction.GetAllAsync();
    foreach (var transaction in transactions)
    {
        Console.WriteLine(transaction.Nsu);
    }
    ```

---

## GET /transaction/{referenceId}

Busca uma transação pelo identificador externo informado no momento do pagamento. Durante um pagamento ou outra operação exclusiva, responde `503`.

O vídeo de consulta, em [GET /transaction](#get-transaction), também mostra esta rota.

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `referenceId` | string | Identificador externo da transação. O TEF IP não decodifica a referência na URL: use referências sem espaços, acentos, `/`, `?`, `#` ou `%` |

**Resposta 200**

```json
{
  "referenceId": "pedido-001",
  "type": "debit",
  "transactionStatus": "paid",
  "installmentType": "single",
  "amount": 25.9,
  "installments": 1,
  "nsu": "123456",
  "cnpj": "00000000000000",
  "cAut": "123456",
  "tBand": "01",
  "tPag": "04",
  "txid": null,
  "acquirer": "Stone",
  "createdAt": 1764600000,
  "updatedAt": 1764600000,
  "cancelledAt": null,
  "paymentDetails": {},
  "reversalDetails": null,
  "chargeOrigin": "api",
  "chargeIdentification": "Caixa Loja 1",
  "reversalOrigin": null,
  "reversalIdentification": null
}
```

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `referenceId` | string | Referência registrada da transação |
| `type` | string | `credit`, `debit`, `pix`, `money`, `voucherFood`, `voucherMeal`, `voucherFuel`, `gift`, `veroWallet`, `unknown`, `adm`, `cancel` ou `cancelDigitalWallet` |
| `transactionStatus` | string | `pending`, `paid`, `cancelled` ou `unknown` |
| `installmentType` | string | `single`, `seller` ou `buyer` |
| `amount` | number | Valor da transação em reais |
| `installments` | int | Número de parcelas |
| `nsu`, `cnpj`, `cAut`, `tBand`, `tPag`, `txid`, `acquirer` | string | Dados retornados pela adquirente; podem ser `null` |
| `createdAt` | int | Criação do registro (segundos desde a época Unix) |
| `updatedAt` | int | Última alteração do registro |
| `cancelledAt` | int | Data do estorno confirmado; `null` enquanto não houver estorno e em registros antigos |
| `paymentDetails` | object | Dados adicionais da cobrança retornados pela adquirente |
| `reversalDetails` | object | Dados adicionais do estorno; `null` enquanto não houver estorno |
| `chargeOrigin` | string | Quem iniciou a cobrança: `api` ou `terminal`. Veja [Identificação da origem](#identificacao-da-origem) |
| `chargeIdentification` | string | Valor do cabeçalho `X-Caller-Name` enviado na cobrança |
| `reversalOrigin` | string | Quem iniciou o estorno: `api` ou `terminal`; `null` enquanto não houver estorno |
| `reversalIdentification` | string | Valor do cabeçalho `X-Caller-Name` enviado no estorno |

**Resposta 404** (nenhuma transação com esse `referenceId`)

```json
{
  "code": 404,
  "message": "Transação não encontrada"
}
```

!!! warning "Não encontrada não prova que não houve cobrança"
    O terminal grava a transação depois que a adquirente responde. Se a gravação falhar, a cobrança pode ter sido aprovada sem deixar registro. Quando a cobrança terminou sem resposta, confirme no terminal ou na adquirente antes de cobrar de novo.

Versões anteriores do TEF IP respondem `500` em vez de `404` para um `referenceId` inexistente.

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         http://localhost:9050/transaction/pedido-001
    ```

=== "Dart"

    ```dart
    final transaction = await TefIP.instance.transaction.get(referenceId: 'pedido-001');
    print(transaction.nsu);
    print(transaction.chargeOrigin);         // TefIPTransactionOrigin.api
    print(transaction.chargeIdentification); // Caixa Loja 1
    print(transaction.cancelledAt);          // DateTime?, null sem estorno
    ```

=== "JavaScript"

    ```js
    const transaction = await tefip.transaction.get('pedido-001');
    console.log(transaction.nsu);
    console.log(transaction.chargeOrigin); // 'api'
    console.log(transaction.chargeIdentification); // Caixa Loja 1
    console.log(transaction.cancelledAt); // Date, null sem estorno
    ```

=== "PHP"

    ```php
    <?php
    $transaction = $tefip->transaction->get('pedido-001');
    echo $transaction->nsu, PHP_EOL;
    echo $transaction->chargeOrigin?->value, PHP_EOL; // api
    echo $transaction->chargeIdentification, PHP_EOL; // Caixa Loja 1
    echo $transaction->cancelledAt?->format(DATE_ATOM), PHP_EOL; // DateTimeImmutable, null sem estorno
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    reference_id = 'pedido-001'
    uri = URI("http://localhost:9050/transaction/#{reference_id}")
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.TransactionRecord;

    TransactionRecord transaction = tefip.transaction().get("pedido-001");
    System.out.println(transaction.getNsu().orElse(null));
    System.out.println(transaction.getChargeOrigin().orElse(null)); // TransactionOrigin.API
    System.out.println(transaction.getChargeIdentification().orElse(null)); // Caixa Loja 1
    System.out.println(transaction.getCancelledAt().orElse(null)); // Instant, null sem estorno
    ```

=== "Kotlin"

    ```kotlin
    val transaction = tefip.transaction().get("pedido-001")
    println(transaction.nsu.orElse(null))
    println(transaction.chargeOrigin.orElse(null)) // TransactionOrigin.API
    println(transaction.chargeIdentification.orElse(null)) // Caixa Loja 1
    println(transaction.cancelledAt.orElse(null)) // Instant, null sem estorno
    ```

=== "C#"

    ```csharp
    using System;

    var transaction = await tefip.Transaction.GetAsync("pedido-001");
    Console.WriteLine(transaction.Nsu);
    Console.WriteLine(transaction.ChargeOrigin);         // Api
    Console.WriteLine(transaction.ChargeIdentification); // Caixa Loja 1
    Console.WriteLine(transaction.CancelledAt);          // DateTimeOffset?, null sem estorno
    ```

---

## POST /transaction/{referenceId}/reversal

Estorna uma transação pelo seu `referenceId`. Como no pagamento, aguarda até 15 segundos pelo app em primeiro plano e retorna `503` quando outra operação exclusiva está em andamento.

Use este caminho sem barra final depois de `reversal`.

Vídeo: estornar. O PDV consulta o pagamento, envia o estorno, que é aprovado no simulador, e consulta de novo: `transactionStatus` passa a `cancelled`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/pagamentos-cancelar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `referenceId` | string | Identificador externo da transação a estornar, sem codificação (veja [`GET /transaction/{referenceId}`](#get-transactionreferenceid)) |

**Cabeçalhos**

| Cabeçalho | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `X-Caller-Name` | Não | Nome da integração que pede o estorno. Mesmas regras de `POST /transaction`; veja [Identificação da origem](#identificacao-da-origem) |

Não há corpo na requisição.

**Resposta 200**

Mesma estrutura de `POST /transaction`.

```json
{
  "nsu": "123456",
  "cnpj": "05481336000137",
  "cAut": "123456",
  "txid": null,
  "tBand": "01",
  "tPag": "17",
  "details": {},
  "acquirer": "Stone"
}
```

**Resposta 400** (cabeçalho `X-Caller-Name` inválido)

```json
{
  "code": 400,
  "message": "Requisição inválida: X-Caller-Name inválido: use de 1 a 64 caracteres entre letras, números, espaço, \".\", \"-\" e \"_\"."
}
```

**Resposta 403** (estorno recusado)

Recusa na adquirente. O corpo tem só `message`, com a mensagem retornada por ela.

**Resposta 404** (nenhuma transação com esse `referenceId`; nada foi estornado)

```json
{
  "code": 404,
  "message": "Transação não encontrada"
}
```

Versões anteriores do TEF IP respondem `500` nesse caso.

**Resposta 500**

```json
{
  "code": -1,
  "message": "Erro inesperado ocorreu!"
}
```

Transação já cancelada, ou estorno aprovado pela adquirente cuja gravação no terminal falhou. Os dois casos têm a mesma resposta. Não repita o estorno automaticamente: confirme no terminal ou na adquirente antes de tentar de novo.

**Resposta 503** (outra operação em andamento ou app em segundo plano)

Mesmas mensagens de `POST /transaction`; em segundo plano, a mensagem termina com "concluir o estorno":

```json
{
  "code": 503,
  "message": "Aplicativo em segundo plano. Abra o app para concluir o estorno."
}
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "X-Caller-Name: Caixa Loja 1" \
         -X POST http://localhost:9050/transaction/pedido-001/reversal
    ```

=== "Dart"

    ```dart
    final result = await TefIP.instance.reversal.post(
      referenceId: 'pedido-001',
      callerName: 'Caixa Loja 1', // opcional, enviado como X-Caller-Name
    );
    print(result.nsu);
    ```

=== "JavaScript"

    ```js
    const result = await tefip.reversal.post('pedido-001', {
      callerName: 'Caixa Loja 1', // opcional, enviado como X-Caller-Name
    });
    console.log(result.nsu);
    ```

=== "PHP"

    ```php
    <?php
    $result = $tefip->reversal->post(
        'pedido-001',
        callerName: 'Caixa Loja 1', // opcional, enviado como X-Caller-Name
    );
    echo $result->nsu, PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    reference_id = 'pedido-001'
    uri = URI("http://localhost:9050/transaction/#{reference_id}/reversal")
    req = Net::HTTP::Post.new(uri, 'X-Caller-Name' => 'Caixa Loja 1')
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.MoneyCallOptions;
    import br.com.tefip.sdk.TransactionResponse;

    // callerName é opcional, enviado como X-Caller-Name
    TransactionResponse result =
        tefip.reversal().post("pedido-001", MoneyCallOptions.callerName("Caixa Loja 1"));
    System.out.println(result.getNsu().orElse(null));
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.MoneyCallOptions

    val result = tefip.reversal().post(
        "pedido-001",
        MoneyCallOptions.callerName("Caixa Loja 1"), // opcional, enviado como X-Caller-Name
    )
    println(result.nsu.orElse(null))
    ```

=== "C#"

    ```csharp
    using System;

    var result = await tefip.Reversal.PostAsync(
        "pedido-001",
        callerName: "Caixa Loja 1"); // opcional, enviado como X-Caller-Name
    Console.WriteLine(result.Nsu);
    ```

---

## Identificação da origem

Cada cobrança e cada estorno confirmados registram no histórico quem os iniciou. A origem é sempre definida pelo TEF IP, nunca pelo PDV.

| Origem | Quando |
|--------|--------|
| `api` | Requisição a `POST /transaction` ou `POST /transaction/{referenceId}/reversal`, feita pelo PDV na rede local ou pela comunicação remota (relay) |
| `terminal` | Operação feita pelo operador no aparelho: [fila de ordens](card.md), pagamento manual ou estorno pelo histórico de transações |

Com origem `api`, o PDV pode enviar o cabeçalho opcional `X-Caller-Name` com o nome da integração. O valor é gravado em `chargeIdentification` (cobrança) ou `reversalIdentification` (estorno); com origem `terminal`, esses campos ficam `null`. Um estorno nunca altera os campos da cobrança. Transações registradas antes desse recurso têm os quatro campos `null`.

**Regras do `X-Caller-Name`**

- Espaços no início e no fim são removidos. Um valor vazio equivale a não enviar o cabeçalho.
- De 1 a 64 caracteres entre letras sem acento, números, espaço, `.`, `-` e `_`.
- Um valor fora dessas regras responde `400` antes de qualquer chamada à adquirente. A mensagem de erro não repete o valor recebido.

!!! warning "Não é autenticação"
    `X-Caller-Name` é apenas uma identificação para auditoria: qualquer cliente pode enviar qualquer valor. A autenticação continua sendo o Basic Auth. Não envie dados pessoais, de cartão ou segredos nesse cabeçalho.

Vídeo: cobrança iniciada no terminal. Pelo botão **Cobrar agora**, o operador cobra R$ 25,90 no débito. Em **Transações**, o detalhe mostra **Cobrança feita por: Terminal**.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/pagamento-cobrar-agora-transacoes-detalhes.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>
