# Logs

Endpoints para consultar, acompanhar em tempo real e exportar os logs do TEF IP, usados para investigar falhas de integração e o comportamento do servidor.

!!! warning "Autenticação"
    O visualizador em `GET /logs/viewer` é público. Use as credenciais configuradas no TEF IP para consultar, baixar ou acompanhar os logs. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

A captura HTTP local registra o caminho das requisições de `/card`, incluindo a referência quando ela aparece na URL. Os corpos de requisição e resposta dessas rotas ficam fora do log. Use referências sem dados pessoais.

`GET /logs`, `GET /logs/zip/download` e `GET /logs/stream` respondem `503` enquanto houver uma operação exclusiva em andamento ([servidor ocupado](../comportamento.md#servidor-ocupado)). `GET /logs/viewer` não tem esse bloqueio.

Use `GET /logs` para análise pontual, `GET /logs/stream` para acompanhar em tempo real e `GET /logs/zip/download` para anexar os registros a um chamado.

---

## GET /logs

Retorna uma lista de logs, com suporte a filtros por nível, origem, intervalo de datas e texto.

!!! note "Vídeos de demonstração"
    Os vídeos desta página usam registros e credenciais fictícios.

Vídeo: consulta com filtros. A resposta traz o registro com `id`, `level`, `source`, `message`, `details` e `createdAt`.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/logs-consulta-api.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: outra gravação da mesma consulta. A resposta aparece como uma lista com um objeto sem campos (`[{}]`); para ver os campos, use o vídeo anterior.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/logs-consultar-pela-api.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Query parameters**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `level` | string | Não | Nível do log: `fatal`, `error`, `warning`, `info`, `trace`, `path`, `debug` |
| `source` | string | Não | Origem do log: `app`, `router`, `http`, `relay` |
| `dateFrom` | string | Não | Data/hora inicial em ISO 8601 |
| `dateTo` | string | Não | Data/hora final em ISO 8601 |
| `limit` | int | Não | Número máximo de registros lidos |
| `search` | string | Não | Busca parcial, sem diferenciar maiúsculas, em `message` e `details`. É aplicada depois de `limit`, sobre os registros já lidos |
| `includeDetails` | string | Não | `false` omite `details` de cada registro. Qualquer outro valor, ou a ausência do parâmetro, inclui |

**Resposta**

```json
[
  {
    "id": 1042,
    "level": "error",
    "source": "http",
    "message": "POST /transaction retornou 500",
    "details": "Exception: connection refused\n  at ...",
    "createdAt": 1718461800
  }
]
```

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | int | Identificador numérico do log |
| `level` | string | Severidade do evento |
| `source` | string | Origem do log |
| `message` | string | Mensagem principal |
| `details` | string \| null | Detalhes adicionais, como stack trace |
| `createdAt` | int | Data e hora do registro, em segundos desde a época Unix |

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         "http://localhost:9050/logs?level=error&source=http&limit=50&search=timeout"
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final logs = await TefIP.instance.log.getAll(
      level: TefIPLogLevel.error,
      source: TefIPLogSource.http,
      limit: 50,
      search: 'timeout',
    );
    for (final log in logs) {
      print(log.message);
    }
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

    const logs = await tefip.log.getAll({
      level: 'error',
      source: 'http',
      limit: 50,
      search: 'timeout',
    });
    for (const log of logs) {
      console.log(log.message);
    }
    ```

=== "PHP"

    ```php
    <?php
    // tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    require __DIR__ . '/vendor/autoload.php';

    use TefIP\Enum\LogLevel;
    use TefIP\Enum\LogSource;
    use TefIP\Model\Log\LogFilter;
    use TefIP\TefIP;

    $tefip = new TefIP(
        baseUrl: 'http://localhost:9050',
        username: 'admin',
        password: '1234',
    );

    $logs = $tefip->log->getAll(
        new LogFilter(level: LogLevel::Error, source: LogSource::Http, limit: 50),
        search: 'timeout',
    );
    foreach ($logs as $log) {
        echo $log->message, PHP_EOL;
    }
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/logs?level=error&source=http&limit=50&search=timeout')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.LogEntry;
    import br.com.tefip.sdk.LogFilter;
    import br.com.tefip.sdk.LogLevel;
    import br.com.tefip.sdk.LogSource;
    import br.com.tefip.sdk.TefIPClient;
    import java.util.List;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    LogFilter filter =
        LogFilter.builder().level(LogLevel.ERROR).source(LogSource.HTTP).limit(50).build();
    List<LogEntry> logs = tefip.log().getAll(filter, "timeout", null);
    for (LogEntry log : logs) {
      System.out.println(log.getMessage());
    }
    ```

=== "Kotlin"

    ```kotlin
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.LogFilter
    import br.com.tefip.sdk.LogLevel
    import br.com.tefip.sdk.LogSource
    import br.com.tefip.sdk.TefIPClient

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val filter = LogFilter.builder().level(LogLevel.ERROR).source(LogSource.HTTP).limit(50).build()
    val logs = tefip.log().getAll(filter, "timeout", null)
    for (log in logs) {
        println(log.message)
    }
    ```

=== "C#"

    ```csharp
    // TefIP.Sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    using System;
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var filter = new LogFilter { Level = LogLevel.Error, Source = LogSource.Http, Limit = 50 };
    var logs = await tefip.Log.GetAllAsync(filter, search: "timeout");
    foreach (var log in logs)
    {
        Console.WriteLine(log.Message);
    }
    ```

---

## GET /logs/zip/download

Exporta os logs filtrados como um arquivo ZIP. O arquivo retornado contém `tefip_logs.log` em texto plano.

**Query parameters**

Os mesmos filtros de `GET /logs` são aceitos, exceto `search` e `includeDetails`.

**Resposta 200**

| Header | Valor |
|--------|-------|
| `Content-Type` | `application/zip` |
| `Content-Disposition` | `attachment; filename="tefip_logs.zip"` |

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -o tefip_logs.zip \
         "http://localhost:9050/logs/zip/download?level=error&limit=200"
    ```

=== "Dart"

    ```dart
    import 'dart:io';

    final zipBytes = await TefIP.instance.log.downloadZip(
      level: TefIPLogLevel.error,
      limit: 200,
    );
    await File('tefip_logs.zip').writeAsBytes(zipBytes);
    ```

=== "JavaScript"

    ```js
    import { writeFile } from 'node:fs/promises';

    const zipBytes = await tefip.log.downloadZip({ level: 'error', limit: 200 });
    await writeFile('tefip_logs.zip', zipBytes);
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Enum\LogLevel;
    use TefIP\Model\Log\LogFilter;

    $zipBytes = $tefip->log->downloadZip(new LogFilter(level: LogLevel::Error, limit: 200));
    file_put_contents('tefip_logs.zip', $zipBytes);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'

    uri = URI('http://localhost:9050/logs/zip/download?level=error&limit=200')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    File.binwrite('tefip_logs.zip', res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.LogFilter;
    import br.com.tefip.sdk.LogLevel;
    import java.nio.file.Files;
    import java.nio.file.Paths;

    byte[] zipBytes =
        tefip.log().downloadZip(LogFilter.builder().level(LogLevel.ERROR).limit(200).build());
    Files.write(Paths.get("tefip_logs.zip"), zipBytes);
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.LogFilter
    import br.com.tefip.sdk.LogLevel
    import java.io.File

    val zipBytes = tefip.log().downloadZip(LogFilter.builder().level(LogLevel.ERROR).limit(200).build())
    File("tefip_logs.zip").writeBytes(zipBytes)
    ```

=== "C#"

    ```csharp
    using System.IO;
    using TefIP;

    var zipBytes = await tefip.Log.DownloadZipAsync(new LogFilter { Level = LogLevel.Error, Limit = 200 });
    File.WriteAllBytes("tefip_logs.zip", zipBytes);
    ```

---

## GET /logs/stream

Abre uma conexão SSE (Server-Sent Events) e envia um evento para cada log gerado enquanto a conexão estiver aberta. O evento traz o registro no mesmo formato de `GET /logs`.

**Resposta**

```text
:<1500 espaços>
data: {"id":1043,"level":"info","source":"http","message":"POST /transaction 200","details":null,"createdAt":1718461800}

: heartbeat

```

- Cada evento é precedido por uma linha de comentário SSE (`:` seguido de 1500 espaços) que força a entrega imediata pela rede. Clientes SSE ignoram essa linha.
- A cada 30 segundos o servidor envia o comentário `: heartbeat` para manter a conexão aberta.

| Header | Valor |
|--------|-------|
| `Content-Type` | `text/event-stream; charset=utf-8` |
| `Cache-Control` | `no-cache` |
| `X-Accel-Buffering` | `no` |

### Exemplos de integração

=== "cURL"

    ```bash
    curl -N -u admin:1234 \
         http://localhost:9050/logs/stream
    ```

=== "Dart"

    ```dart
    TefIP.instance.log.stream().listen((log) {
      print('[${log.level.name}] ${log.message}');
    });
    ```

=== "JavaScript"

    ```js
    for await (const log of tefip.log.stream()) {
      console.log(`[${log.level}] ${log.message}`);
    }
    ```

=== "PHP"

    ```php
    <?php
    foreach ($tefip->log->stream() as $log) {
        echo "[{$log->level->value}] {$log->message}", PHP_EOL;
    }
    ```

=== "Ruby"

    ```ruby
    require 'net/http'

    uri = URI('http://localhost:9050/logs/stream')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')

    Net::HTTP.start(uri.hostname, uri.port) do |http|
      http.request(req) do |res|
        res.read_body do |chunk|
          puts chunk
        end
      end
    end
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.LogEntry;
    import br.com.tefip.sdk.LogStream;

    // bloqueia a thread enquanto o stream estiver aberto
    try (LogStream stream = tefip.log().stream()) {
      while (stream.hasNext()) {
        LogEntry log = stream.next();
        System.out.println("[" + log.getLevel() + "] " + log.getMessage());
      }
    }
    ```

=== "Kotlin"

    ```kotlin
    // bloqueia a thread enquanto o stream estiver aberto
    tefip.log().stream().use {
        for (log in it) {
            println("[${log.level}] ${log.message}")
        }
    }
    ```

=== "C#"

    ```csharp
    using System;

    // para encerrar, passe um cancellationToken a StreamAsync
    await foreach (var log in tefip.Log.StreamAsync())
    {
        Console.WriteLine($"[{log.Level}] {log.Message}");
    }
    ```

---

## GET /logs/viewer

Visualizador de logs no navegador. A página abre sem autenticação e pede o usuário e a senha da API para carregar os registros.

Vídeo: entrada com usuário e senha fictícios, registros chegando ao vivo, busca por `timeout` e detalhes de um registro.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/logs-visualizador.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>
