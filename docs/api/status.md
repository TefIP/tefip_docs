# Status

Endpoints para monitorar o servidor TEF IP, consultar informações do dispositivo e reiniciar o aplicativo remotamente.

!!! note "Vídeo de demonstração"
    A captura usa valores fictícios. Como foi gravada em Windows, `POST /restart` mostra o `403` previsto para desktop; o reinício real está disponível apenas em Android e iOS.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/status-api-e-reinicio-windows.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

!!! tip "Disponíveis mesmo durante operações"
    `GET /status`, `GET /info` e `POST /restart` respondem mesmo quando há uma operação em andamento (`isBusy` igual a `true`), sem o `503` de servidor ocupado.

---

## GET /status

Verifica se o servidor está no ar e retorna o tempo de atividade do aplicativo.

`GET /status` não é uma rota pública. Exige o mesmo Basic Auth das demais rotas e, sem ele, responde `401`. As rotas públicas estão em [Autenticação da API](../comportamento.md#autenticacao-da-api).

**Resposta**

```json
{
  "status": "ok",
  "uptimeSeconds": 144,
  "startedAt": "2026-01-28T16:20:53.223883"
}
```

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `status` | string | Sempre `"ok"` quando o servidor responde |
| `uptimeSeconds` | int | Segundos desde a inicialização do aplicativo |
| `startedAt` | string | Data e hora de início do aplicativo em ISO 8601, no horário local do dispositivo e sem fuso |

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         http://localhost:9050/status
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final status = await TefIP.instance.status.get();
    print(status.uptimeSeconds);
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/status', {
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
      },
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://localhost:9050/status');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/status')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## GET /info

Retorna informações detalhadas sobre o aplicativo e o dispositivo, incluindo o estado atual do servidor.

**Resposta**

```json
{
  "appName": "TEF IP",
  "version": "1.2.0",
  "build": "42",
  "platform": "android",
  "locale": "pt_BR",
  "timeZone": "-03",
  "mode": "Release",
  "isActive": true,
  "isBusy": false
}
```

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `appName` | string | Nome do aplicativo |
| `version` | string | Versão semântica |
| `build` | string | Número de build |
| `platform` | string | Plataforma do dispositivo, como `android` ou `windows` |
| `locale` | string | Locale configurado no dispositivo |
| `timeZone` | string | Abreviação do fuso horário do dispositivo |
| `mode` | string | Modo de compilação (`Release`, `Profile` ou `Debug`) |
| `isActive` | bool | `true` quando o app está em primeiro plano |
| `isBusy` | bool | `true` quando há uma operação exclusiva em andamento: pagamento, estorno, impressão, aplicação de configuração ou desativação do terminal |

!!! tip "Monitorando isBusy"
    Enquanto `isBusy` for `true`, as rotas sujeitas ao bloqueio retornam `503`. Veja [Servidor ocupado](../comportamento.md#servidor-ocupado).

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         http://localhost:9050/info
    ```

=== "Dart"

    ```dart
    final info = await TefIP.instance.info.get();
    print('${info.appName} v${info.version}, isBusy: ${info.isBusy}');
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/info', {
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
      },
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://localhost:9050/info');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/info')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

---

## POST /restart

Reinicia o aplicativo TEF IP remotamente. Disponível apenas em Android e iOS.

!!! warning "Somente dispositivos móveis"
    No Windows, este endpoint retorna `403`.

**Resposta 200**

Mesma estrutura de `GET /status`. A resposta é montada antes do reinício, então `uptimeSeconds` e `startedAt` são os da execução que está sendo encerrada. O reinício é disparado em seguida e a conexão pode cair antes de a resposta chegar; confirme com `GET /status`.

```json
{
  "status": "ok",
  "uptimeSeconds": 3600,
  "startedAt": "2026-03-25T10:00:00.000000"
}
```

**Resposta 403**

```json
{
  "code": 403,
  "message": "Reinicialização disponível apenas para dispositivos móveis"
}
```

**Resposta 500** (o sistema recusou o reinício)

```json
{
  "code": -1,
  "message": "Erro inesperado ocorreu!"
}
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X POST http://localhost:9050/restart
    ```

=== "Dart"

    ```dart
    final result = await TefIP.instance.restart.post();
    print(result.status);
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/restart', {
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
    $ch = curl_init('http://localhost:9050/restart');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'POST');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/restart')
    req = Net::HTTP::Post.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```
