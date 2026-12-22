# TEF IP

O TEF IP liga o seu PDV ao terminal de pagamento por uma API HTTP local, a mesma para todos os adquirentes suportados.

## O que você pode fazer

| Para | Use | Detalhes |
|------|-----|----------|
| Cobrar no crédito, débito, PIX, dinheiro ou vale, à vista ou parcelado | `POST /transaction` | [Transações](api/transaction.md) |
| Consultar um pagamento pelo `referenceId` | `GET /transaction/{referenceId}` | [Transações](api/transaction.md) |
| Estornar um pagamento | `POST /transaction/{referenceId}/reversal` | [Transações](api/transaction.md) |
| Deixar ordens de cobrança, estorno, impressão ou pergunta para o operador executar no terminal | `/card` | [Fila de Ordens](api/card.md) |
| Mostrar ao cliente a venda sendo montada, com itens, descontos e pagamentos | `/sale` | [Vendas](api/sale.md) |
| Pedir CPF/CNPJ, e-mail, CEP, texto livre ou uma escolha ao operador | `POST /ask` | [Coleta de Dados](api/ask.md) |
| Exibir texto, imagem ou carrossel na tela do terminal | `/display` | [Visor do Terminal](api/display.md) |
| Imprimir comprovantes, imagens, layouts ACBr ou o DANFE da NFC-e | `/print` | [Impressão](api/print.md) |
| Acompanhar logs em tempo real e avisar o operador | `/logs`, `/notification` | [Logs](api/logs.md) |
| Verificar se o terminal está online e reiniciar o app | `/status`, `/restart` | [Status e Manutenção](api/status.md) |

Veja abaixo um pagamento sendo processado no emulador:

![GIF do terminal processando pagamento manual](assets/gif/emulador-terminal-pagamento-manual.gif){ style="display: block; margin: 0 auto;" }


---
## Como funciona

```mermaid
flowchart LR
    PDV["Seu sistema<br>(qualquer linguagem)"]
    tefip["TEF IP<br>IP Local"]
    HW["Adquirente"]

    PDV -- "HTTP + Basic Auth" --> tefip
    tefip -- "SDK do adquirente" --> HW
    HW -- "aprovação / erro" --> tefip
    tefip -- "JSON" --> PDV
```

Seu sistema faz chamadas HTTP para o TEF IP. O TEF IP se comunica com o hardware do adquirente e retorna o resultado em JSON, sem SDK de adquirente no seu lado.

!!! tip "Emulador"
    O build com emulador simula o hardware do adquirente, para desenvolver e testar a integração sem terminal físico.
    Veja [Emulador](emulator.md).


---

## Integração rápida

Qualquer cliente HTTP funciona. Exemplo de um PIX de R$ 50,00:

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/transaction \
         -d '{"tPag":"17","amount":50.00,"referenceId":"pedido-001"}'
    ```

=== "Dart"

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

=== "JavaScript"

    ```js
    import { TefIP, TefIPTransactionType } from '@tefip/sdk';

    const tefip = new TefIP({
      baseUrl: 'http://localhost:9050',
      username: 'admin',
      password: '1234',
    });

    const result = await tefip.transaction.post({
      tPag: TefIPTransactionType.pix,
      amount: 50.00,
      referenceId: 'pedido-001',
    });
    ```

=== "PHP"

    ```php
    <?php
    require __DIR__ . '/vendor/autoload.php';

    use TefIP\Enum\TransactionType;
    use TefIP\Model\Transaction\TransactionRequest;
    use TefIP\TefIP;

    $tefip = new TefIP(
        baseUrl: 'http://localhost:9050',
        username: 'admin',
        password: '1234',
    );

    $result = $tefip->transaction->post(new TransactionRequest(
        tPag: TransactionType::Pix,
        amount: 50.00,
        referenceId: 'pedido-001',
    ));
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/transaction')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = { 'tPag' => '17', amount: 50.00, referenceId: 'pedido-001' }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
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
    TransactionResponse result = tefip.transaction().post(request);
    ```

=== "Kotlin"

    ```kotlin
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
    val result = tefip.transaction().post(request)
    ```

=== "C#"

    ```csharp
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var result = await tefip.Transaction.PostAsync(
        new TransactionRequest(TransactionType.Pix, 50.00m, "pedido-001"));
    ```

---

## Adquirentes suportados

Cada build do TEF IP é compilado para um adquirente e um modelo de terminal. A API é a mesma em todos: seu PDV não muda ao trocar de adquirente ou de maquininha.

| Adquirente | Terminais |
|------------|-----------|
| Stone | SmartPOS Stone, L400 |
| Rede | SmartPOS Rede, L400, N960K |
| Cielo | SmartPOS Cielo |
| Getnet | SmartPOS Getnet |
| PagSeguro | SmartPOS PagSeguro |
| Sicoob | Tectoy (Sunmi), DX8000, X990 |
| Vero | SmartPOS Vero |
| SiTef (multiadquirente) | Gertec GPOS700, Gertec GPOS720, L400 |

Não encontrou seu terminal? Fale com o suporte: novos modelos entram como um novo build, sem mudança na API.

---

## SDKs disponíveis

| Linguagem | Pacote | Status |
|-----------|--------|--------|
| Dart / Flutter | [`dart_tefip`](https://pub.dev/packages/dart_tefip) | Disponível |
| JavaScript / TypeScript | [`@tefip/sdk`](https://www.npmjs.com/package/@tefip/sdk) | Disponível |
| PHP | [`tefip/sdk`](https://packagist.org/packages/tefip/sdk) | Disponível |
| C# / .NET | [`TefIP.Sdk`](https://www.nuget.org/packages/TefIP.Sdk) | Disponível |
| Java / Kotlin | [`br.com.tefip:tefip-sdk`](https://central.sonatype.com/artifact/br.com.tefip/tefip-sdk) | Disponível |
| Ruby | - | Sem pacote oficial no momento |

Veja [SDKs](sdks.md) para instalação e regras comuns a todos.

Qualquer cliente HTTP funciona diretamente; os SDKs são conveniência, não requisito.

---

## Próximos passos

O guia de [Primeiros Passos](getting-started.md) mostra como instalar e ativar o TEF IP, verificar a conexão e fazer a primeira requisição.
