# SDK Dart

O [`dart_tefip`](https://pub.dev/packages/dart_tefip) é o SDK oficial para Dart e Flutter. Ele traz modelos tipados para as rotas do TEF IP e lança exceções próprias para erros da API. Código-fonte: [TefIP/dart_tefip](https://github.com/TefIP/dart_tefip).

---

## Instalação

Adicione ao seu `pubspec.yaml`:

```yaml
dependencies:
  dart_tefip: ^1.6.0
```

Depois execute:

```bash
dart pub get
# ou
flutter pub get
```

A versão 1.6.0, publicada no pub.dev, acompanha a API atual do TEF IP: fila de ordens (`card`), `callerName` em cobranças e estornos, exibição de imagem por URL ou base64 (`displayImage.postSource`), vales em `TefIPSalePaymentType`, origem das transações no histórico e a fonte de log `relay`.

!!! note "Versão 1.7.0 ainda não publicada"
    A versão 1.7.0 está no repositório, mas ainda não foi publicada no pub.dev. Ela acrescenta `outcomeUnknown` às exceções, confere valores e identificadores antes do envio (`ArgumentError`) e traz `TefIPMoney.toChargeAmount`. Os trechos desta página marcados com 1.7.0 só valem para essa versão.

---

## Configuração

Configure o endereço, o usuário e a senha na classe `TefIP`. As chamadas são feitas pela instância compartilhada `TefIP.instance`.

```dart
import 'package:dart_tefip/dart_tefip.dart';

TefIP.baseUrl = 'http://127.0.0.1:9050';
TefIP.username = 'admin';
TefIP.password = 'minha-senha';
```

Sem `TefIP.baseUrl`, o SDK usa `http://localhost:9050`.

!!! warning "TefIPClient não existe"
    Não existe nenhuma classe `TefIPClient` no SDK Dart. Use sempre `TefIP.instance`.

---

## Chamando endpoints

Todos os endpoints ficam disponíveis via `TefIP.instance.<grupo>.<método>(...)`:

```dart
final result = await TefIP.instance.transaction.post(
  transactionRequest: TransactionRequestModel(
    type: TefIPTransactionType.pix,
    amount: 50.00,
    referenceId: 'pedido-001',
  ),
);

print(result.nsu);
print(result.txid); // PIX
print(result.cAut); // crédito/débito
```

---

## Catálogo de métodos

| Grupo | Métodos disponíveis |
|-------|---------------------|
| `transaction` | `getAll()`, `get(referenceId:)`, `post(transactionRequest:, callerName:)` |
| `reversal` | `post(referenceId:, callerName:)` |
| `card` | `post(request:)`, `get(referenceId:)`, `delete(referenceId:)`, `complete(referenceId:)` |
| `status` | `get()` |
| `info` | `get()` |
| `restart` | `post()` |
| `sale` | `get()`, `post(request:)`, `patch(request:)`, `clear()` |
| `saleItem` | `post(item:)`, `patch(itemId:, item:)`, `delete(itemId:)`, `cancel(itemId:)`, `clear()` |
| `salePayment` | `post(payment:)`, `patch(paymentId:, payment:)`, `delete(paymentId:)`, `clear()` |
| `saleDiscount` | `post(discount:)`, `patch(discountId:, discount:)`, `delete(discountId:)`, `clear()` |
| `saleAddition` | `post(addition:)`, `patch(additionId:, addition:)`, `delete(additionId:)`, `clear()` |
| `saleFinalize` | `post()`, `post(params:)` |
| `saleCancel` | `post()`, `post(params:)` |
| `ask` | `post(questionRequest:)` |
| `askForm` | `post(form:)` |
| `askCancel` | `post()` |
| `displayImage` | `post(imageData:, showCloseButton:)`, `postSource(request:)` |
| `displayText` | `post(displayTextRequest:)` |
| `displayCarousel` | `post(displayCarouselRequest:)` |
| `displayClear` | `post()` |
| `displayPop` | `post()` |
| `printImage` | `post(imageData:)` |
| `printText` | `post(text:)` |
| `printXml` | `post(xml:)` |
| `printAcbr` | `post(content:)` |
| `log` | `getAll(level:, source:, dateFrom:, dateTo:, limit:, search:, includeDetails:)`, `stream()`, `downloadZip(level:, source:, dateFrom:, dateTo:, limit:)` |
| `notification` | `post(request:)` |

---

## Exemplos rápidos

### Identificação da integração

```dart
await TefIP.instance.transaction.post(
  transactionRequest: TransactionRequestModel(
    type: TefIPTransactionType.credit,
    amount: 50.00,
    referenceId: 'pedido-002',
  ),
  callerName: 'Caixa Loja 1', // enviado como X-Caller-Name
);
await TefIP.instance.reversal.post(referenceId: 'pedido-002', callerName: 'Caixa Loja 1');

final entry = await TefIP.instance.transaction.get(referenceId: 'pedido-002');
print(entry.chargeOrigin);         // TefIPTransactionOrigin.api
print(entry.chargeIdentification); // Caixa Loja 1
print(entry.cancelledAt);
```

`callerName` aceita de 1 a 64 caracteres entre letras sem acento, números, espaço, `.`, `-` e `_`. Na 1.6.0, um valor fora disso é enviado e o TEF IP responde `400` (`TefIPRequestException`); na 1.7.0, o SDK lança `ArgumentError` e nada é enviado. Veja [Identificação da origem](api/transaction.md#identificacao-da-origem).

### Fila de ordens

```dart
final order = await TefIP.instance.card.post(
  request: CardRequestModel.payment(
    referenceId: 'PDV-PAG-002',
    description: 'Pedido 42',
    payload: CardPaymentPayloadModel(
      amount: 150.00,
      type: TefIPCardPaymentType.credit, // omita para o operador escolher no terminal
      installments: 3,
      installmentType: TefIPInstallmentType.seller, // exige type
    ),
  ),
);

final current = await TefIP.instance.card.get(referenceId: 'PDV-PAG-002');
print(current.status);              // TefIPCardStatus.completed
print(current.result?.charge?.nsu);

await TefIP.instance.card.delete(referenceId: 'PDV-PAG-003');   // cancela uma ordem pendente
await TefIP.instance.card.complete(referenceId: 'PDV-PAG-004'); // conclui por fora do terminal
```

Outras fábricas de `CardRequestModel`: `reversalByCard`, `reversalByTransaction`, `printText`, `printImage`, `printXml`, `printAcbr`, `ask`, `askForm`, `notification`, `displayText` e `displayImage`. O SDK codifica o `referenceId` na URL. Com `installmentType` diferente de `single` e sem `type`, `CardRequestModel.payment` lança `ArgumentError`. Veja [Fila de Ordens](api/card.md).

### Venda

```dart
await TefIP.instance.sale.post(
  request: SaleStartRequestModel(
    customerName: 'João Silva',
    total: 99.90,
  ),
);

await TefIP.instance.saleItem.post(
  item: SaleItemModel(
    id: 'item-001',
    code: '123',
    description: 'Coca-Cola 2L',
    quantity: 1,
    unitPrice: 10.00,
    total: 10.00,
  ),
);
```

### Ask

```dart
final answer = await TefIP.instance.ask.post(
  questionRequest: AskSingleQuestionRequestModel(
    question: AskQuestionModel(type: TefIPQuestionType.cpfOrcnpj),
    parameters: AskParametersModel(),
  ),
);

print(answer.value);
```

### Display

```dart
await TefIP.instance.displayText.post(
  displayTextRequest: DisplayTextRequestModel(
    content: [
      {'line': {'content': 'Aguardando operador'}},
    ],
    backgroundColor: 'white',
    showCloseButton: false,
  ),
);

// imagem por URL ou base64; falha no download lança TefIPRequestException (502)
await TefIP.instance.displayImage.postSource(
  request: DisplayImageRequestModel(
    image: 'https://example.com/promocao.png',
    showCloseButton: false,
  ),
);
```

### Impressão

Envie duas linhas de texto ao terminal. Veja [Impressão](api/print.md) para imagem, DANFE e ACBr.

```dart
await TefIP.instance.printText.post(
  text: [
    {'line': {'content': 'Pedido 1001'}},
    {'line': {'content': 'Café: 2 unidades'}},
  ],
);
```

### Logs

```dart
final logs = await TefIP.instance.log.getAll(
  level: TefIPLogLevel.error,
  limit: 50,
);

TefIP.instance.log.stream().listen((log) {
  print('[${log.level.name}] ${log.message}');
});
```

### Notificações

```dart
await TefIP.instance.notification.post(
  request: NotificationRequestModel(
    title: 'Novo pagamento',
    message: 'Restaure o aplicativo para processar',
  ),
);
```

---

## Tempo limite

O SDK não tem timeout global: sem timeout na chamada, ela espera o tempo que o terminal levar.

Os métodos de `card`, `log`, `notification`, `printAcbr`, `sale`, `saleItem`, `salePayment`, `saleDiscount`, `saleAddition`, `saleFinalize` e `saleCancel` aceitam `timeout:` por chamada:

```dart
final coupon = await TefIP.instance.sale.get(timeout: const Duration(seconds: 10));
```

`transaction.post` e `reversal.post` não aceitam timeout: esperam o cliente no terminal. Os demais grupos (`transaction`, `ask`, `askForm`, `askCancel`, `status`, `info`, `restart`, `display*`, `printImage`, `printText`, `printXml`) também não aceitam.

---

## Tratamento de exceções

Os métodos do SDK lançam dois tipos de exceção:

```dart
try {
  final result = await TefIP.instance.transaction.post(
    transactionRequest: TransactionRequestModel(
      type: TefIPTransactionType.pix,
      amount: 50.00,
      referenceId: 'pedido-003',
    ),
  );
  print(result.nsu);
} on TefIPRequestException catch (e) {
  print(e.statusCode);
  print(e.message);
  print(e.rawBody);
} on TefIPUnexpectedException catch (e) {
  print(e.exception);
}
```

| Exceção | Quando ocorre | Campos |
|---------|---------------|--------|
| `TefIPRequestException` | Status de erro do TEF IP, ou terminal inacessível (`statusCode` `-1`) | `statusCode`, `message`, `rawBody`, `outcomeUnknown` (1.7.0) |
| `TefIPUnexpectedException` | Falha fora do fluxo HTTP, como resposta de sucesso ilegível ou tempo esgotado | `exception`, `outcomeUnknown` (1.7.0) |

Na 1.7.0, uma resposta de erro que não é JSON (como o `401` em texto puro) chega como `TefIPRequestException` com o status; na 1.6.0 chegava como `TefIPUnexpectedException`.

### Resultado desconhecido na versão publicada (1.6.0)

Guarde o `referenceId`, o valor e a modalidade antes de chamar `transaction.post`. Se houver falha de conexão, resposta ilegível, HTTP `408` ou erro `5xx`, mantenha o pedido pendente de conferência. A versão 1.6.0 ainda não expõe `outcomeUnknown`. Ela também retorna normalmente, com `nsu` nulo, quando a resposta de sucesso é um JSON sem os dados da transação, como `{}`: se `nsu` vier nulo, faça a mesma consulta antes de considerar a cobrança ou o estorno confirmados.

Execute esta consulta quando a cobrança ficar sem confirmação. Use a referência da cobrança original.

```dart
final transaction = await TefIP.instance.transaction.get(
  referenceId: 'PEDIDO-1001',
);
print(transaction.transactionStatus);
```

Confira o valor, a modalidade e o estado retornados. Uma consulta que falha ou responde `404` deixa a cobrança pendente de conferência no terminal ou na adquirente. Veja [Resultado desconhecido](sdks.md#resultado-desconhecido).

### Resultado desconhecido (1.7.0)

Em `transaction.post` e `reversal.post`, `outcomeUnknown` é `true` quando a cobrança ou o estorno podem ter acontecido: falha de conexão, HTTP `408` ou `5xx`, resposta ilegível. O único `503` tratado como resultado conhecido é o do próprio terminal ocupado, `{"code":503,"message":...}`.

Uma resposta de sucesso em JSON sem os dados da transação, como `{}`, não lança exceção: a chamada retorna com `nsu` nulo. Nesse caso, consulte a transação antes de considerar a cobrança ou o estorno confirmados.

```dart
const referenceId = 'PEDIDO-1001';

try {
  await TefIP.instance.transaction.post(
    transactionRequest: TransactionRequestModel(
      type: TefIPTransactionType.pix,
      amount: 10.50,
      referenceId: referenceId,
    ),
    callerName: 'Caixa 1',
  );
} on TefIPRequestException catch (e) {
  if (!e.outcomeUnknown) rethrow;
  final transaction = await TefIP.instance.transaction.get(referenceId: referenceId);
  print(transaction.transactionStatus);
} on TefIPUnexpectedException catch (e) {
  if (!e.outcomeUnknown) rethrow;
  final transaction = await TefIP.instance.transaction.get(referenceId: referenceId);
  print(transaction.transactionStatus);
}
```

Nunca repita uma cobrança ou um estorno automaticamente. Com resultado desconhecido, leia a transação com `transaction.get(referenceId:)` e confira valor e tipo; veja [SDKs](sdks.md).

---

## Valores e validações

Na 1.7.0, o SDK lança `ArgumentError` e não envia nada quando:

- o `amount` de `transaction.post` ou do `CardPaymentPayloadModel` de `CardRequestModel.payment` não é positivo ou tem mais de 2 casas decimais. O SDK nunca arredonda: envie o valor que o PDV já fechou;
- o `referenceId` de `transaction.get`, `transaction.post` ou `reversal.post` está vazio ou tem espaço, acento, `/`, `?`, `#` ou `%` (o terminal não decodifica esse caminho);
- o `itemId`, `paymentId`, `discountId` ou `additionId` das rotas de venda segue a mesma regra ou é `clear`;
- o `referenceId` de `card.get`, `card.delete` ou `card.complete` está vazio ou é `.` ou `..`;
- o `callerName` não tem de 1 a 64 caracteres entre letras sem acento, números, espaço, `.`, `_` e `-`.

`ArgumentError` é um `Error`, não uma `Exception`: `on TefIPRequestException` não o captura. Para conferir um valor antes de montar o pedido, use `TefIPMoney.toChargeAmount` (1.7.0), que aplica a mesma regra:

```dart
final amount = TefIPMoney.toChargeAmount(10.50, 'amount'); // 10.5
```

---

## Referência de enums

### `TefIPTransactionType`

| Valor | `tPag` | Descrição |
|-------|--------|-----------|
| `TefIPTransactionType.money` | `"01"` | Dinheiro |
| `TefIPTransactionType.credit` | `"03"` | Crédito |
| `TefIPTransactionType.debit` | `"04"` | Débito |
| `TefIPTransactionType.pix` | `"17"` | PIX |
| `TefIPTransactionType.voucherFood` | `"10"` | Vale alimentação |
| `TefIPTransactionType.voucherMeal` | `"11"` | Vale refeição |
| `TefIPTransactionType.voucherFuel` | `"13"` | Vale combustível |
| `TefIPTransactionType.unknown` | `"99"` | Desconhecido |

### `TefIPInstallmentType`

| Valor | Descrição |
|-------|-----------|
| `TefIPInstallmentType.single` | À vista |
| `TefIPInstallmentType.seller` | Parcelado pelo lojista |
| `TefIPInstallmentType.buyer` | Parcelado pelo comprador |

### `TefIPTransactionStatus`

| Valor | Descrição |
|-------|-----------|
| `TefIPTransactionStatus.pending` | Pendente |
| `TefIPTransactionStatus.paid` | Pago |
| `TefIPTransactionStatus.cancelled` | Cancelado |
| `TefIPTransactionStatus.unknown` | Desconhecido |

### `TefIPSalePaymentType`

| Valor | Descrição |
|-------|-----------|
| `TefIPSalePaymentType.money` | Dinheiro |
| `TefIPSalePaymentType.credit` | Crédito |
| `TefIPSalePaymentType.debit` | Débito |
| `TefIPSalePaymentType.gift` | Cartão-presente |
| `TefIPSalePaymentType.pix` | PIX |
| `TefIPSalePaymentType.veroWallet` | Carteira digital Vero |
| `TefIPSalePaymentType.voucherFood` | Vale alimentação (`"10"`) |
| `TefIPSalePaymentType.voucherMeal` | Vale refeição (`"11"`) |
| `TefIPSalePaymentType.voucherFuel` | Vale combustível (`"13"`) |
| `TefIPSalePaymentType.voucher` | Voucher |
| `TefIPSalePaymentType.adm` | Operação administrativa |
| `TefIPSalePaymentType.cancel` | Cancelamento de pagamento |
| `TefIPSalePaymentType.cancelDigitalWallet` | Cancelamento de carteira digital |
| `TefIPSalePaymentType.unknown` | Desconhecido |

### `TefIPTransactionOrigin`

| Valor | Descrição |
|-------|-----------|
| `TefIPTransactionOrigin.api` | Cobrança ou estorno pedido pela API (`/transaction`) |
| `TefIPTransactionOrigin.terminal` | Cobrança ou estorno feito pelo operador no terminal |

Usado em `TransactionModel.chargeOrigin` e `TransactionModel.reversalOrigin`; `null` em transações antigas e, em `reversalOrigin`, enquanto não houver estorno.

### `TefIPCardPaymentType`

| Valor | `tPag` | Descrição |
|-------|--------|-----------|
| `TefIPCardPaymentType.credit` | `"03"` | Crédito |
| `TefIPCardPaymentType.debit` | `"04"` | Débito |
| `TefIPCardPaymentType.voucherFood` | `"10"` | Vale alimentação |
| `TefIPCardPaymentType.voucherMeal` | `"11"` | Vale refeição |
| `TefIPCardPaymentType.voucherFuel` | `"13"` | Vale combustível |
| `TefIPCardPaymentType.pix` | `"17"` | PIX |

### `TefIPCardType`

`payment`, `reversal`, `printText`, `printImage`, `printXml`, `printAcbr`, `ask`, `askForm`, `notification`, `displayText`, `displayImage` e `unknown` (tipo que esta versão do SDK ainda não reconhece).

### `TefIPCardStatus`

| Valor | Descrição |
|-------|-----------|
| `TefIPCardStatus.pending` | Aguardando o operador |
| `TefIPCardStatus.executing` | Em execução |
| `TefIPCardStatus.completed` | Concluída |
| `TefIPCardStatus.reversed` | Pagamento concluído e depois estornado |
| `TefIPCardStatus.cancelled` | Cancelada |
| `TefIPCardStatus.unknown` | Status que esta versão do SDK ainda não reconhece |

### `TefIPCardAttemptOutcome`

| Valor | Descrição |
|-------|-----------|
| `TefIPCardAttemptOutcome.inFlight` | Execução em andamento |
| `TefIPCardAttemptOutcome.succeeded` | Execução concluída com sucesso |
| `TefIPCardAttemptOutcome.failed` | Execução falhou |
| `TefIPCardAttemptOutcome.interrupted` | Execução interrompida |
| `TefIPCardAttemptOutcome.unknown` | Resultado que esta versão do SDK ainda não reconhece |

### `TefIPLogSource`

| Valor | Descrição |
|-------|-----------|
| `TefIPLogSource.app` | Logs do aplicativo |
| `TefIPLogSource.router` | Navegação entre telas |
| `TefIPLogSource.http` | Requisições HTTP recebidas |
| `TefIPLogSource.relay` | Requisições recebidas pela comunicação remota (relay) |
| `TefIPLogSource.unknown` | Fonte que esta versão do SDK ainda não reconhece |

### `TefIPQuestionType`

| Valor | Descrição |
|-------|-----------|
| `TefIPQuestionType.list` | Lista de opções |
| `TefIPQuestionType.button` | Botões de opção |
| `TefIPQuestionType.text` | Texto livre |
| `TefIPQuestionType.phone` | Telefone |
| `TefIPQuestionType.number` | Somente números |
| `TefIPQuestionType.cpf` | CPF |
| `TefIPQuestionType.cnpj` | CNPJ |
| `TefIPQuestionType.cpfOrcnpj` | CPF ou CNPJ |
| `TefIPQuestionType.email` | E-mail |
| `TefIPQuestionType.cep` | CEP |
| `TefIPQuestionType.date` | Data |
| `TefIPQuestionType.time` | Hora |
| `TefIPQuestionType.money` | Valor monetário |
| `TefIPQuestionType.regex` | Regex personalizada |

### `TefIPCarouselTransition`

| Valor | Descrição |
|-------|-----------|
| `TefIPCarouselTransition.fade` | Dissolve entre imagens |
| `TefIPCarouselTransition.slide` | Desliza entre imagens |
| `TefIPCarouselTransition.none` | Troca instantânea |
