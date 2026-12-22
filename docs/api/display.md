# Display

Endpoints para controlar a tela do terminal: exibir imagens, textos formatados e carrosséis, e fechar o que estiver exibido.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

---

## Quando usar o display

Cada tela de display abre por cima da tela atual do app. Exibir conteúdo não ocupa o terminal, mas enquanto um pagamento, estorno ou impressão está em andamento as rotas `/display` respondem `503`. Veja [Servidor ocupado](../comportamento.md#servidor-ocupado).

- **Antes do pagamento:** valor total, promoção ou instruções de atendimento.
- **Após o pagamento:** confirmação, agradecimento ou próxima promoção.
- **Terminal ocioso:** carrossel de imagens enquanto o terminal aguarda o próximo cliente.

Ao finalizar ou cancelar uma venda (`POST /sale/finalize` ou `POST /sale/cancel`), o TEF IP fecha as telas de display abertas.

---

## POST /display/image

Exibe uma imagem em tela cheia, com zoom por toque. A imagem pode ser enviada de duas formas.

Vídeo: imagem em tela cheia. O PDV envia um PNG no corpo com `showCloseButton=true` e o terminal exibe a imagem.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/display-imagem-tela-cheia.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição: bytes da imagem**

Bytes binários da imagem, enviados diretamente no corpo da requisição. Qualquer `Content-Type` diferente de `application/json` é tratado como bytes.

| Header | Valor |
|--------|-------|
| `Content-Type` | `application/octet-stream` |

| Parâmetro de query | Tipo | Descrição |
|--------------------|------|-----------|
| `showCloseButton` | boolean | Envie `false` para ocultar o botão de fechar sobre a imagem. Qualquer outro valor, ou a ausência do parâmetro, mantém o botão visível. Vale apenas para o corpo de bytes |

**Corpo da requisição: JSON com URL ou base64**

Com `Content-Type: application/json`, envie a URL da imagem ou a imagem em base64:

```json
{
  "image": "https://example.com/promocao.png",
  "showCloseButton": true
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `image` | string | Sim | URL http(s) da imagem (até 2048 caracteres, com host, sem usuário e senha) ou a imagem em base64. Valores iniciados por `http://` ou `https://` são tratados como URL; os demais, como base64 |
| `showCloseButton` | boolean | Não | Se `false`, oculta o botão de fechar sobre a imagem (padrão: `true`) |

Com URL, o terminal baixa a imagem antes de abrir a tela:

- tamanho máximo de 20 MiB;
- no máximo 15 segundos de download;
- até 8192 × 8192 pixels (largura vezes altura);
- até 3 redirecionamentos.

Qualquer formato de imagem que o terminal consiga ler é aceito (PNG, JPG, GIF, WebP, BMP). Se o servidor da URL não responder `200`, passar do limite de tamanho ou de tempo, ou devolver algo que não seja imagem, a resposta é `502` e nenhuma tela é aberta. Se outro comando de display (imagem, texto, carrossel ou `clear`) ou a finalização ou o cancelamento de uma venda acontecer durante o download, a imagem baixada é descartada e a resposta é `500`.

**Resposta 200**

```json
{ "message": "Imagem exibida com sucesso" }
```

**Resposta 400** (corpo de bytes vazio)

```json
{ "code": 400, "message": "Nenhuma imagem enviada" }
```

**Resposta 400** (JSON inválido, sem `image` ou com `image` fora do formato)

```json
{ "code": 400, "message": "Requisição inválida: image deve ser uma URL http(s) ou base64 (recebido: texto de 12 caracteres)" }
```

**Resposta 500** (erro ao exibir, ou imagem substituída por outro comando durante o download)

```json
{ "code": 500, "message": "Erro ao exibir imagem" }
```

**Resposta 502** (falha ao baixar a imagem da URL)

```json
{ "code": 502, "message": "Não foi possível baixar a imagem da URL informada" }
```

**Resposta 503** (terminal ocupado, inclusive quando um pagamento começa durante o download)

```json
{ "code": 503, "message": "Aplicativo ocupado realizando outra operação, tente mais tarde!" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/octet-stream" \
         -X POST http://localhost:9050/display/image \
         --data-binary @imagem.png
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'dart:io';

    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final imageData = await File('imagem.png').readAsBytes();
    await TefIP.instance.displayImage.post(imageData: imageData);
    ```

=== "JavaScript"

    ```js
    import { readFile } from 'node:fs/promises';

    const imageBytes = await readFile('imagem.png');
    const res = await fetch('http://localhost:9050/display/image', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
        'Content-Type': 'application/octet-stream',
      },
      body: imageBytes,
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $imageData = file_get_contents('imagem.png');
    $ch = curl_init('http://localhost:9050/display/image');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/octet-stream']);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, $imageData);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    image_data = File.binread('imagem.png')
    uri = URI('http://localhost:9050/display/image')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/octet-stream')
    req.basic_auth('admin', '1234')
    req.body = image_data
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

**Com URL (JSON)**

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/display/image \
         -d '{"image": "https://example.com/promocao.png", "showCloseButton": true}'
    ```

=== "Dart"

    ```dart
    // falha no download lança TefIPRequestException com statusCode 502
    await TefIP.instance.displayImage.postSource(
      request: DisplayImageRequestModel(
        image: 'https://example.com/promocao.png', // ou a imagem em base64
        showCloseButton: true,
      ),
    );
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/display/image', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ image: 'https://example.com/promocao.png', showCloseButton: true }),
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://localhost:9050/display/image');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
        'image' => 'https://example.com/promocao.png',
        'showCloseButton' => true,
    ]));
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/display/image')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { image: 'https://example.com/promocao.png', showCloseButton: true }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## POST /display/text

Exibe texto formatado em tela cheia. O conteúdo usa o mesmo formato de linhas do [`POST /print/text`](print.md#formato-do-conteudo).

Vídeo: texto estruturado. Três linhas com tamanhos diferentes sobre fundo colorido, com botão de fechar.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/display-texto-estruturado.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "content": [
    { "line": { "content": "Bem-vindo!", "customization": { "font_size": 24, "font_style": { "bold": true }, "alignment": 1 } } },
    { "line": { "divider": true } },
    { "line": { "content": "Aguarde o atendimento.", "customization": { "font_size": 16, "alignment": 1 } } }
  ],
  "backgroundColor": "#FFFFFF",
  "showCloseButton": true
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `content` | array | Sim | Linhas a exibir (formato em [Formato do conteúdo](print.md#formato-do-conteudo)) |
| `backgroundColor` | string | Não | Nome de cor (ex.: `"white"`, `"black"`, `"blue"`, `"orange"`) ou hex `#RRGGBB` / `#AARRGGBB`. Valor ausente ou não reconhecido vira branco |
| `showCloseButton` | bool | Não | Exibe o botão de fechar a tela (padrão: `true`) |

**Resposta 200**

```json
{ "message": "Texto exibido com sucesso" }
```

**Resposta 400** (corpo vazio; o `code` do corpo é `403`, diferente do status HTTP)

```json
{ "code": 403, "message": "Nenhum texto enviado" }
```

JSON malformado também responde `400`, com `"message": "Requisição inválida: <detalhe do erro>"`.

**Resposta 500** (erro ao exibir)

```json
{ "code": 500, "message": "Erro ao exibir texto" }
```

Sem `content`, a resposta é `500` com `{ "code": -1, "message": "Erro inesperado ocorreu!" }`.

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/display/text \
         -d '{
           "content": [
             { "line": { "content": "Bem-vindo!", "customization": { "font_size": 24, "font_style": { "bold": true }, "alignment": 1 } } }
           ],
           "backgroundColor": "#FFFFFF",
           "showCloseButton": true
         }'
    ```

=== "Dart"

    ```dart
    await TefIP.instance.displayText.post(
      displayTextRequest: DisplayTextRequestModel(
        content: [
          {'line': {'content': 'Bem-vindo!', 'customization': {'font_size': 24, 'font_style': {'bold': true}, 'alignment': 1}}},
        ],
        backgroundColor: '#FFFFFF',
        showCloseButton: true,
      ),
    );
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/display/text', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        content: [
          { line: { content: 'Bem-vindo!', customization: { font_size: 24, font_style: { bold: true }, alignment: 1 } } },
        ],
        backgroundColor: '#FFFFFF',
        showCloseButton: true,
      }),
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://localhost:9050/display/text');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
        'content' => [
            ['line' => ['content' => 'Bem-vindo!', 'customization' => ['font_size' => 24, 'font_style' => ['bold' => true], 'alignment' => 1]]],
        ],
        'backgroundColor' => '#FFFFFF',
        'showCloseButton' => true,
    ]));
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/display/text')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = {
      content: [
        { line: { content: 'Bem-vindo!', customization: { font_size: 24, font_style: { bold: true }, alignment: 1 } } },
      ],
      backgroundColor: '#FFFFFF',
      showCloseButton: true,
    }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## POST /display/carousel

Exibe um carrossel de imagens em tela cheia, trocando de imagem em intervalos configuráveis.

Vídeo: carrossel. Três imagens PNG em base64 são exibidas em sequência, com indicador de posição.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/display-slides-carrossel.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "images": [
    "https://example.com/banner-1.png",
    "<base64 da imagem 2>"
  ],
  "intervalMs": 3000,
  "transition": "fade",
  "backgroundColor": "#000000",
  "showCloseButton": false
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `images` | array de string | Sim | Pelo menos uma imagem. Cada item é a imagem em base64 ou uma URL http(s) (até 2048 caracteres, com host, sem usuário e senha); os dois formatos podem ser misturados. Ao contrário de `/display/image`, as URLs não são baixadas antes de abrir a tela |
| `intervalMs` | int | Não | Intervalo entre imagens em ms (padrão: `3000`) |
| `transition` | string | Não | Animação de transição (padrão: `"fade"`) |
| `backgroundColor` | string | Não | Nome de cor ou hex, como em `/display/text` (padrão: branco) |
| `showCloseButton` | bool | Não | Exibe o botão de fechar (padrão: `false`) |

**Valores de `transition`**

| Valor | Descrição |
|-------|-----------|
| `"fade"` | Transição por dissolução (padrão) |
| `"slide"` | Transição por deslizamento |
| `"none"` | Sem animação de transição |

**Resposta 200**

```json
{ "message": "Carousel exibido com sucesso" }
```

**Resposta 400** (o `code` do corpo é `403`, diferente do status HTTP)

```json
{ "code": 403, "message": "Nenhum dado enviado" }
```
```json
{ "code": 403, "message": "Lista de imagens não pode ser vazia" }
```
```json
{ "code": 403, "message": "Erro ao processar carousel: image deve ser uma URL http(s) ou base64 (recebido: texto de 12 caracteres)" }
```

A última mensagem também aparece, com outro detalhe, para JSON malformado.

**Resposta 500** (erro ao exibir)

```json
{ "code": 500, "message": "Erro ao exibir carousel" }
```

Sem `images` ou com `transition` fora da tabela, a resposta é `500` com `{ "code": -1, "message": "Erro inesperado ocorreu!" }`.

### Exemplos de integração

=== "cURL"

    ```bash
    # Converta as imagens para Base64 antes de enviar
    IMG1=$(base64 -w 0 imagem1.png)
    IMG2=$(base64 -w 0 imagem2.png)

    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/display/carousel \
         -d "{\"images\":[\"$IMG1\",\"$IMG2\"],\"intervalMs\":3000,\"transition\":\"fade\",\"backgroundColor\":\"#000000\"}"
    ```

=== "Dart"

    ```dart
    import 'dart:convert';
    import 'dart:io';

    final img1 = base64Encode(await File('imagem1.png').readAsBytes());
    final img2 = base64Encode(await File('imagem2.png').readAsBytes());
    await TefIP.instance.displayCarousel.post(
      displayCarouselRequest: DisplayCarouselRequestModel(
        images: [img1, img2], // base64 ou URLs http(s)
        intervalMs: 3000,
        transition: TefIPCarouselTransition.fade,
        backgroundColor: '#000000',
      ),
    );
    ```

=== "JavaScript"

    ```js
    import { readFile } from 'node:fs/promises';

    const img1 = (await readFile('imagem1.png')).toString('base64');
    const img2 = (await readFile('imagem2.png')).toString('base64');

    const res = await fetch('http://localhost:9050/display/carousel', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        images: [img1, img2],
        intervalMs: 3000,
        transition: 'fade',
        backgroundColor: '#000000',
      }),
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $img1 = base64_encode(file_get_contents('imagem1.png'));
    $img2 = base64_encode(file_get_contents('imagem2.png'));

    $ch = curl_init('http://localhost:9050/display/carousel');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
        'images'          => [$img1, $img2],
        'intervalMs'      => 3000,
        'transition'      => 'fade',
        'backgroundColor' => '#000000',
    ]));
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'
    require 'base64'

    img1 = Base64.strict_encode64(File.binread('imagem1.png'))
    img2 = Base64.strict_encode64(File.binread('imagem2.png'))

    uri = URI('http://localhost:9050/display/carousel')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = {
      images: [img1, img2],
      intervalMs: 3000,
      transition: 'fade',
      backgroundColor: '#000000',
    }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## POST /display/clear

Fecha todas as telas de display abertas. Se a tela atual for de display, a venda em exibição no terminal também é descartada; quando não sobra outra tela, o app volta à tela inicial. Sem tela de display aberta, nada muda e a resposta é `200`.

Para fechar só a tela de display atual e manter a venda, use [`POST /display/pop`](#post-displaypop).

Não há corpo na requisição.

Vídeo: limpar o display. Com um texto na tela, a chamada volta à tela inicial.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/display-limpar-voltar-inicio.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

```json
{ "message": "Display limpo com sucesso" }
```

**Resposta 500** (erro ao fechar as telas)

```json
{ "code": 500, "message": "Erro ao limpar display" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X POST http://localhost:9050/display/clear
    ```

=== "Dart"

    ```dart
    await TefIP.instance.displayClear.post();
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/display/clear', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
      },
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://localhost:9050/display/clear');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'POST');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/display/clear')
    req = Net::HTTP::Post.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## POST /display/pop

Fecha a tela de display atual e volta à tela anterior, sem descartar a venda em andamento. Sem tela de display aberta, nada muda e a resposta é `200`.

Não há corpo na requisição.

Vídeo: voltar à tela anterior. Uma imagem é aberta sobre um texto; a chamada fecha a imagem e o texto volta.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/display-pop-voltar-tela-anterior.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Resposta 200**

```json
{ "message": "Display fechado com sucesso" }
```

**Resposta 500** (erro ao fechar a tela)

```json
{ "code": 500, "message": "Erro ao fechar display" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X POST http://localhost:9050/display/pop
    ```

=== "Dart"

    ```dart
    await TefIP.instance.displayPop.post();
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/display/pop', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
      },
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://localhost:9050/display/pop');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'POST');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/display/pop')
    req = Net::HTTP::Post.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```
