# SDK C#

O [`TefIP.Sdk`](https://www.nuget.org/packages/TefIP.Sdk) é o SDK oficial para .NET. Traz builds `net8.0` e `netstandard2.0` e é testado no .NET 8 e no .NET Framework 4.8. Código-fonte: [TefIP/cs_tefip](https://github.com/TefIP/cs_tefip).

---

## Instalação

```bash
dotnet add package TefIP.Sdk
```

Em projetos .NET Framework 4.8, defina `<LangVersion>9.0</LangVersion>` ou superior no projeto. A versão padrão, C# 7.3, não compila os modelos criados com inicializador, como `new SaleClosingOptions { ... }`.

---

## Configuração

```csharp
using System;
using TefIP;

var tefip = new TefIPClient(
    baseUrl: "http://127.0.0.1:9050",
    username: "pdv",
    password: "senha-do-pdv",
    timeout: TimeSpan.FromSeconds(10));

var status = await tefip.Status.GetAsync();
```

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `baseUrl` | `http://127.0.0.1:9050` | Endereço do terminal ou do relay |
| `username`, `password` | - | Basic Auth (enviado só com os dois) |
| `timeout` | sem limite | Não vale para cobrança, estorno e perguntas |
| `headers` | - | Cabeçalhos extras em todas as chamadas |
| `transport` | `HttpTransport` | Como as requisições são enviadas |

Um único `TefIPClient` pode ser compartilhado pela aplicação inteira: cada chamada abre e fecha a própria conexão. `new HttpTransport(handler => ...)`, do namespace `TefIP.Transport`, configura o `HttpClientHandler`, por exemplo para confiar numa autoridade certificadora própria num terminal HTTPS.

---

## Cobrança e estorno

Os exemplos a seguir usam o cliente da seção Configuração. No PDV, guarde o `referenceId`, o valor e a modalidade junto ao pedido antes de enviar a cobrança.

```csharp
const string referenceId = "PEDIDO-1001";

try
{
    var payment = await tefip.Transaction.PostAsync(
        new TransactionRequest(TransactionType.Pix, 10.50m, referenceId),
        callerName: "Caixa 1");
    Console.WriteLine(payment.Txid);
}
catch (TefIPException exception) when (exception.OutcomeUnknown)
{
    var transaction = await tefip.Transaction.GetAsync(referenceId);
    Console.WriteLine(transaction.TransactionStatus);
}
```

Se a consulta retornar uma transação, confira o valor, a modalidade e o estado antes de atualizar o pedido. Se a consulta falhar ou retornar `404`, mantenha o pedido pendente de conferência no terminal ou na adquirente. Nunca reenvie a cobrança automaticamente. Veja [Resultado desconhecido](sdks.md#resultado-desconhecido).

Execute o estorno separadamente, quando solicitado para uma cobrança aprovada. Se o resultado do estorno ficar desconhecido, consulte a mesma referência e verifique se o estado confirma o cancelamento.

```csharp
await tefip.Reversal.PostAsync("PEDIDO-1001", callerName: "Gerente");
```

---

## Fila de ordens

Crie uma ordem e consulte-a pela mesma referência. A cobrança acontece quando o operador executa a ordem no terminal. Veja [Fila de Ordens](api/card.md).

```csharp
const string orderId = "ORDEM-1001";
await tefip.Card.PostAsync(CardRequest.Payment(orderId, 15.00m, description: "Mesa 12"));
var order = await tefip.Card.GetAsync(orderId);
Console.WriteLine(order.Status);
```

---

## Venda

Abra a venda, adicione um item, leia o resumo e finalize. A venda atualiza o visor. Para cobrar, use o recurso de transações. Veja [Venda](api/sale.md).

```csharp
await tefip.Sale.PostAsync(new SaleData());
await tefip.SaleItem.PostAsync(new SaleItem("ITEM-1", "789", "Café", 2m, 7.50m, 15.00m));
var coupon = await tefip.Sale.GetAsync();
await tefip.SaleFinalize.PostAsync(new SaleClosingOptions { Message = "Obrigado!" });
```

---

## Impressão

Envie duas linhas de texto ao terminal. Para formatos como imagem, DANFE e ACBr, veja [Impressão](api/print.md).

```csharp
await tefip.PrintText.PostAsync(new[]
{
    TextLine.Text("Pedido 1001"),
    TextLine.Text("Café: 2 unidades"),
});
```

---

## Erros

As exceções do SDK derivam de `TefIPException`, que tem `OutcomeUnknown`. Uma requisição nula lança `ArgumentNullException`, e um cancelamento antes do envio lança `OperationCanceledException`.

| Exceção | Quando | Propriedades |
|---------|--------|--------------|
| `TefIPValidationException` | Recusado pelo SDK, nada foi enviado | - |
| `TefIPRequestException` | Status de erro; ou `-1` para terminal inacessível, tempo esgotado ou conexão perdida. Um `-1` não garante que nada foi enviado: confira `OutcomeUnknown` | `StatusCode`, `ResponseBody`, `OutcomeUnknown` |
| `TefIPUnexpectedResponseException` | Resposta que não pôde ser lida | `OutcomeUnknown` |

Para ver outros métodos, incluindo visor, perguntas e logs, consulte o [README do SDK](https://github.com/TefIP/cs_tefip#readme).

O panorama geral e as regras comuns a todos os SDKs ficam em [SDKs](sdks.md).
