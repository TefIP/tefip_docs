# Versões

O TEF IP é distribuído em um build para cada adquirente e modelo de terminal. A lista completa está em [Adquirentes suportados](../index.md#adquirentes-suportados). Instale o build que corresponde ao terminal físico que você possui.

---

## Aplicativos exigidos por versão { #versoes-disponiveis }

A tabela lista os aplicativos do adquirente exigidos no terminal. Para as demais versões, confirme com o suporte.

| Adquirente ou versão | Terminal ou plataforma | Aplicativo exigido |
|------------|---------------|-----------------------|
| Stone | SmartPOS | App "Stone SDK" |
| Rede | SmartPOS | App "Pagamento Rede" |
| Getnet | SmartPOS | App "Global Payments" |
| Emulador | Windows ou Android | Nenhum |


## SDK Dart

A versão publicada no pub.dev do [`dart_tefip`](../sdk-dart.md) é a **1.6.0**. A **1.7.0**, ainda não publicada, acrescenta:

- `outcomeUnknown` em `TefIPRequestException` e `TefIPUnexpectedException`: `true` quando uma cobrança ou um estorno pode ter acontecido e não deve ser reenviado;
- `TefIPMoney.toChargeAmount`;
- validação antes do envio, com `ArgumentError`, de: valor de cobrança não positivo ou com mais de 2 casas decimais (`transaction.post` e `CardRequestModel.payment`); `referenceId` de `/transaction` vazio ou com espaços, acentos, `/`, `?`, `#` ou `%`; ids de entradas da venda inválidos, como `clear`; `referenceId` de ordem da fila vazio, `.` ou `..`; `callerName` fora de 1 a 64 caracteres de `A-Za-z0-9 ._-`.

Também corrige respostas de erro que não são JSON (como o `401` em texto puro), que agora lançam `TefIPRequestException` com o status em vez de `TefIPUnexpectedException`.

A versão 1.6.0 trouxe a [fila de ordens](../api/card.md) (`TefIP.instance.card`), `callerName` em `transaction.post` e `reversal.post` (cabeçalho `X-Caller-Name`), os campos de origem e cancelamento em `TransactionModel`, `displayImage.postSource` e os vales em `TefIPSalePaymentType`.

## Como Identificar a Versão

No app, abra o menu lateral e toque em **Sobre o app**: o item **Versão** mostra o modo, a versão e o build (por exemplo, `Release - 20.0.1 (24)`).

Pela API, `GET /info` devolve os campos `version`, `build` e `mode`. Veja [Status e Manutenção](../api/status.md).
