# SDK Java

O [`br.com.tefip:tefip-sdk`](https://central.sonatype.com/artifact/br.com.tefip/tefip-sdk) é o SDK oficial para Java e Kotlin. Roda no Java 8+ e no Android 8.0+ (API 26), não tem dependências e o cliente pode ser compartilhado entre threads. Código-fonte: [TefIP/java_tefip](https://github.com/TefIP/java_tefip).

---

## Instalação

=== "Maven"

    ```xml
    <dependency>
      <groupId>br.com.tefip</groupId>
      <artifactId>tefip-sdk</artifactId>
      <version>1.0.0</version>
    </dependency>
    ```

=== "Gradle (Kotlin DSL)"

    ```kotlin
    dependencies {
        implementation("br.com.tefip:tefip-sdk:1.0.0")
    }
    ```

=== "Gradle (Groovy DSL)"

    ```groovy
    dependencies {
        implementation 'br.com.tefip:tefip-sdk:1.0.0'
    }
    ```

---

## Configuração

```java
import br.com.tefip.sdk.TefIPClient;
import br.com.tefip.sdk.TerminalStatus;
import java.time.Duration;

TefIPClient tefip =
    TefIPClient.builder()
        .baseUrl("http://127.0.0.1:9050")
        .credentials("pdv", "senha-do-pdv")
        .timeout(Duration.ofSeconds(10))
        .build();

TerminalStatus status = tefip.status().get();
```

No Kotlin, use a mesma dependência Maven ou Gradle. Em Android, execute as chamadas do SDK fora da thread principal.

```kotlin
import br.com.tefip.sdk.TefIPClient
import java.time.Duration

fun main() {
    val tefip = TefIPClient.builder()
        .baseUrl("http://127.0.0.1:9050")
        .credentials("pdv", "senha-do-pdv")
        .timeout(Duration.ofSeconds(10))
        .build()

    println(tefip.status().get())
}
```

| Opção do builder | Padrão | Descrição |
|------------------|--------|-----------|
| `baseUrl` | `http://127.0.0.1:9050` | Endereço do terminal ou do relay |
| `credentials(username, password)` | - | Basic Auth (enviado só com os dois) |
| `timeout` | sem limite | Não vale para cobrança, estorno e perguntas |
| `header(name, value)` | - | Cabeçalho extra em todas as chamadas |
| `transport` | `HttpURLConnection`; cobrança, estorno e `PATCH` usam uma conexão própria do SDK | Como as requisições são enviadas |

As chamadas são síncronas. No Android ou em corrotinas, rode-as fora da thread principal (`withContext(Dispatchers.IO)`) e declare a permissão `INTERNET`. No Android 9 ou mais novo, um terminal acessado por `http` também exige uma configuração de segurança de rede que permita tráfego sem criptografia para o endereço dele. Valores em dinheiro são `BigDecimal` e campos opcionais da resposta vêm como `Optional`.

---

## Cobrança e estorno

Os exemplos a seguir usam o cliente da seção Configuração. No PDV, guarde o `referenceId`, o valor e a modalidade junto ao pedido antes de enviar a cobrança.

```java
import br.com.tefip.sdk.MoneyCallOptions;
import br.com.tefip.sdk.TefIPException;
import br.com.tefip.sdk.TransactionRecord;
import br.com.tefip.sdk.TransactionRequest;
import br.com.tefip.sdk.TransactionResponse;
import br.com.tefip.sdk.TransactionType;
import java.math.BigDecimal;

String referenceId = "PEDIDO-1001";
TransactionRequest request = TransactionRequest.builder(TransactionType.PIX, new BigDecimal("10.50"))
    .referenceId(referenceId)
    .build();

try {
    TransactionResponse payment = tefip.transaction().post(request, MoneyCallOptions.callerName("Caixa 1"));
    System.out.println(payment.getTxid().orElse(null));
} catch (TefIPException exception) {
    if (!exception.isOutcomeUnknown()) {
        throw exception;
    }
    TransactionRecord transaction = tefip.transaction().get(referenceId);
    System.out.println(transaction.getTransactionStatus());
}
```

Se a consulta retornar uma transação, confira o valor, a modalidade e o estado antes de atualizar o pedido. Se a consulta falhar ou retornar `404`, mantenha o pedido pendente de conferência no terminal ou na adquirente. Nunca reenvie a cobrança automaticamente. Veja [Resultado desconhecido](sdks.md#resultado-desconhecido).

Execute o estorno separadamente, quando solicitado para uma cobrança aprovada. Se o resultado do estorno ficar desconhecido, consulte a mesma referência e verifique se o estado confirma o cancelamento.

```java
tefip.reversal().post("PEDIDO-1001", MoneyCallOptions.callerName("Gerente"));
```

---

## Fila de ordens

Crie uma ordem e consulte-a pela mesma referência. A cobrança acontece quando o operador executa a ordem no terminal. Veja [Fila de Ordens](api/card.md).

```java
import br.com.tefip.sdk.Card;
import br.com.tefip.sdk.CardPayment;
import br.com.tefip.sdk.CardRequest;
import java.math.BigDecimal;

String orderId = "ORDEM-1001";
CardPayment payload = CardPayment.builder(new BigDecimal("15.00")).build();
tefip.card().post(CardRequest.payment(orderId, payload).withDescription("Mesa 12"));
Card order = tefip.card().get(orderId);
System.out.println(order.getStatus());
```

---

## Venda

Abra a venda, adicione um item, leia o resumo e finalize. A venda atualiza o visor. Para cobrar, use o recurso de transações. Veja [Venda](api/sale.md).

```java
import br.com.tefip.sdk.SaleClosingOptions;
import br.com.tefip.sdk.SaleCoupon;
import br.com.tefip.sdk.SaleData;
import br.com.tefip.sdk.SaleItem;
import java.math.BigDecimal;

tefip.sale().post(SaleData.builder().build());
tefip.saleItem().post(SaleItem.builder(
    "ITEM-1", "789", "Café", new BigDecimal("2"),
    new BigDecimal("7.50"), new BigDecimal("15.00")
).build());
SaleCoupon coupon = tefip.sale().get();
tefip.saleFinalize().post(SaleClosingOptions.builder().message("Obrigado!").build());
```

---

## Impressão

Envie duas linhas de texto ao terminal. Para formatos como imagem, DANFE e ACBr, veja [Impressão](api/print.md).

```java
import br.com.tefip.sdk.TextLine;
import java.util.Arrays;

tefip.printText().post(Arrays.asList(
    TextLine.text("Pedido 1001"),
    TextLine.text("Café: 2 unidades")
));
```

---

## Erros

Todas as exceções são não verificadas e estendem `TefIPException`, que tem `isOutcomeUnknown()`.

| Exceção | Quando | Métodos |
|---------|--------|---------|
| `TefIPValidationException` | Recusado pelo SDK, nada foi enviado | - |
| `TefIPRequestException` | Status de erro; ou `-1` para terminal inacessível, tempo esgotado ou conexão perdida. Um `-1` não garante que nada foi enviado: confira `isOutcomeUnknown()` | `getStatusCode()`, `getResponseBody()`, `isTerminalBusy()` |
| `TefIPUnexpectedResponseException` | Resposta que não pôde ser lida | - |

Para ver outros métodos, incluindo visor, perguntas e logs, consulte o [README do SDK](https://github.com/TefIP/java_tefip#readme).

O panorama geral e as regras comuns a todos os SDKs ficam em [SDKs](sdks.md).
