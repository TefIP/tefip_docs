# Impressão

Endpoints para imprimir imagens, comprovantes formatados, layouts ACBr e cupons fiscais (XML/DANFE) na impressora do terminal.

!!! note "Vídeos de demonstração"
    Os exemplos usam dados sintéticos. As gravações passam pelas rotas e pelo serviço de impressão do app; a interface de hardware da impressora fica simulada, sem impressão física.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

!!! info "Bloqueio durante a impressão"
    Cada impressão ocupa o terminal enquanto a impressora trabalha. Nesse intervalo, outra impressão e as demais rotas sujeitas ao bloqueio respondem `503` com `"Aplicativo ocupado realizando outra operação, tente mais tarde!"`. Uma impressão enviada durante um pagamento ou estorno também recebe `503`. Veja [Servidor ocupado](../comportamento.md#servidor-ocupado).

---

## Impressão fiscal (DANFE/XML)

O TEF IP lê o XML da nota e monta o cupom no terminal, sem que o PDV precise formatar o comprovante.

### Dados impressos no cupom

*   **Emitente**: nome, CNPJ e endereço.
*   **Consumidor**: CPF ou CNPJ, quando informado.
*   **Itens**: descrição, quantidade, valor unitário e total.
*   **Totais**: valor total, descontos, acréscimos e tributos aproximados (Lei 12.741).
*   **Pagamento**: formas de pagamento e troco.
*   **Consulta**: chave de acesso e QR Code, quando presentes.

### Requisitos do XML

1.  A raiz deve ser `nfeProc` (NF-e/NFC-e com protocolo), `NFe` ou `CFe` (CF-e SAT). Outra raiz responde `400` com `"Requisição inválida: XML não é fiscal"`.
2.  O cupom exige estes campos; se um faltar ou não for numérico, a resposta é `400` e a mensagem nomeia o campo (ex.: `"Requisição inválida: emit.enderEmit é obrigatório"`, `"Requisição inválida: det.prod.vProd deve ser um número"`):
    *   `infNFe` (ou `infCFe`);
    *   `emit` com `enderEmit`;
    *   `det` com `prod`, e em cada item `qCom`, `vUnCom` e `vProd` numéricos;
    *   `total` com `vProd` e `vDesc` numéricos;
    *   `pag` com `detPag`, e `vPag` numérico em cada pagamento;
    *   `vTroco`, quando presente, numérico;
    *   `ide.dhEmi`, quando presente, no formato `AAAA-MM-DDThh:mm:ss` (o fuso no final é aceito).
3.  `protNFe` não é obrigatório.
4.  O `Content-Type` não é verificado. Os exemplos usam `text/xml`; o SDK Dart envia `application/text`.

!!! tip "Layout próprio"
    Para um layout que não vem do XML (marca própria, campos extras), use `POST /print/text` ou `POST /print/acbr` e monte o comprovante linha a linha.

---

## POST /print/image

Imprime uma imagem PNG ou JPG. Para boa qualidade, use uma imagem monocromática com até 384 pixels de largura.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/impressao-imagem.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Na fila de ordens, `POST /card` com `type: print_image` usa um corpo JSON e recebe a imagem em base64 no campo `payload.image`. Veja [Imagens na fila de ordens](../comportamento.md#imagens-na-fila-de-ordens).

**Corpo da requisição**

Bytes binários da imagem, enviados diretamente no corpo da requisição.

| Header | Valor |
|--------|-------|
| `Content-Type` | `application/octet-stream` |

**Resposta 200**

```json
{ "message": "Impressão realizada com sucesso" }
```

**Resposta 400** (corpo vazio)

```json
{ "code": 400, "message": "Nenhuma imagem enviada" }
```

**Resposta 500** (falha da impressora; o `code` do corpo é `400`, diferente do status HTTP)

```json
{ "code": 400, "message": "Erro ao imprimir" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/octet-stream" \
         -X POST http://localhost:9050/print/image \
         --data-binary @comprovante.png
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'dart:io';

    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final imageData = await File('comprovante.png').readAsBytes();
    await TefIP.instance.printImage.post(imageData: imageData);
    ```

=== "JavaScript"

    ```js
    // @tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import { readFile } from 'node:fs/promises';

    import { TefIP } from '@tefip/sdk';

    const tefip = new TefIP({
      baseUrl: 'http://localhost:9050',
      username: 'admin',
      password: '1234',
    });

    const imageData = await readFile('comprovante.png');
    await tefip.printImage.post(imageData);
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

    $imageData = file_get_contents('comprovante.png') ?: throw new RuntimeException('Não foi possível ler comprovante.png');
    $tefip->printImage->post($imageData);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    image_data = File.binread('comprovante.png')
    uri = URI('http://localhost:9050/print/image')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/octet-stream')
    req.basic_auth('admin', '1234')
    req.body = image_data
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.TefIPClient;
    import java.nio.file.Files;
    import java.nio.file.Paths;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    byte[] imageData = Files.readAllBytes(Paths.get("comprovante.png"));
    tefip.printImage().post(imageData);
    ```

=== "Kotlin"

    ```kotlin
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.TefIPClient
    import java.io.File

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val imageData = File("comprovante.png").readBytes()
    tefip.printImage().post(imageData)
    ```

=== "C#"

    ```csharp
    // TefIP.Sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    using System.IO;
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var image = File.ReadAllBytes("comprovante.png");
    await tefip.PrintImage.PostAsync(image);
    ```

---

## POST /print/text

Imprime um comprovante montado linha a linha. O corpo é um array JSON; cada item é um objeto `line` com um elemento.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/impressao-texto.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
[
  { "line": { "content": "COMPROVANTE", "customization": { "font_size": 20, "font_style": { "bold": true }, "alignment": 1 } } },
  { "line": { "divider": true } },
  { "line": { "content": "Produto: Coca-Cola", "customization": { "font_size": 14, "alignment": 0 } } },
  { "line": { "content": "Valor:   R$ 5,00", "customization": { "font_size": 14, "alignment": 0 } } },
  { "line": { "divider": true } },
  { "line": { "content": "Obrigado pela compra!", "customization": { "font_size": 14, "alignment": 1 } } }
]
```

### Formato do conteúdo

O mesmo formato vale para `content` em [`POST /display/text`](display.md#post-displaytext).

| Elemento | Exemplo |
|----------|---------|
| Texto | `{ "line": { "content": "Olá", "customization": { ... } } }` |
| Divisor | `{ "line": { "divider": true } }` |
| Espaço em branco | `{ "line": { "jump": 1 } }` |
| QR Code | `{ "line": { "qrcode": { "size": 150, "content": "https://example.com", "level": "M" } } }` |
| Código de barras | `{ "line": { "barcode": { "type": "code128", "content": "123456", "size": 80, "drawText": true } } }` |

Campos de `customization` (todos opcionais):

| Campo | Tipo | Padrão | Descrição |
|-------|------|--------|-----------|
| `font_size` | int | `12` | Tamanho da fonte |
| `font_style` | objeto | - | `{ "bold": true, "italic": false }` |
| `alignment` | int | `1` | `0` esquerda, `1` centro, `2` direita, `3` justificado |
| `reverse` | bool | `false` | Texto branco sobre fundo preto |

Para colunas e tabelas (`column`), veja o exemplo completo do `POST /print/text` na especificação OpenAPI servida em `/docs`.

**Resposta 200**

```json
{ "message": "Impressão realizada com sucesso" }
```

**Resposta 400** (corpo vazio; o `code` do corpo é `500`, diferente do status HTTP)

```json
{ "code": 500, "message": "Nenhum texto enviado" }
```

**Resposta 400** (corpo que não é JSON)

```json
{ "code": 400, "message": "Requisição inválida: Dados de impressão incorretos" }
```

A estrutura dos elementos não é validada antes da impressão.

**Resposta 500** (falha da impressora)

```json
{ "code": 500, "message": "Erro ao imprimir" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/print/text \
         -d '[
           {"line": {"content": "COMPROVANTE", "customization": {"font_size": 20, "font_style": {"bold": true}, "alignment": 1}}},
           {"line": {"divider": true}},
           {"line": {"content": "Obrigado!", "customization": {"font_size": 14, "alignment": 1}}}
         ]'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.printText.post(
      text: [
        {'line': {'content': 'COMPROVANTE', 'customization': {'font_size': 20, 'font_style': {'bold': true}, 'alignment': 1}}},
        {'line': {'divider': true}},
        {'line': {'content': 'Obrigado!', 'customization': {'font_size': 14, 'alignment': 1}}},
      ],
    );
    ```

=== "JavaScript"

    ```js
    await tefip.printText.post([
      { line: { content: 'COMPROVANTE', customization: { font_size: 20, font_style: { bold: true }, alignment: 1 } } },
      { line: { divider: true } },
      { line: { content: 'Obrigado!', customization: { font_size: 14, alignment: 1 } } },
    ]);
    ```

=== "PHP"

    ```php
    <?php
    $tefip->printText->post([
        ['line' => ['content' => 'COMPROVANTE', 'customization' => ['font_size' => 20, 'font_style' => ['bold' => true], 'alignment' => 1]]],
        ['line' => ['divider' => true]],
        ['line' => ['content' => 'Obrigado!', 'customization' => ['font_size' => 14, 'alignment' => 1]]],
    ]);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/print/text')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = [
      { line: { content: 'COMPROVANTE', customization: { font_size: 20, font_style: { bold: true }, alignment: 1 } } },
      { line: { divider: true } },
      { line: { content: 'Obrigado!', customization: { font_size: 14, alignment: 1 } } },
    ].to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.TextAlignment;
    import br.com.tefip.sdk.TextLine;
    import br.com.tefip.sdk.TextStyle;
    import java.util.Arrays;

    TextStyle title =
        TextStyle.builder().fontSize(20).bold(true).alignment(TextAlignment.CENTER).build();
    TextStyle footer = TextStyle.builder().fontSize(14).alignment(TextAlignment.CENTER).build();
    tefip
        .printText()
        .post(
            Arrays.asList(
                TextLine.text("COMPROVANTE", title),
                TextLine.divider(),
                TextLine.text("Obrigado!", footer)));
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.TextAlignment
    import br.com.tefip.sdk.TextLine
    import br.com.tefip.sdk.TextStyle

    val title = TextStyle.builder().fontSize(20).bold(true).alignment(TextAlignment.CENTER).build()
    val footer = TextStyle.builder().fontSize(14).alignment(TextAlignment.CENTER).build()
    tefip.printText().post(
        listOf(
            TextLine.text("COMPROVANTE", title),
            TextLine.divider(),
            TextLine.text("Obrigado!", footer),
        ),
    )
    ```

=== "C#"

    ```csharp
    using TefIP;

    var title = new TextStyle { FontSize = 20, Bold = true, Alignment = TextAlignment.Center };
    var footer = new TextStyle { FontSize = 14, Alignment = TextAlignment.Center };
    await tefip.PrintText.PostAsync(new[]
    {
        TextLine.Text("COMPROVANTE", title),
        TextLine.Divider(),
        TextLine.Text("Obrigado!", footer),
    });
    ```

---

## POST /print/xml

Imprime o cupom fiscal a partir do XML da nota (NF-e, NFC-e ou CF-e SAT). Veja os [requisitos do XML](#requisitos-do-xml).

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/impressao-danfe-xml.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

O conteúdo do XML como texto.

| Header | Valor |
|--------|-------|
| `Content-Type` | `text/xml` (não verificado) |

```xml
<?xml version="1.0" encoding="UTF-8"?>
<nfeProc xmlns="http://www.portalfiscal.inf.br/nfe" versao="4.00">
  ...
</nfeProc>
```

**Resposta 200**

```json
{ "message": "Impressão realizada com sucesso" }
```

**Resposta 400** (corpo vazio; o `code` do corpo é `403`, diferente do status HTTP)

```json
{ "code": 403, "message": "Nenhum XML enviado" }
```

**Resposta 400** (XML que não é fiscal ou sem um campo exigido)

```json
{ "code": 400, "message": "Requisição inválida: XML não é fiscal" }
```
```json
{ "code": 400, "message": "Requisição inválida: emit.enderEmit é obrigatório" }
```

**Resposta 500** (falha da impressora)

```json
{ "code": 500, "message": "Erro ao imprimir" }
```

XML malformado também responde `500`, com `{ "code": -1, "message": "Erro inesperado ocorreu!" }`.

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: text/xml" \
         -X POST http://localhost:9050/print/xml \
         --data-binary @nota-fiscal.xml
    ```

=== "Dart"

    ```dart
    import 'dart:io';

    final xml = await File('nota-fiscal.xml').readAsString();
    await TefIP.instance.printXml.post(xml: xml);
    ```

=== "JavaScript"

    ```js
    import { readFile } from 'node:fs/promises';

    const xml = await readFile('nota-fiscal.xml', 'utf8');
    await tefip.printXml.post(xml);
    ```

=== "PHP"

    ```php
    <?php
    $xml = file_get_contents('nota-fiscal.xml') ?: throw new RuntimeException('Não foi possível ler nota-fiscal.xml');
    $tefip->printXml->post($xml);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    xml = File.read('nota-fiscal.xml')
    uri = URI('http://localhost:9050/print/xml')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'text/xml')
    req.basic_auth('admin', '1234')
    req.body = xml
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import java.nio.charset.StandardCharsets;
    import java.nio.file.Files;
    import java.nio.file.Paths;

    String xml =
        new String(Files.readAllBytes(Paths.get("nota-fiscal.xml")), StandardCharsets.UTF_8);
    tefip.printXml().post(xml);
    ```

=== "Kotlin"

    ```kotlin
    import java.io.File

    val xml = File("nota-fiscal.xml").readText()
    tefip.printXml().post(xml)
    ```

=== "C#"

    ```csharp
    using System.IO;

    var xml = File.ReadAllText("nota-fiscal.xml");
    await tefip.PrintXml.PostAsync(xml);
    ```

---

## POST /print/acbr

Imprime um layout escrito com tags ACBr, enviado como texto puro no corpo da requisição (sem JSON). Serve para reaproveitar layouts de PDV já escritos nesse padrão.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/impressao-acbr.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

Texto puro com as tags ACBr. As tags não diferenciam maiúsculas de minúsculas.

| Header | Valor |
|--------|-------|
| `Content-Type` | `text/plain` |

**Tags suportadas**

| Categoria | Tags |
|-----------|------|
| Estilo | `<n>` negrito, `<i>` itálico, `<s>` sublinhado (impresso em negrito), `<in>` invertido, `<e>` expandido, `<c>` condensado, `<a>` altura dupla |
| Alinhamento | `</ce>` centro, `</ae>` esquerda, `</ad>` direita |
| Estrutura | `</zera>` reset, `</fn>` fonte normal, `</linha_simples>` e `</linha_dupla>` divisórias, `<qrcode>...</qrcode>` QR Code |
| Código de barras | `<ean8>`, `<ean13>`, `<upca>`, `<code39>`, `<inter>`, `<code128>` (e `code128a`, `code128b`, `code128c`), `<std>`, `<code11>`, `<code93>`, `<upce>`, `<codabar>`, `<msi>`, cada um com o conteúdo entre a tag de abertura e a de fechamento |
| Ajuste de código de barras | `<barra_mostrar>0</barra_mostrar>` oculta o texto sob o código, `<barra_altura>80</barra_altura>` define a altura |

!!! note "Tags ignoradas"
    `</logo>`, `</corte_total>`, `</corte_parcial>`, `</fa>`, `</fb>` e `<barra_largura>` são aceitas sem efeito no terminal. Tags desconhecidas são descartadas e não aparecem na impressão.

**Resposta 200**

```json
{ "message": "Impressão realizada com sucesso" }
```

**Resposta 400** (corpo vazio)

```json
{ "code": 400, "message": "Nenhum conteúdo enviado" }
```

**Resposta 500** (falha da impressora)

```json
{ "code": 500, "message": "Erro ao imprimir" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: text/plain" \
         -X POST http://localhost:9050/print/acbr \
         --data-binary $'</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.printAcbr.post(
      content: '</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>',
    );
    ```

=== "JavaScript"

    ```js
    await tefip.printAcbr.post('</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>');
    ```

=== "PHP"

    ```php
    <?php
    $tefip->printAcbr->post("</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>");
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    layout = "</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>"
    uri = URI('http://localhost:9050/print/acbr')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'text/plain')
    req.basic_auth('admin', '1234')
    req.body = layout
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.printAcbr().post("</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>");
    ```

=== "Kotlin"

    ```kotlin
    tefip.printAcbr().post("</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>")
    ```

=== "C#"

    ```csharp
    await tefip.PrintAcbr.PostAsync("</ce><n>TEF IP</n>\n</ae>Obrigado pela compra!\n</linha_simples>");
    ```
