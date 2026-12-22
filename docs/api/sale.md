# Venda

Endpoints para montar a venda na tela do terminal: abrir a venda, adicionar itens, pagamentos, descontos e acréscimos, e finalizar ou cancelar. A venda só mostra ao cliente o que está sendo vendido. A cobrança é feita à parte, em `POST /transaction`.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

!!! info "Fluxo de venda"
    Inicie a venda, adicione itens e pagamentos e, no fim, finalize ou cancele. Apenas uma venda pode estar ativa por vez.

---

## Ciclo de vida da venda

A venda é uma sessão aberta no terminal que acumula itens, pagamentos, descontos e acréscimos. Ela fica só na memória do app: nada é gravado no terminal, e reiniciar o TEF IP descarta a venda ativa. O PDV continua sendo o registro da venda.

!!! note "Vídeos de demonstração"
    Os vídeos desta página usam dados fictícios. Os pagamentos exibidos são só informados na venda; nenhuma cobrança é feita. O PDV de demonstração resume ou corta algumas respostas; o formato completo está em [Forma das respostas](#forma-das-respostas).

Vídeo: visão geral. Abre a venda, adiciona item, desconto e pagamento PIX e finaliza. As respostas desta gravação omitem campos como `canceled` e `additionalInfo`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/vendas-visao-geral.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

### Fluxo de estados

```mermaid
stateDiagram-v2
    [*] --> Aberta: POST /sale
    Aberta --> Finalizada: POST /sale/finalize
    Aberta --> Cancelada: POST /sale/cancel
    Finalizada --> [*]
    Cancelada --> [*]
```

Com a venda aberta, as rotas abaixo alteram o conteúdo sem mudar o estado.

| O que muda | Rotas |
|---|---|
| Dados da venda | `PATCH /sale`, `DELETE /sale/clear` |
| Itens | `POST /sale/item`, `PATCH` e `DELETE /sale/item/{itemId}`, `POST /sale/item/{itemId}/cancel`, `DELETE /sale/item/clear` |
| Pagamentos | `POST /sale/payment`, `PATCH` e `DELETE /sale/payment/{paymentId}`, `DELETE /sale/payment/clear` |
| Descontos | `POST /sale/discount`, `PATCH` e `DELETE /sale/discount/{discountId}`, `DELETE /sale/discount/clear` |
| Acréscimos | `POST /sale/addition`, `PATCH` e `DELETE /sale/addition/{additionId}`, `DELETE /sale/addition/clear` |

### Regras

1. **Exclusividade**: apenas uma venda pode estar ativa por vez. `POST /sale` com uma venda aberta retorna `409` e não altera a venda existente.
2. **Venda ativa obrigatória**: todas as rotas, exceto `POST /sale`, exigem uma venda aberta; sem ela, retornam `404` (`Nenhuma venda ativa`).
3. **Sem documento fiscal**: a venda alimenta apenas a tela de venda do terminal. O TEF IP não imprime cupom nem DANFE a partir dela; para imprimir, use [Impressão](print.md).
4. **Pagamento financeiro**: a venda registra o que foi vendido e como foi pago, mas não cobra nada. A cobrança no cartão ou PIX é feita em [`POST /transaction`](transaction.md). Finalize a venda depois de confirmar a aprovação da transação.
5. **Servidor ocupado**: enquanto um pagamento, estorno ou impressão está em andamento, as rotas de venda retornam `503`. Veja [Servidor ocupado](../comportamento.md#servidor-ocupado).
6. **Encerramento**: ao finalizar ou cancelar, o TEF IP descarta a venda, fecha as telas de exibição abertas (`/display`) e mostra a tela de resultado.

### Identificadores

Itens, pagamentos, descontos e acréscimos são endereçados pelo `id` que o PDV envia. Use ids sem espaços, acentos, `/`, `?`, `#` ou `%`, e diferentes de `clear`: o TEF IP não decodifica o caminho, e `DELETE /sale/item/clear` (e equivalentes) remove todos os registros. No SDK Dart, essa validação antes do envio foi adicionada na [versão 1.7.0](../sdk-dart.md#valores-e-validacoes).

!!! warning "O servidor não recusa um `id` repetido"
    O `400` de duplicidade só ocorre quando o registro enviado é idêntico (todos os campos iguais) a um que já está na venda. Um `id` repetido com outros campos é aceito e o registro entra duas vezes; `PATCH` e `DELETE` por `id` passam a afetar só o primeiro. Garanta ids únicos no PDV.

---

## Forma das respostas

- `POST`/`PATCH` de um registro (item, pagamento, desconto, acréscimo) retornam o próprio registro criado ou atualizado.
- `DELETE`, `clear`, `POST /sale/item/{itemId}/cancel` e as rotas de cabeçalho (`GET`/`POST`/`PATCH /sale`) retornam o cupom completo (`SaleCoupon`), com o estado atual da venda.
- `POST /sale/finalize` e `POST /sale/cancel` retornam apenas `{ "message": "..." }`.

O cupom completo (`SaleCoupon`) tem o seguinte formato:

```json
{
  "sale": {
    "customerDocument": "123.456.789-00",
    "customerName": "João Silva",
    "sellerName": "Maria",
    "additionalInfo": "Balcão 3",
    "total": null
  },
  "items": [],
  "payments": [],
  "discounts": [],
  "additions": [],
  "summary": {
    "subtotal": 0,
    "surcharge": 0,
    "discount": 0,
    "itemDiscount": 0,
    "itemAddition": 0,
    "total": 0
  }
}
```

!!! note "Valores monetários em reais"
    Todos os valores (`unitPrice`, `total`, `value`, `discount`, `addition` etc.) são números em reais (ex.: `10.50`), não em centavos. O `discount` do item e o `value` dos descontos e acréscimos da venda são gravados em módulo: enviar `-5.00` equivale a `5.00`. O `addition` do item é gravado como enviado.

### Cálculo do resumo (`summary`)

O TEF IP recalcula o `summary` a cada alteração de itens, descontos e acréscimos. Pagamentos não entram no cálculo.

| Campo | Cálculo |
|-------|---------|
| `subtotal` | Soma do `total` dos itens não cancelados. O servidor não recalcula `quantity` × `unitPrice`. |
| `discount` | Soma do `value` dos descontos da venda (`discounts`) |
| `surcharge` | Soma do `value` dos acréscimos da venda (`additions`) |
| `itemDiscount` | Soma do `discount` dos itens não cancelados (informativo) |
| `itemAddition` | Soma do `addition` dos itens não cancelados (informativo) |
| `total` | `subtotal - discount + surcharge`, ou o `sale.total` enviado pelo PDV, quando houver |

`itemDiscount` e `itemAddition` não entram no `total`: o `total` de cada item já deve trazer o desconto e o acréscimo do item. Os valores calculados são arredondados para 2 casas pela ABNT NBR 5891 (empate vai para o dígito par). O `sale.total` enviado em `POST /sale` ou `PATCH /sale` é mantido como enviado.

### Erros comuns

| Status | Corpo | Quando |
|--------|-------|--------|
| `400` | `{"code": 400, "message": "Requisição inválida: ..."}` | Corpo que não é JSON válido, incluindo corpo vazio nas rotas que recebem corpo, exceto finalize e cancel (envie ao menos `{}` em `POST /sale` e `PATCH /sale`) |
| `400` | `{"code": 400, "message": "Item já existente na venda!"}` (e equivalentes) | Registro idêntico já está na venda |
| `404` | `{"code": 404, "message": "Nenhuma venda ativa"}` | Qualquer rota, exceto `POST /sale`, sem venda aberta |
| `404` | `{"code": 404, "message": "Item não encontrado"}` | `PATCH`, `DELETE` ou `cancel` com `itemId` inexistente. Para os outros registros: `Pagamento não encontrado`, `Desconto não encontrado`, `Acréscimo não encontrado` |
| `409` | `{"code": 409, "message": "Já existe uma venda ativa!"}` | `POST /sale` com uma venda aberta |
| `500` | `{"code": -1, "message": "Erro inesperado ocorreu!"}` | Campo obrigatório ausente ou com tipo errado (ex.: `quantity` como texto, `tPag` como número) |
| `503` | `{"code": 503, "message": "Aplicativo ocupado realizando outra operação, tente mais tarde!"}` | Pagamento, estorno ou impressão em andamento |

---

## GET /sale

Retorna o estado da venda ativa (o cupom completo).

Vídeo: consultar a venda ativa, com item, desconto, acréscimo e pagamento.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-consultar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)).

**Resposta 404** (nenhuma venda aberta)

```json
{ "code": 404, "message": "Nenhuma venda ativa" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         http://localhost:9050/sale
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final coupon = await TefIP.instance.sale.get();
    print('Total: ${coupon.summary.total}');
    ```

=== "JavaScript"

    ```js
    // @tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import { TefIP } from '@tefip/sdk';

    const tefip = new TefIP({
      baseUrl: 'http://localhost:9050',
      username: 'admin',
      password: '1234',
    });

    const coupon = await tefip.sale.get();
    console.log(`Total: ${coupon.summary.total}`);
    ```

=== "PHP"

    ```php
    <?php
    // tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    require __DIR__ . '/vendor/autoload.php';

    use TefIP\TefIP;

    $tefip = new TefIP(
        baseUrl: 'http://localhost:9050',
        username: 'admin',
        password: '1234',
    );

    $coupon = $tefip->sale->get();
    echo "Total: {$coupon->summary->total}", PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.SaleCoupon;
    import br.com.tefip.sdk.TefIPClient;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    SaleCoupon coupon = tefip.sale().get();
    System.out.println("Total: " + coupon.getSummary().getTotal());
    ```

=== "Kotlin"

    ```kotlin
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.TefIPClient

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val coupon = tefip.sale().get()
    println("Total: ${coupon.summary.total}")
    ```

=== "C#"

    ```csharp
    // TefIP.Sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    using System;
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var coupon = await tefip.Sale.GetAsync();
    Console.WriteLine($"Total: {coupon.Summary.Total}");
    ```

---

## POST /sale

Inicia uma nova venda e abre a tela de venda no terminal. Retorna `409` se já existir uma venda ativa.

Vídeo: iniciar a venda com cliente, vendedor e informação adicional.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-iniciar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

Todos os campos são opcionais, mas o corpo precisa ser um JSON válido: envie ao menos `{}`.

```json
{
  "customerDocument": "123.456.789-00",
  "customerName": "João Silva",
  "sellerName": "Maria",
  "additionalInfo": "Balcão 3"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `customerDocument` | string | Não | CPF ou CNPJ do cliente (texto livre, sem validação) |
| `customerName` | string | Não | Nome do cliente exibido no terminal |
| `sellerName` | string | Não | Nome do vendedor exibido no terminal |
| `additionalInfo` | string | Não | Informação adicional exibida no terminal (mesa, comanda etc.) |
| `total` | number | Não | Total final da venda em reais. Quando enviado, substitui o `summary.total` calculado (ver [Cálculo do resumo](#calculo-do-resumo-summary)) |

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)).

**Resposta 409** (já existe uma venda ativa)

```json
{ "code": 409, "message": "Já existe uma venda ativa!" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/sale \
         -d '{"customerName":"João Silva","sellerName":"Maria"}'
    ```

=== "Dart"

    ```dart
    final coupon = await TefIP.instance.sale.post(
      request: SaleStartRequestModel(
        customerName: 'João Silva',
        sellerName: 'Maria',
      ),
    );
    print('Itens: ${coupon.items.length}');
    ```

=== "JavaScript"

    ```js
    const coupon = await tefip.sale.post({
      customerName: 'João Silva',
      sellerName: 'Maria',
    });
    console.log(`Itens: ${coupon.items.length}`);
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleData;

    $coupon = $tefip->sale->post(new SaleData(
        customerName: 'João Silva',
        sellerName: 'Maria',
    ));
    echo 'Itens: ', count($coupon->items), PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { customerName: 'João Silva', sellerName: 'Maria' }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleCoupon;
    import br.com.tefip.sdk.SaleData;

    SaleCoupon coupon =
        tefip.sale().post(SaleData.builder().customerName("João Silva").sellerName("Maria").build());
    System.out.println("Itens: " + coupon.getItems().size());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleData

    val coupon = tefip.sale().post(SaleData.builder().customerName("João Silva").sellerName("Maria").build())
    println("Itens: ${coupon.items.size}")
    ```

=== "C#"

    ```csharp
    using System;
    using TefIP;

    var coupon = await tefip.Sale.PostAsync(new SaleData { CustomerName = "João Silva", SellerName = "Maria" });
    Console.WriteLine($"Itens: {coupon.Items.Count}");
    ```

---

## PATCH /sale

Atualiza os dados da venda ativa (cliente, vendedor, informações adicionais, total). Usa o mesmo corpo que `POST /sale`. Só os campos enviados com valor mudam: campos ausentes ou `null` mantêm o valor atual, por isso não é possível apagar um campo já preenchido (nem desfazer um `total` enviado).

Vídeo: atualizar cliente, vendedor e informação adicional da venda.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-atualizar-dados.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)).

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X PATCH http://localhost:9050/sale \
         -d '{"customerName":"Maria Souza"}'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.sale.patch(
      request: SaleStartRequestModel(customerName: 'Maria Souza'),
    );
    ```

=== "JavaScript"

    ```js
    await tefip.sale.patch({ customerName: 'Maria Souza' });
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleData;

    $tefip->sale->patch(new SaleData(customerName: 'Maria Souza'));
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale')
    req = Net::HTTP::Patch.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { customerName: 'Maria Souza' }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleData;

    tefip.sale().patch(SaleData.builder().customerName("Maria Souza").build());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleData

    tefip.sale().patch(SaleData.builder().customerName("Maria Souza").build())
    ```

=== "C#"

    ```csharp
    using TefIP;

    await tefip.Sale.PatchAsync(new SaleData { CustomerName = "Maria Souza" });
    ```

---

## DELETE /sale/clear

Remove todos os itens, pagamentos, descontos e acréscimos da venda ativa e mantém os dados do cabeçalho (cliente, vendedor, informações adicionais e `total`). A venda continua aberta.

Vídeo: limpar itens, pagamentos, descontos e acréscimos, mantendo os dados da venda.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-limpar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`) já esvaziado (ver [Forma das respostas](#forma-das-respostas)).

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X DELETE http://localhost:9050/sale/clear
    ```

=== "Dart"

    ```dart
    await TefIP.instance.sale.clear();
    ```

=== "JavaScript"

    ```js
    await tefip.sale.clear();
    ```

=== "PHP"

    ```php
    <?php
    $tefip->sale->clear();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/clear')
    req = Net::HTTP::Delete.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.sale().clear();
    ```

=== "Kotlin"

    ```kotlin
    tefip.sale().clear()
    ```

=== "C#"

    ```csharp
    await tefip.Sale.ClearAsync();
    ```

---

## POST /sale/item

Adiciona um item à venda ativa.

Vídeo: adicionar um item e ver o total atualizado no terminal.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-item-adicionar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "id": "item-001",
  "code": "7891234567890",
  "description": "Coca-Cola 350ml",
  "canceled": false,
  "quantity": 2.0,
  "unitPrice": 5.00,
  "discount": 0.50,
  "addition": null,
  "total": 9.50,
  "additionalInfo": null
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `id` | string | Sim | Identificador único do item (ver [Identificadores](#identificadores)) |
| `code` | string | Sim | Código do produto (EAN, SKU etc.) |
| `description` | string | Sim | Descrição exibida no terminal |
| `canceled` | bool | Não | Item marcado como cancelado (padrão: `false`) |
| `quantity` | number | Sim | Quantidade |
| `unitPrice` | number | Sim | Preço unitário em reais |
| `discount` | number | Não | Desconto do item em reais, gravado em módulo. Valor não numérico é ignorado (`null`) |
| `addition` | number | Não | Acréscimo do item em reais, gravado como enviado |
| `total` | number | Sim | Valor total do item em reais, já com o desconto e o acréscimo do item. O servidor não recalcula |
| `additionalInfo` | string | Não | Informação adicional |

Campo obrigatório ausente ou com tipo errado retorna `500` (ver [Erros comuns](#erros-comuns)).

**Resposta 200**

Retorna o item criado (mesmo formato do corpo da requisição).

```json
{
  "id": "item-001",
  "code": "7891234567890",
  "description": "Coca-Cola 350ml",
  "canceled": false,
  "quantity": 2.0,
  "unitPrice": 5.00,
  "discount": 0.50,
  "addition": null,
  "total": 9.50,
  "additionalInfo": null
}
```

**Resposta 400** (item idêntico já está na venda; ver [Identificadores](#identificadores))

```json
{ "code": 400, "message": "Item já existente na venda!" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/sale/item \
         -d '{"id":"item-001","code":"7891234567890","description":"Coca-Cola 350ml","quantity":2,"unitPrice":5.00,"discount":0.50,"total":9.50}'
    ```

=== "Dart"

    ```dart
    final item = await TefIP.instance.saleItem.post(
      item: SaleItemModel(
        id: 'item-001',
        code: '7891234567890',
        description: 'Coca-Cola 350ml',
        quantity: 2,
        unitPrice: 5.00,
        discount: 0.50,
        total: 9.50,
      ),
    );
    print(item.id);
    ```

=== "JavaScript"

    ```js
    const item = await tefip.saleItem.post({
      id: 'item-001',
      code: '7891234567890',
      description: 'Coca-Cola 350ml',
      quantity: 2,
      unitPrice: 5.00,
      discount: 0.50,
      total: 9.50,
    });
    console.log(item.id);
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleItem;

    $item = $tefip->saleItem->post(new SaleItem(
        id: 'item-001',
        code: '7891234567890',
        description: 'Coca-Cola 350ml',
        quantity: 2,
        unitPrice: 5.00,
        discount: 0.50,
        total: 9.50,
    ));
    echo $item->id, PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/item')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = {
      id: 'item-001', code: '7891234567890', description: 'Coca-Cola 350ml',
      quantity: 2, unitPrice: 5.00, discount: 0.50, total: 9.50,
    }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleItem;
    import java.math.BigDecimal;

    SaleItem item =
        tefip
            .saleItem()
            .post(
                SaleItem.builder(
                        "item-001",
                        "7891234567890",
                        "Coca-Cola 350ml",
                        new BigDecimal("2"),
                        new BigDecimal("5.00"),
                        new BigDecimal("9.50"))
                    .discount(new BigDecimal("0.50"))
                    .build());
    System.out.println(item.getId());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleItem
    import java.math.BigDecimal

    val item = tefip.saleItem().post(
        SaleItem.builder(
            "item-001",
            "7891234567890",
            "Coca-Cola 350ml",
            BigDecimal("2"),
            BigDecimal("5.00"),
            BigDecimal("9.50"),
        )
            .discount(BigDecimal("0.50"))
            .build(),
    )
    println(item.id)
    ```

=== "C#"

    ```csharp
    using System;
    using TefIP;

    var item = await tefip.SaleItem.PostAsync(new SaleItem(
        Id: "item-001",
        Code: "7891234567890",
        Description: "Coca-Cola 350ml",
        Quantity: 2,
        UnitPrice: 5.00m,
        Total: 9.50m)
    {
        Discount = 0.50m,
    });
    Console.WriteLine(item.Id);
    ```

---

## PATCH /sale/item/{itemId}

Substitui um item já adicionado à venda.

Vídeo: atualizar descrição, quantidade e total de um item.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-item-atualizar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `itemId` | string | Identificador do item a atualizar |

Corpo igual ao de `POST /sale/item`. O `id` no corpo é ignorado: o identificador vem do parâmetro de rota.

!!! warning "O corpo substitui o item inteiro"
    Envie todos os campos obrigatórios. Campos opcionais omitidos voltam ao padrão: `discount`, `addition` e `additionalInfo` ficam `null`, e `canceled` volta a `false` (um item cancelado deixa de estar cancelado).

**Resposta 200**

Retorna o item atualizado (mesmo formato do corpo da requisição).

**Resposta 404** (`itemId` inexistente)

```json
{ "code": 404, "message": "Item não encontrado" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X PATCH http://localhost:9050/sale/item/item-001 \
         -d '{"code":"7891234567890","description":"Coca-Cola 350ml","quantity":3,"unitPrice":5.00,"discount":0.50,"total":14.50}'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleItem.patch(
      itemId: 'item-001',
      item: SaleItemModel(
        code: '7891234567890',
        description: 'Coca-Cola 350ml',
        quantity: 3,
        unitPrice: 5.00,
        discount: 0.50,
        total: 14.50,
      ),
    );
    ```

=== "JavaScript"

    ```js
    await tefip.saleItem.patch('item-001', {
      id: 'item-001',
      code: '7891234567890',
      description: 'Coca-Cola 350ml',
      quantity: 3,
      unitPrice: 5.00,
      discount: 0.50,
      total: 14.50,
    });
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleItem;

    $tefip->saleItem->patch('item-001', new SaleItem(
        id: 'item-001',
        code: '7891234567890',
        description: 'Coca-Cola 350ml',
        quantity: 3,
        unitPrice: 5.00,
        discount: 0.50,
        total: 14.50,
    ));
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/item/item-001')
    req = Net::HTTP::Patch.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { code: '7891234567890', description: 'Coca-Cola 350ml', quantity: 3, unitPrice: 5.00, discount: 0.50, total: 14.50 }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleItem;
    import java.math.BigDecimal;

    tefip
        .saleItem()
        .patch(
            "item-001",
            SaleItem.builder(
                    "item-001",
                    "7891234567890",
                    "Coca-Cola 350ml",
                    new BigDecimal("3"),
                    new BigDecimal("5.00"),
                    new BigDecimal("14.50"))
                .discount(new BigDecimal("0.50"))
                .build());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleItem
    import java.math.BigDecimal

    tefip.saleItem().patch(
        "item-001",
        SaleItem.builder(
            "item-001",
            "7891234567890",
            "Coca-Cola 350ml",
            BigDecimal("3"),
            BigDecimal("5.00"),
            BigDecimal("14.50"),
        )
            .discount(BigDecimal("0.50"))
            .build(),
    )
    ```

=== "C#"

    ```csharp
    using TefIP;

    await tefip.SaleItem.PatchAsync("item-001", new SaleItem(
        Id: "item-001",
        Code: "7891234567890",
        Description: "Coca-Cola 350ml",
        Quantity: 3,
        UnitPrice: 5.00m,
        Total: 14.50m)
    {
        Discount = 0.50m,
    });
    ```

---

## DELETE /sale/item/clear

Remove todos os itens da venda ativa e mantém pagamentos, descontos e acréscimos.

Vídeo: remover todos os itens da venda.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-itens-limpar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)).

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X DELETE http://localhost:9050/sale/item/clear
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleItem.clear();
    ```

=== "JavaScript"

    ```js
    await tefip.saleItem.clear();
    ```

=== "PHP"

    ```php
    <?php
    $tefip->saleItem->clear();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/item/clear')
    req = Net::HTTP::Delete.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.saleItem().clear();
    ```

=== "Kotlin"

    ```kotlin
    tefip.saleItem().clear()
    ```

=== "C#"

    ```csharp
    await tefip.SaleItem.ClearAsync();
    ```

---

## DELETE /sale/item/{itemId}

Remove um item da venda ativa.

!!! tip "Cancelar ou excluir"
    - `DELETE /sale/item/{itemId}`: remove o item; ele não aparece mais na venda.
    - `POST /sale/item/{itemId}/cancel`: mantém o item na tela, marcado como cancelado (`canceled: true`), fora dos totais.

Vídeo: remover um item, que sai da tela.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-item-remover.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `itemId` | string | Identificador do item a remover |

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)).

**Resposta 404** (`itemId` inexistente)

```json
{ "code": 404, "message": "Item não encontrado" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X DELETE http://localhost:9050/sale/item/item-001
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleItem.delete(itemId: 'item-001');
    ```

=== "JavaScript"

    ```js
    await tefip.saleItem.delete('item-001');
    ```

=== "PHP"

    ```php
    <?php
    $tefip->saleItem->delete('item-001');
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/item/item-001')
    req = Net::HTTP::Delete.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.saleItem().delete("item-001");
    ```

=== "Kotlin"

    ```kotlin
    tefip.saleItem().delete("item-001")
    ```

=== "C#"

    ```csharp
    await tefip.SaleItem.DeleteAsync("item-001");
    ```

---

## POST /sale/item/{itemId}/cancel

Marca um item como cancelado (`canceled: true`) sem removê-lo da venda. O item continua na tela, destacado como cancelado, e deixa de contar no `summary`.

Vídeo: cancelar um item, que continua na tela, riscado, e deixa de contar no total.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-item-cancelar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `itemId` | string | Identificador do item a cancelar |

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`) com o item marcado como `canceled: true` (ver [Forma das respostas](#forma-das-respostas)).

**Resposta 404** (`itemId` inexistente)

```json
{ "code": 404, "message": "Item não encontrado" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X POST http://localhost:9050/sale/item/item-001/cancel
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleItem.cancel(itemId: 'item-001');
    ```

=== "JavaScript"

    ```js
    await tefip.saleItem.cancel('item-001');
    ```

=== "PHP"

    ```php
    <?php
    $tefip->saleItem->cancel('item-001');
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/item/item-001/cancel')
    req = Net::HTTP::Post.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.saleItem().cancel("item-001");
    ```

=== "Kotlin"

    ```kotlin
    tefip.saleItem().cancel("item-001")
    ```

=== "C#"

    ```csharp
    await tefip.SaleItem.CancelAsync("item-001");
    ```

---

## POST /sale/payment

Adiciona uma forma de pagamento à venda ativa.

Vídeo: informar um pagamento PIX na venda.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-pagamento-adicionar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "id": "pgto-001",
  "tPag": "17",
  "description": null,
  "value": 50.00,
  "additionalInfo": null
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `id` | string | Sim | Identificador único do pagamento (ver [Identificadores](#identificadores)) |
| `tPag` | string | Não | Código da forma de pagamento (ver tabela abaixo; padrão `"99"`) |
| `description` | string | Não | Descrição exibida no terminal |
| `value` | number | Sim | Valor do pagamento em reais |
| `additionalInfo` | string | Não | Informação adicional |

Pagamentos não alteram o `summary` (ver [Cálculo do resumo](#calculo-do-resumo-summary)).

**Valores de `tPag`** (código fiscal da forma de pagamento, como na NFC-e)

| Código (`tPag`) | Enum do SDK Dart (`TefIPSalePaymentType`) | Descrição |
|-----------------|----------|-----------|
| `"01"` | `money` | Dinheiro |
| `"03"` | `credit` | Crédito |
| `"04"` | `debit` | Débito |
| `"05"` | `gift` | Cartão-presente |
| `"10"` | `voucherFood` | Vale alimentação |
| `"11"` | `voucherMeal` | Vale refeição |
| `"13"` | `voucherFuel` | Vale combustível |
| `"17"` | `pix` · `veroWallet` | PIX / Carteira digital Vero |
| `"99"` | `unknown` · `voucher` · `adm` · `cancel` · `cancelDigitalWallet` | Demais tipos |

!!! warning "Envie o código como texto, não o nome"
    No JSON, `tPag` deve ser o código em texto (`"17"`), não o nome (`"pix"`). Um texto fora da tabela é gravado como `"99"` (desconhecido), sem erro. Um número (`17`, sem aspas) retorna `500`. No SDK Dart, use o enum (`TefIPSalePaymentType.pix`), que envia o código.

**Resposta 200**

Retorna o pagamento criado (mesmo formato do corpo, com `tPag` numérico).

```json
{
  "id": "pgto-001",
  "tPag": "17",
  "description": null,
  "value": 50.00,
  "additionalInfo": null
}
```

**Resposta 400** (pagamento idêntico já está na venda; ver [Identificadores](#identificadores))

```json
{ "code": 400, "message": "Pagamento já existente na venda!" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/sale/payment \
         -d '{"id":"pgto-001","tPag":"17","value":50.00}'
    ```

=== "Dart"

    ```dart
    final payment = await TefIP.instance.salePayment.post(
      payment: SalePaymentModel(
        id: 'pgto-001',
        type: TefIPSalePaymentType.pix,
        value: 50.00,
      ),
    );
    print(payment.id);
    ```

=== "JavaScript"

    ```js
    import { TefIPSalePaymentType } from '@tefip/sdk';

    const payment = await tefip.salePayment.post({
      id: 'pgto-001',
      tPag: TefIPSalePaymentType.pix,
      value: 50.00,
    });
    console.log(payment.id);
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Enum\SalePaymentType;
    use TefIP\Model\Sale\SalePayment;

    $payment = $tefip->salePayment->post(new SalePayment(
        id: 'pgto-001',
        tPag: SalePaymentType::Pix,
        value: 50.00,
    ));
    echo $payment->id, PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/payment')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { id: 'pgto-001', tPag: '17', value: 50.00 }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SalePayment;
    import br.com.tefip.sdk.SalePaymentType;
    import java.math.BigDecimal;

    SalePayment payment =
        tefip
            .salePayment()
            .post(
                SalePayment.builder("pgto-001", new BigDecimal("50.00"))
                    .type(SalePaymentType.PIX)
                    .build());
    System.out.println(payment.getId());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SalePayment
    import br.com.tefip.sdk.SalePaymentType
    import java.math.BigDecimal

    val payment = tefip.salePayment().post(
        SalePayment.builder("pgto-001", BigDecimal("50.00")).type(SalePaymentType.PIX).build(),
    )
    println(payment.id)
    ```

=== "C#"

    ```csharp
    using System;
    using TefIP;

    var payment = await tefip.SalePayment.PostAsync(new SalePayment("pgto-001", 50.00m)
    {
        TPag = SalePaymentType.Pix,
    });
    Console.WriteLine(payment.Id);
    ```

---

## PATCH /sale/payment/{paymentId}

Substitui um pagamento já adicionado à venda.

Vídeo: trocar o pagamento informado de PIX para cartão de crédito.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-pagamento-atualizar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `paymentId` | string | Identificador do pagamento a atualizar |

Corpo igual ao de `POST /sale/payment`. O `id` no corpo é ignorado: o identificador vem do parâmetro de rota. O corpo substitui o pagamento inteiro: `tPag` omitido volta a `"99"`, e `description` e `additionalInfo` omitidos ficam `null`.

**Resposta 200**

Retorna o pagamento atualizado (com `tPag` numérico).

**Resposta 404** (`paymentId` inexistente)

```json
{ "code": 404, "message": "Pagamento não encontrado" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X PATCH http://localhost:9050/sale/payment/pgto-001 \
         -d '{"tPag":"03","value":50.00}'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.salePayment.patch(
      paymentId: 'pgto-001',
      payment: SalePaymentModel(
        type: TefIPSalePaymentType.credit,
        value: 50.00,
      ),
    );
    ```

=== "JavaScript"

    ```js
    import { TefIPSalePaymentType } from '@tefip/sdk';

    await tefip.salePayment.patch('pgto-001', {
      id: 'pgto-001',
      tPag: TefIPSalePaymentType.credit,
      value: 50.00,
    });
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Enum\SalePaymentType;
    use TefIP\Model\Sale\SalePayment;

    $tefip->salePayment->patch('pgto-001', new SalePayment(
        id: 'pgto-001',
        tPag: SalePaymentType::Credit,
        value: 50.00,
    ));
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/payment/pgto-001')
    req = Net::HTTP::Patch.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { tPag: '03', value: 50.00 }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SalePayment;
    import br.com.tefip.sdk.SalePaymentType;
    import java.math.BigDecimal;

    tefip
        .salePayment()
        .patch(
            "pgto-001",
            SalePayment.builder("pgto-001", new BigDecimal("50.00"))
                .type(SalePaymentType.CREDIT)
                .build());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SalePayment
    import br.com.tefip.sdk.SalePaymentType
    import java.math.BigDecimal

    tefip.salePayment().patch(
        "pgto-001",
        SalePayment.builder("pgto-001", BigDecimal("50.00")).type(SalePaymentType.CREDIT).build(),
    )
    ```

=== "C#"

    ```csharp
    using TefIP;

    await tefip.SalePayment.PatchAsync("pgto-001", new SalePayment("pgto-001", 50.00m)
    {
        TPag = SalePaymentType.Credit,
    });
    ```

---

## DELETE /sale/payment/clear

Remove todos os pagamentos da venda ativa e mantém itens, descontos e acréscimos.

Vídeo: remover todos os pagamentos informados.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-pagamentos-limpar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)).

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X DELETE http://localhost:9050/sale/payment/clear
    ```

=== "Dart"

    ```dart
    await TefIP.instance.salePayment.clear();
    ```

=== "JavaScript"

    ```js
    await tefip.salePayment.clear();
    ```

=== "PHP"

    ```php
    <?php
    $tefip->salePayment->clear();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/payment/clear')
    req = Net::HTTP::Delete.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.salePayment().clear();
    ```

=== "Kotlin"

    ```kotlin
    tefip.salePayment().clear()
    ```

=== "C#"

    ```csharp
    await tefip.SalePayment.ClearAsync();
    ```

---

## DELETE /sale/payment/{paymentId}

Remove uma forma de pagamento da venda ativa.

Vídeo: remover um pagamento informado.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-pagamento-remover.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Parâmetros de rota**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `paymentId` | string | Identificador do pagamento a remover |

**Resposta 200**

Retorna o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)).

**Resposta 404** (`paymentId` inexistente)

```json
{ "code": 404, "message": "Pagamento não encontrado" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X DELETE http://localhost:9050/sale/payment/pgto-001
    ```

=== "Dart"

    ```dart
    await TefIP.instance.salePayment.delete(paymentId: 'pgto-001');
    ```

=== "JavaScript"

    ```js
    await tefip.salePayment.delete('pgto-001');
    ```

=== "PHP"

    ```php
    <?php
    $tefip->salePayment->delete('pgto-001');
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/payment/pgto-001')
    req = Net::HTTP::Delete.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.salePayment().delete("pgto-001");
    ```

=== "Kotlin"

    ```kotlin
    tefip.salePayment().delete("pgto-001")
    ```

=== "C#"

    ```csharp
    await tefip.SalePayment.DeleteAsync("pgto-001");
    ```

---

## Descontos da venda

Descontos são valores subtraídos do total da venda, independentes do `discount` de cada item. Cada desconto tem um `id` próprio.

### POST /sale/discount

Adiciona um desconto à venda ativa.

Vídeo: adicionar um desconto e ver o total diminuir.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-desconto-adicionar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "id": "desc-001",
  "description": "Cupom 10%",
  "value": 5.00,
  "additionalInfo": null
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `id` | string | Sim | Identificador único do desconto (ver [Identificadores](#identificadores)) |
| `description` | string | Não | Descrição exibida no terminal |
| `value` | number | Não | Valor do desconto em reais, gravado em módulo. Ausente ou não numérico é gravado como `0`, sem erro |
| `additionalInfo` | string | Não | Informação adicional |

**Resposta 200**

Retorna o desconto criado (mesmo formato do corpo).

**Resposta 400** (desconto idêntico já está na venda; ver [Identificadores](#identificadores))

```json
{ "code": 400, "message": "Desconto já existente na venda!" }
```

#### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/sale/discount \
         -d '{"id":"desc-001","description":"Cupom 10%","value":5.00}'
    ```

=== "Dart"

    ```dart
    final discount = await TefIP.instance.saleDiscount.post(
      discount: SaleDiscountModel(id: 'desc-001', description: 'Cupom 10%', value: 5.00),
    );
    print(discount.id);
    ```

=== "JavaScript"

    ```js
    const discount = await tefip.saleDiscount.post({
      id: 'desc-001',
      description: 'Cupom 10%',
      value: 5.00,
    });
    console.log(discount.id);
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleAdjustment;

    $discount = $tefip->saleDiscount->post(new SaleAdjustment(
        id: 'desc-001',
        description: 'Cupom 10%',
        value: 5.00,
    ));
    echo $discount->id, PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/discount')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { id: 'desc-001', description: 'Cupom 10%', value: 5.00 }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleAdjustment;
    import java.math.BigDecimal;

    SaleAdjustment discount =
        tefip
            .saleDiscount()
            .post(
                SaleAdjustment.builder("desc-001", new BigDecimal("5.00"))
                    .description("Cupom 10%")
                    .build());
    System.out.println(discount.getId());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleAdjustment
    import java.math.BigDecimal

    val discount = tefip.saleDiscount().post(
        SaleAdjustment.builder("desc-001", BigDecimal("5.00")).description("Cupom 10%").build(),
    )
    println(discount.id)
    ```

=== "C#"

    ```csharp
    using System;
    using TefIP;

    var discount = await tefip.SaleDiscount.PostAsync(
        new SaleAdjustment("desc-001", 5.00m) { Description = "Cupom 10%" });
    Console.WriteLine(discount.Id);
    ```

### PATCH /sale/discount/{discountId}

Substitui um desconto existente. O `id` no corpo é ignorado: o identificador vem do parâmetro de rota. O corpo substitui o desconto inteiro: `description` e `additionalInfo` omitidos ficam `null`. Retorna o desconto atualizado, ou `404` (`Desconto não encontrado`) para um `discountId` inexistente.

Vídeo: atualizar a descrição e o valor de um desconto.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-desconto-atualizar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X PATCH http://localhost:9050/sale/discount/desc-001 \
         -d '{"description":"Cupom 15%","value":7.50}'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleDiscount.patch(
      discountId: 'desc-001',
      discount: SaleDiscountModel(id: 'desc-001', description: 'Cupom 15%', value: 7.50),
    );
    ```

=== "JavaScript"

    ```js
    await tefip.saleDiscount.patch('desc-001', {
      id: 'desc-001',
      description: 'Cupom 15%',
      value: 7.50,
    });
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleAdjustment;

    $tefip->saleDiscount->patch('desc-001', new SaleAdjustment(
        id: 'desc-001',
        description: 'Cupom 15%',
        value: 7.50,
    ));
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/discount/desc-001')
    req = Net::HTTP::Patch.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { description: 'Cupom 15%', value: 7.50 }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleAdjustment;
    import java.math.BigDecimal;

    tefip
        .saleDiscount()
        .patch(
            "desc-001",
            SaleAdjustment.builder("desc-001", new BigDecimal("7.50"))
                .description("Cupom 15%")
                .build());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleAdjustment
    import java.math.BigDecimal

    tefip.saleDiscount().patch(
        "desc-001",
        SaleAdjustment.builder("desc-001", BigDecimal("7.50")).description("Cupom 15%").build(),
    )
    ```

=== "C#"

    ```csharp
    using TefIP;

    await tefip.SaleDiscount.PatchAsync(
        "desc-001",
        new SaleAdjustment("desc-001", 7.50m) { Description = "Cupom 15%" });
    ```

### DELETE /sale/discount/{discountId} · DELETE /sale/discount/clear

`DELETE /sale/discount/{discountId}` remove um desconto; `DELETE /sale/discount/clear` remove todos. Ambos retornam o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)). Um `discountId` inexistente retorna `404` (`Desconto não encontrado`).

Vídeo: remover um desconto.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-desconto-remover.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: remover todos os descontos.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-descontos-limpar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

=== "cURL"

    ```bash
    curl -u admin:1234 -X DELETE http://localhost:9050/sale/discount/desc-001
    curl -u admin:1234 -X DELETE http://localhost:9050/sale/discount/clear
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleDiscount.delete(discountId: 'desc-001');
    await TefIP.instance.saleDiscount.clear();
    ```

=== "JavaScript"

    ```js
    await tefip.saleDiscount.delete('desc-001');
    await tefip.saleDiscount.clear();
    ```

=== "PHP"

    ```php
    <?php
    $tefip->saleDiscount->delete('desc-001');
    $tefip->saleDiscount->clear();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    def delete(path)
      uri = URI("http://localhost:9050#{path}")
      req = Net::HTTP::Delete.new(uri)
      req.basic_auth('admin', '1234')
      res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
      JSON.parse(res.body)
    end

    delete('/sale/discount/desc-001')
    data = delete('/sale/discount/clear')
    ```

=== "Java"

    ```java
    tefip.saleDiscount().delete("desc-001");
    tefip.saleDiscount().clear();
    ```

=== "Kotlin"

    ```kotlin
    tefip.saleDiscount().delete("desc-001")
    tefip.saleDiscount().clear()
    ```

=== "C#"

    ```csharp
    await tefip.SaleDiscount.DeleteAsync("desc-001");
    await tefip.SaleDiscount.ClearAsync();
    ```

---

## Acréscimos da venda

Acréscimos são valores somados ao total da venda (ex.: taxa de serviço), independentes do `addition` de cada item. Funcionam como os descontos, cada um com `id` próprio.

### POST /sale/addition

Adiciona um acréscimo à venda ativa.

Vídeo: adicionar um acréscimo e ver o total aumentar.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-acrescimo-adicionar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "id": "acrs-001",
  "description": "Taxa de serviço 10%",
  "value": 4.50,
  "additionalInfo": null
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `id` | string | Sim | Identificador único do acréscimo (ver [Identificadores](#identificadores)) |
| `description` | string | Não | Descrição exibida no terminal |
| `value` | number | Não | Valor do acréscimo em reais, gravado em módulo. Ausente ou não numérico é gravado como `0`, sem erro |
| `additionalInfo` | string | Não | Informação adicional |

**Resposta 200**

Retorna o acréscimo criado (mesmo formato do corpo).

**Resposta 400** (acréscimo idêntico já está na venda; ver [Identificadores](#identificadores))

```json
{ "code": 400, "message": "Acréscimo já existente na venda!" }
```

#### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/sale/addition \
         -d '{"id":"acrs-001","description":"Taxa de serviço 10%","value":4.50}'
    ```

=== "Dart"

    ```dart
    final addition = await TefIP.instance.saleAddition.post(
      addition: SaleAdditionModel(id: 'acrs-001', description: 'Taxa de serviço 10%', value: 4.50),
    );
    print(addition.id);
    ```

=== "JavaScript"

    ```js
    const addition = await tefip.saleAddition.post({
      id: 'acrs-001',
      description: 'Taxa de serviço 10%',
      value: 4.50,
    });
    console.log(addition.id);
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleAdjustment;

    $addition = $tefip->saleAddition->post(new SaleAdjustment(
        id: 'acrs-001',
        description: 'Taxa de serviço 10%',
        value: 4.50,
    ));
    echo $addition->id, PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/addition')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { id: 'acrs-001', description: 'Taxa de serviço 10%', value: 4.50 }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleAdjustment;
    import java.math.BigDecimal;

    SaleAdjustment addition =
        tefip
            .saleAddition()
            .post(
                SaleAdjustment.builder("acrs-001", new BigDecimal("4.50"))
                    .description("Taxa de serviço 10%")
                    .build());
    System.out.println(addition.getId());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleAdjustment
    import java.math.BigDecimal

    val addition = tefip.saleAddition().post(
        SaleAdjustment.builder("acrs-001", BigDecimal("4.50")).description("Taxa de serviço 10%").build(),
    )
    println(addition.id)
    ```

=== "C#"

    ```csharp
    using System;
    using TefIP;

    var addition = await tefip.SaleAddition.PostAsync(
        new SaleAdjustment("acrs-001", 4.50m) { Description = "Taxa de serviço 10%" });
    Console.WriteLine(addition.Id);
    ```

### PATCH /sale/addition/{additionId}

Substitui um acréscimo existente. O `id` no corpo é ignorado: o identificador vem do parâmetro de rota. O corpo substitui o acréscimo inteiro: `description` e `additionalInfo` omitidos ficam `null`. Retorna o acréscimo atualizado, ou `404` (`Acréscimo não encontrado`) para um `additionId` inexistente.

Vídeo: atualizar a descrição e o valor de um acréscimo.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-acrescimo-atualizar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X PATCH http://localhost:9050/sale/addition/acrs-001 \
         -d '{"description":"Taxa de serviço 10%","value":6.00}'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleAddition.patch(
      additionId: 'acrs-001',
      addition: SaleAdditionModel(id: 'acrs-001', description: 'Taxa de serviço 10%', value: 6.00),
    );
    ```

=== "JavaScript"

    ```js
    await tefip.saleAddition.patch('acrs-001', {
      id: 'acrs-001',
      description: 'Taxa de serviço 10%',
      value: 6.00,
    });
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleAdjustment;

    $tefip->saleAddition->patch('acrs-001', new SaleAdjustment(
        id: 'acrs-001',
        description: 'Taxa de serviço 10%',
        value: 6.00,
    ));
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/addition/acrs-001')
    req = Net::HTTP::Patch.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { description: 'Taxa de serviço 10%', value: 6.00 }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleAdjustment;
    import java.math.BigDecimal;

    tefip
        .saleAddition()
        .patch(
            "acrs-001",
            SaleAdjustment.builder("acrs-001", new BigDecimal("6.00"))
                .description("Taxa de serviço 10%")
                .build());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleAdjustment
    import java.math.BigDecimal

    tefip.saleAddition().patch(
        "acrs-001",
        SaleAdjustment.builder("acrs-001", BigDecimal("6.00")).description("Taxa de serviço 10%").build(),
    )
    ```

=== "C#"

    ```csharp
    using TefIP;

    await tefip.SaleAddition.PatchAsync(
        "acrs-001",
        new SaleAdjustment("acrs-001", 6.00m) { Description = "Taxa de serviço 10%" });
    ```

### DELETE /sale/addition/{additionId} · DELETE /sale/addition/clear

`DELETE /sale/addition/{additionId}` remove um acréscimo; `DELETE /sale/addition/clear` remove todos. Ambos retornam o cupom completo (`SaleCoupon`, ver [Forma das respostas](#forma-das-respostas)). Um `additionId` inexistente retorna `404` (`Acréscimo não encontrado`).

Vídeo: remover um acréscimo.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-acrescimo-remover.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: remover todos os acréscimos.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-acrescimos-limpar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

=== "cURL"

    ```bash
    curl -u admin:1234 -X DELETE http://localhost:9050/sale/addition/acrs-001
    curl -u admin:1234 -X DELETE http://localhost:9050/sale/addition/clear
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleAddition.delete(additionId: 'acrs-001');
    await TefIP.instance.saleAddition.clear();
    ```

=== "JavaScript"

    ```js
    await tefip.saleAddition.delete('acrs-001');
    await tefip.saleAddition.clear();
    ```

=== "PHP"

    ```php
    <?php
    $tefip->saleAddition->delete('acrs-001');
    $tefip->saleAddition->clear();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    def delete(path)
      uri = URI("http://localhost:9050#{path}")
      req = Net::HTTP::Delete.new(uri)
      req.basic_auth('admin', '1234')
      res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
      JSON.parse(res.body)
    end

    delete('/sale/addition/acrs-001')
    data = delete('/sale/addition/clear')
    ```

=== "Java"

    ```java
    tefip.saleAddition().delete("acrs-001");
    tefip.saleAddition().clear();
    ```

=== "Kotlin"

    ```kotlin
    tefip.saleAddition().delete("acrs-001")
    tefip.saleAddition().clear()
    ```

=== "C#"

    ```csharp
    await tefip.SaleAddition.DeleteAsync("acrs-001");
    await tefip.SaleAddition.ClearAsync();
    ```

---

## POST /sale/finalize

Encerra a venda ativa como concluída. O TEF IP descarta a venda, fecha as telas de exibição abertas e mostra a tela de venda concluída. Nada é gravado no terminal. Com o app em segundo plano, a venda é encerrada sem abrir a tela de resultado.

Vídeo: finalizar a venda e exibir a tela de sucesso.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-finalizar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição** *(opcional)*

O corpo pode ser omitido. Os padrões da tabela valem quando um corpo é enviado; sem corpo, a tela usa os textos padrão e não fecha sozinha.

```json
{
  "message": "Obrigado pela compra!",
  "showMessage": true,
  "showCloseButton": true,
  "showResultScreen": true,
  "buttonCloseText": "Fechar",
  "messageInterval": 3000
}
```

| Campo | Tipo | Padrão | Descrição |
|-------|------|--------|-----------|
| `message` | string | `null` | Mensagem da tela de resultado. Sem ela: `Venda finalizada com sucesso!` (finalize) ou `Venda cancelada` (cancel) |
| `showMessage` | bool | `true` | Exibe a mensagem |
| `showCloseButton` | bool | `true` | Exibe o botão para fechar a tela |
| `showResultScreen` | bool | `true` | Com `false`, volta direto à tela inicial, sem tela de resultado |
| `buttonCloseText` | string | `null` | Texto do botão de fechar. Sem ele: `Fechar` |
| `messageInterval` | int | `3000` | Tempo (ms) até a tela de resultado fechar sozinha. `0` mantém a tela até o operador fechar |

**Resposta 200**

```json
{ "message": "Venda finalizada com sucesso" }
```

**Resposta 404** (nenhuma venda aberta)

```json
{ "code": 404, "message": "Nenhuma venda ativa" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/sale/finalize \
         -d '{"message":"Obrigado pela compra!","showMessage":true}'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleFinalize.post(
      params: SaleActionRequestModel(message: 'Obrigado pela compra!'),
    );
    ```

=== "JavaScript"

    ```js
    await tefip.saleFinalize.post({
      message: 'Obrigado pela compra!',
      showMessage: true,
    });
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Model\Sale\SaleClosingOptions;

    $tefip->saleFinalize->post(new SaleClosingOptions(
        message: 'Obrigado pela compra!',
        showMessage: true,
    ));
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/finalize')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { message: 'Obrigado pela compra!', showMessage: true }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.SaleClosingOptions;

    tefip
        .saleFinalize()
        .post(
            SaleClosingOptions.builder()
                .message("Obrigado pela compra!")
                .showMessage(true)
                .build());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.SaleClosingOptions

    tefip.saleFinalize().post(
        SaleClosingOptions.builder().message("Obrigado pela compra!").showMessage(true).build(),
    )
    ```

=== "C#"

    ```csharp
    using TefIP;

    await tefip.SaleFinalize.PostAsync(new SaleClosingOptions
    {
        Message = "Obrigado pela compra!",
        ShowMessage = true,
    });
    ```

---

## POST /sale/cancel

Encerra a venda ativa como cancelada. O TEF IP descarta a venda, fecha as telas de exibição abertas e mostra a tela de venda cancelada. Não estorna nenhuma transação: para isso use [`POST /transaction/{referenceId}/reversal`](transaction.md).

Vídeo: cancelar a venda e exibir a tela de cancelamento.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/venda-cancelar.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição** *(opcional)*

Mesmo formato e mesmos padrões de `POST /sale/finalize`.

**Resposta 200**

```json
{ "message": "Venda cancelada com sucesso" }
```

**Resposta 404** (nenhuma venda aberta)

```json
{ "code": 404, "message": "Nenhuma venda ativa" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X POST http://localhost:9050/sale/cancel
    ```

=== "Dart"

    ```dart
    await TefIP.instance.saleCancel.post();
    ```

=== "JavaScript"

    ```js
    await tefip.saleCancel.post();
    ```

=== "PHP"

    ```php
    <?php
    $tefip->saleCancel->post();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/sale/cancel')
    req = Net::HTTP::Post.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.saleCancel().post();
    ```

=== "Kotlin"

    ```kotlin
    tefip.saleCancel().post()
    ```

=== "C#"

    ```csharp
    await tefip.SaleCancel.PostAsync();
    ```
