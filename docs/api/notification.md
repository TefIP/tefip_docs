# Notificações

Endpoint para disparar uma notificação local no dispositivo que executa o TEF IP, por exemplo para chamar o operador de volta ao app.

!!! note "Vídeo de demonstração"
    O corpo da notificação é fictício. A gravação usa o recurso real da API, com o canal do sistema simulado para não exibir uma notificação no computador.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/notificacao-api.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

!!! tip "Comportamento no Android"
    No Android, o TEF IP acorda a tela antes de exibir a notificação.

!!! info "Servidor ocupado"
    Enquanto um pagamento, estorno ou impressão está em andamento, a rota responde `503`. Veja [Servidor ocupado](../comportamento.md#servidor-ocupado).

---

## POST /notification

Envia uma notificação local com título e mensagem.

**Corpo da requisição**

```json
{
  "title": "Novo pagamento",
  "message": "Restaure o aplicativo para processar"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `title` | string | Sim | Título da notificação |
| `message` | string | Sim | Corpo da notificação |

**Resposta 200**

```json
{
  "message": "Notificação enviada"
}
```

**Resposta 400** (JSON malformado)

```json
{
  "code": 400,
  "message": "Requisição inválida: <detalhe do erro>"
}
```

**Resposta 500** (`title` ou `message` ausente, corpo que não é um objeto JSON ou canal de notificações não inicializado)

```json
{
  "code": -1,
  "message": "Erro inesperado ocorreu!"
}
```

**Resposta 501**

Retornada pelas versões do terminal sem suporte a notificações locais (hoje, a versão Getnet).

```json
{
  "code": 501,
  "message": "Notificações não estão disponíveis neste build do TEF IP"
}
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/notification \
         -d '{"title":"Novo pagamento","message":"Restaure o aplicativo para processar"}'
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    await TefIP.instance.notification.post(
      request: NotificationRequestModel(
        title: 'Novo pagamento',
        message: 'Restaure o aplicativo para processar',
      ),
    );
    ```

=== "JavaScript"

    ```js
    const res = await fetch('http://localhost:9050/notification', {
      method: 'POST',
      headers: {
        'Authorization': 'Basic ' + btoa('admin:1234'),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        title: 'Novo pagamento',
        message: 'Restaure o aplicativo para processar',
      }),
    });
    const data = await res.json();
    ```

=== "PHP"

    ```php
    <?php
    $ch = curl_init('http://localhost:9050/notification');
    curl_setopt($ch, CURLOPT_USERPWD, 'admin:1234');
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
        'title' => 'Novo pagamento',
        'message' => 'Restaure o aplicativo para processar',
    ]));
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/notification')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = {
      title: 'Novo pagamento',
      message: 'Restaure o aplicativo para processar',
    }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```
