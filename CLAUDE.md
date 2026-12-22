# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**TEF IP** is a Flutter app that runs an embedded [shelf](https://pub.dev/packages/shelf)-based HTTP server. POS/PDV systems send HTTP requests to it; TEF IP routes them through the acquirer SDKs (Stone, Getnet, Rede, Cielo, PagSeguro, Sicoob, SiTef, Vero) and returns results.

`tefip_docs` is TEF IP's public API documentation site, built with MkDocs Material.

## App Flow

1. POS/PDV system, using an SDK (Dart, JavaScript, PHP, Java, C#) or any HTTP client.
2. TEF IP HTTP/HTTPS server (Basic Auth on protected routes when configured).
3. Middleware, in order: log, capture, auth, cors, json, wake screen, busy, error handler, body size limit.
4. Resources: ask, display, sale, print, log, notification, status, transaction, card, swagger.
5. Acquirer SDK: Stone, Getnet, Rede, Cielo, PagSeguro, Sicoob, SiTef, Vero.
6. JSON response to the POS/PDV.

## API Endpoint Groups

| Grupo | Endpoints |
|-------|-----------|
| `ask` | POST /ask · POST /ask/form · POST /ask/cancel |
| `display` | POST /display/image · POST /display/text · POST /display/carousel · POST /display/clear · POST /display/pop |
| `sale` | GET /sale · POST /sale · PATCH /sale · DELETE /sale/clear · POST /sale/item · PATCH /sale/item/{id} · DELETE /sale/item/{id} · POST /sale/item/{id}/cancel · DELETE /sale/item/clear · POST /sale/payment · PATCH /sale/payment/{id} · DELETE /sale/payment/{id} · DELETE /sale/payment/clear · POST /sale/discount · PATCH /sale/discount/{id} · DELETE /sale/discount/{id} · DELETE /sale/discount/clear · POST /sale/addition · PATCH /sale/addition/{id} · DELETE /sale/addition/{id} · DELETE /sale/addition/clear · POST /sale/finalize · POST /sale/cancel |
| `print` | POST /print/image · POST /print/text · POST /print/xml · POST /print/acbr |
| `log` | GET /logs · GET /logs/stream · GET /logs/zip/download · GET /logs/viewer (público) |
| `notification` | POST /notification |
| `status` | GET /status · GET /info · POST /restart |
| `transaction` | POST /transaction · GET /transaction · GET /transaction/{referenceId} · POST /transaction/{referenceId}/reversal (header opcional `X-Caller-Name` nos dois POST) |
| `card` | POST /card · GET /card/{referenceId} · DELETE /card/{referenceId} · POST /card/{referenceId}/complete |
| `swagger` | GET /docs · GET /openapi.bundle.yaml |

## Integration Tab Template

Every endpoint page must include an **Integration Examples** section using `pymdownx.tabbed`. All eight tabs must always be present, in this order, with **exactly** these names (case-sensitive; they drive `content.tabs.link` sync across pages). The Dart, JavaScript, PHP, Java, Kotlin and C# tabs use the official SDKs (`dart_tefip`, `@tefip/sdk`, `tefip/sdk`, `br.com.tefip:tefip-sdk` for Java and Kotlin, `TefIP.Sdk`); cURL and Ruby call HTTP directly. Compile or type check every SDK snippet against the published package, never running it against a terminal. Every PHP block starts with `<?php`, even a fragment, or it loses syntax highlighting. No tab carries a TODO comment:

```markdown
=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/endpoint \
         -d '{"key": "value"}'
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final result = await TefIP.instance.status.get();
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

    const status = await tefip.status.get();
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

    $status = $tefip->status->get();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/endpoint')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { key: 'value' }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.TefIPClient;
    import br.com.tefip.sdk.TerminalStatus;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    TerminalStatus status = tefip.status().get();
    ```

=== "Kotlin"

    ```kotlin
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.TefIPClient

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val status = tefip.status().get()
    ```

=== "C#"

    ```csharp
    // TefIP.Sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var status = await tefip.Status.GetAsync();
    ```
```

> **Indentação:** o conteúdo dentro de cada `=== "Tab"` deve usar **4 espaços**. Misturar tabs e espaços quebra a renderização.

## Dart SDK

O SDK oficial para Dart/Flutter é o [`dart_tefip`](https://pub.dev/packages/dart_tefip). Ele usa o padrão **singleton** com setters estáticos:

```dart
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
);
```

> **Atenção:** `TefIPClient` **não existe** no SDK Dart. Use sempre `TefIP.instance`.

### Modelos e accessors reais

Ao escrever exemplos Dart, prefira os modelos e accessors reais do SDK:

- `TefIP.instance.transaction.post(transactionRequest: TransactionRequestModel(...), callerName: '...')`
- `TefIP.instance.reversal.post(referenceId: '...', callerName: '...')`
- `TefIP.instance.card.post(request: CardRequestModel.payment(...))`, `.get(referenceId:)`, `.delete(referenceId:)`, `.complete(referenceId:)`; fábricas: `payment`, `reversalByCard`, `reversalByTransaction`, `printText`, `printImage`, `printXml`, `printAcbr`, `ask`, `askForm`, `notification`, `displayText`, `displayImage`
- `TefIP.instance.sale.post(request: SaleStartRequestModel(...))`
- `TefIP.instance.saleItem.post(item: SaleItemModel(...))`
- `TefIP.instance.salePayment.post(payment: SalePaymentModel(...))`
- `TefIP.instance.saleDiscount.post(discount: SaleDiscountModel(...))`
- `TefIP.instance.saleAddition.post(addition: SaleAdditionModel(...))`
- `TefIP.instance.ask.post(questionRequest: AskSingleQuestionRequestModel(...))`
- `TefIP.instance.askForm.post(form: AskFormRequestModel(...))`
- `TefIP.instance.displayText.post(displayTextRequest: DisplayTextRequestModel(...))`
- `TefIP.instance.displayImage.post(imageData: ...)`, `TefIP.instance.displayImage.postSource(request: DisplayImageRequestModel(...))`
- `TefIP.instance.printAcbr.post(content: '...')`
- `TefIP.instance.notification.post(request: NotificationRequestModel(...))`
- `TefIP.instance.log.getAll(...)`, `TefIP.instance.log.stream()`, `TefIP.instance.log.downloadZip(...)`

## Authoring Rules

1. **Estrutura de página de endpoint:** intro curta em prosa, depois tabela/bloco JSON de request e response (rótulos `**Resposta 200**`, `**Resposta 404** (motivo)`), depois a seção `### Exemplos de integração` (H3, por endpoint) com o tab template acima.
2. **Configuração Dart:** o bloco Dart do **primeiro endpoint da página** deve incluir o `import 'package:dart_tefip/dart_tefip.dart';` e as 3 linhas de configuração (`TefIP.baseUrl`, `TefIP.username`, `TefIP.password`) com o comentário `// pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa`.
3. **Autenticação:** adicione um admonition antes do primeiro endpoint de cada página:
   ```markdown
   !!! warning "Autenticação"
       Use as credenciais configuradas no TEF IP. Veja a seção Autenticação da API em `docs/comportamento.md`.
   ```
4. **Nomes de tab consistentes:** use exatamente `cURL`, `Dart`, `JavaScript`, `PHP`, `Ruby`, `Java`, `Kotlin`, `C#` em todo o site para que o `content.tabs.link` sincronize corretamente.
5. **Idioma:** toda a documentação é escrita em **português do Brasil**.
6. **Sem setas nem travessões:** nada de `→`, `←`, `⇒`, `—` ou `–` em prosa, títulos, tabelas, links ou comentários de código. Caminho de menu vira texto ("em **Configurações**, abra **API**"); célula vazia de tabela é `-`. Sintaxe de código e Mermaid (`-->`, `=>`, `->`) fica.
7. **Tom:** direto e técnico, frases curtas. Sem frases de marketing ou enchimento ("e muito mais", "ideal para", "pronto para começar", "Clique aqui"), sem exclamação ou pergunta retórica em títulos e admonitions, sem emojis, negrito só para alerta real.
8. **Exemplos:** `localhost` ou `127.0.0.1`, nunca IP privado.

## MkDocs Material Notes

Extensões e features ativas (não adicione nem remova sem atualizar `mkdocs.yml`):

| Recurso | Sintaxe |
|---------|---------|
| `pymdownx.tabbed` (`alternate_style: true`) | `=== "Tab"` |
| `pymdownx.superfences` | blocos de código dentro de tabs; Mermaid suportado pelo tema Material |
| `pymdownx.highlight` | highlight de código com número de linhas |
| `admonition` + `pymdownx.details` | `!!! note`, `!!! warning`, `??? tip` |
| `tables` | tabelas GFM |
| `attr_list` | `{ .classe }` em elementos |
| `content.tabs.link` | sincronização de tabs entre páginas |
| `navigation.tabs` | navegação por abas no topo |

## Common Commands

```bash
# Instalar MkDocs Material (inclui MkDocs)
pip install mkdocs-material

# Servir localmente com live reload
mkdocs serve

# Build do site estático
mkdocs build

# Deploy para GitHub Pages
mkdocs gh-deploy
```

## Structure

```
mkdocs.yml
docs/
  index.md
  getting-started.md
  comportamento.md
  emulator.md
  sdks.md
  sdk-dart.md
  sdk-js.md
  sdk-php.md
  sdk-csharp.md
  sdk-java.md
  sdk-ruby.md
  assets/
  api/
    erros.md
    ask.md
    display.md
    logs.md
    notification.md
    sale.md
    print.md
    status.md
    transaction.md
    card.md
    swagger.md
    djmonitor.md
    xpos.md
  suporte/
    versoes.md
    resolucao-de-problemas.md
```

## Media Assets

When creating or editing documentation that would benefit from an image, GIF, screenshot, or diagram, **do not skip it silently**. Instead, insert a Markdown placeholder so the user knows exactly where to add the file:

```markdown
![TODO: adicionar <descrição do conteúdo>](docs/assets/<tipo>-<descricao>.<ext>)
```

Examples:
- `![TODO: adicionar GIF mostrando o fluxo de login](docs/assets/gif-fluxo-login.gif)`
- `![TODO: adicionar screenshot da tela inicial](docs/assets/screenshot-home.png)`
- `![TODO: adicionar diagrama de arquitetura](docs/assets/diagrama-arquitetura.png)`

Store all media under `docs/assets/`. After the placeholder, add a blockquote note explaining what the asset should show:

> **Ação necessária:** adicione o arquivo `docs/assets/<tipo>-<descricao>.<ext>` aqui.
