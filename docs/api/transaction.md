# Transações

Endpoints para processar pagamentos, consultar histórico e realizar estornos.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

---

## POST /transaction

Inicia um pagamento no terminal. Se outra operação exclusiva estiver em andamento, o endpoint retorna `503`. Se o app estiver em segundo plano, o TEF IP aguarda até **15 segundos** pelo retorno e responde `503` se o prazo expirar.

!!! info "App em segundo plano"
    Se o TEF IP estiver minimizado, aguarda até **15 s** pelo retorno ao primeiro plano antes de processar — caso contrário retorna `503`. Veja [Comportamento → App em segundo plano](../comportamento.md#app-em-segundo-plano).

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
| `amount` | number | Sim | Valor em reais. Por exemplo, `25.90` representa R$ 25,90. |
| `referenceId` | string | Não | Identificador externo para conciliação, consulta e estorno. Use o número do pedido ou UUID da venda. |
| `installments` | int | Não | Número de parcelas (padrão: `1`) |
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

**Exemplo de requisição — vale-alimentação (`tPag` `"10"`)**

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

**Resposta — 200**

```json
{
  "nsu": "123456",
  "cnpj": "05481336000137",
  "cAut": "123456",
  "txid": null,
  "tBand": "01",
  "tPag": "17",
  "details": {}
}
```

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `nsu` | string | Número sequencial único gerado pelo adquirente |
| `cnpj` | string | CNPJ do adquirente/emissor retornado pelo terminal |
| `cAut` | string | Código de autorização — presente em **crédito/débito**; `null` em PIX |
| `txid` | string | Identificador da transação — presente apenas em **PIX**; `null` nos demais tipos |
| `tBand` | string | Bandeira do cartão retornada pelo adquirente |
| `tPag` | string | Código do tipo de pagamento (ver tabela de `tPag`) |
| `details` | object | Dados adicionais retornados pelo adquirente |

**Resposta — 400** (cabeçalho `X-Caller-Name` inválido)

```json
{
  "code": 400,
  "message": "X-Caller-Name inválido: use de 1 a 64 caracteres entre letras, números, espaço, \".\", \"-\" e \"_\"."
}
```

**Resposta — 503** (app em segundo plano)

```json
{
  "code": 503,
  "message": "Aplicativo em segundo plano. Abra o app para concluir o pagamento."
}
```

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
    // pub.dev/packages/dart_tefip — configure uma vez; demais exemplos nesta página omitem esta etapa
    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final result = await TefIP.instance.transaction.post(
      transactionRequest: TransactionRequestModel(
        type: TefIPTransactionType.pix,
        amount: 50.00,
        referenceId: 'pedido-001',
      ),
      callerName: 'Caixa Loja 1', // opcional — enviado como X-Caller-Name
    );
    print(result.nsu);          // NSU do adquirente
    print(result.txid);         // preenchido em PIX
    print(result.cAut);         // preenchido em crédito/débito
    ```

=== "JavaScript"

    ```js
    // TODO: pacote JavaScript ainda não criado — usando fetch diretamente
    const res = await fetch('http://localhost:9050/transaction', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
        'Content-Type': 'application/json',
        'X-Caller-Name': 'Caixa Loja 1',
      },
      body: JSON.stringify({ tPag: '17', amount: 50.00, referenceId: 'pedido-001' }),
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    // TODO: pacote PHP ainda não criado — usando curl diretamente
    $ch = curl_init('http://localhost:9050/transaction');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        'Content-Type: application/json',
        'X-Caller-Name: Caixa Loja 1',
    ]);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
        'tPag' => '17',
        'amount' => 50.00,
        'referenceId' => 'pedido-001',
    ]));
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    curl_close($ch);
    ```

=== "Ruby"

    ```ruby
    # TODO: pacote Ruby ainda não criado — usando Net::HTTP diretamente
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/transaction')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json', 'X-Caller-Name' => 'Caixa Loja 1')
    req.basic_auth('admin', '1234')
    req.body = { tPag: '17', amount: 50.00, referenceId: 'pedido-001' }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## GET /transaction

Lista todas as transações registradas no terminal.

**Resposta — 200**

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
    // TODO: pacote JavaScript ainda não criado — usando fetch diretamente
    const res = await fetch('http://localhost:9050/transaction', {
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
      },
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    // TODO: pacote PHP ainda não criado — usando curl diretamente
    $ch = curl_init('http://localhost:9050/transaction');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    curl_close($ch);
    ```

=== "Ruby"

    ```ruby
    # TODO: pacote Ruby ainda não criado — usando Net::HTTP diretamente
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/transaction')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## GET /transaction/{referenceId}

Busca uma transação específica pelo identificador externo informado no momento do pagamento.

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `referenceId` | string | Identificador externo da transação |

**Resposta — 200**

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
    print(transaction.cancelledAt);          // DateTime? — null sem estorno
    ```

=== "JavaScript"

    ```js
    // TODO: pacote JavaScript ainda não criado — usando fetch diretamente
    const res = await fetch('http://localhost:9050/transaction/pedido-001', {
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
      },
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    // TODO: pacote PHP ainda não criado — usando curl diretamente
    $referenceId = 'pedido-001';
    $ch = curl_init("http://localhost:9050/transaction/{$referenceId}");
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    curl_close($ch);
    ```

=== "Ruby"

    ```ruby
    # TODO: pacote Ruby ainda não criado — usando Net::HTTP diretamente
    require 'net/http'
    require 'json'

    reference_id = 'pedido-001'
    uri = URI("http://localhost:9050/transaction/#{reference_id}")
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## POST /transaction/{referenceId}/reversal

Realiza o estorno de uma transação pelo seu `referenceId`. Assim como o pagamento, aguarda o app estar em primeiro plano por até **15 segundos**.

Use este caminho sem barra final após `reversal`. O endpoint também retorna `503` quando outra operação exclusiva está em andamento.

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `referenceId` | string | Identificador externo da transação a estornar |

**Cabeçalhos**

| Cabeçalho | Obrigatório | Descrição |
|-----------|:-----------:|-----------|
| `X-Caller-Name` | Não | Nome da integração que pede o estorno. Mesmas regras de `POST /transaction`; veja [Identificação da origem](#identificacao-da-origem) |

Não há corpo na requisição.

**Resposta — 200**

Mesma estrutura de `POST /transaction`.

```json
{
  "nsu": "123456",
  "cnpj": "05481336000137",
  "cAut": "123456",
  "txid": null,
  "tBand": "01",
  "tPag": "17",
  "details": {}
}
```

**Resposta — 400** (cabeçalho `X-Caller-Name` inválido)

```json
{
  "code": 400,
  "message": "X-Caller-Name inválido: use de 1 a 64 caracteres entre letras, números, espaço, \".\", \"-\" e \"_\"."
}
```

**Resposta — 403** (estorno recusado)

Falha na operação de estorno, com a mensagem retornada pela adquirente.

**Resposta — 503** (app em segundo plano)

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
      callerName: 'Caixa Loja 1', // opcional — enviado como X-Caller-Name
    );
    print(result.nsu);
    ```

=== "JavaScript"

    ```js
    // TODO: pacote JavaScript ainda não criado — usando fetch diretamente
    const res = await fetch('http://localhost:9050/transaction/pedido-001/reversal', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
        'X-Caller-Name': 'Caixa Loja 1',
      },
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    // TODO: pacote PHP ainda não criado — usando curl diretamente
    $referenceId = 'pedido-001';
    $ch = curl_init("http://localhost:9050/transaction/{$referenceId}/reversal");
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['X-Caller-Name: Caixa Loja 1']);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    curl_close($ch);
    ```

=== "Ruby"

    ```ruby
    # TODO: pacote Ruby ainda não criado — usando Net::HTTP diretamente
    require 'net/http'
    require 'json'

    reference_id = 'pedido-001'
    uri = URI("http://localhost:9050/transaction/#{reference_id}/reversal")
    req = Net::HTTP::Post.new(uri, 'X-Caller-Name' => 'Caixa Loja 1')
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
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
    `X-Caller-Name` é apenas uma identificação para auditoria — qualquer cliente pode enviar qualquer valor. A autenticação continua sendo o Basic Auth. Não envie dados pessoais, de cartão ou segredos nesse cabeçalho.
