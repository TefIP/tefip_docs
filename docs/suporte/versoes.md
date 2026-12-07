# Versões

O TEF IP é distribuído em versões específicas para cada adquirente. Cada versão é otimizada para o hardware do adquirente correspondente. Escolher a versão correta é essencial para que a integração com o terminal funcione.

---

## Versões Disponíveis

| Adquirente | Hardware Alvo | Dependências Externas |
|------------|---------------|-----------------------|
| Stone | SmartPOS | App "Stone SDK" |
| Rede | SmartPOS | App "Pagamento Rede" |
| Getnet | SmartPOS | App "Global Payments" |
| Emulador | Windows / Android | Nenhuma (perfeito para testes) |


## SDK Dart

A versão atual do [`dart_tefip`](../sdk-dart.md) é a **1.6.0**. Ela acrescenta:

- a [fila de ordens](../api/card.md) (`TefIP.instance.card`), com as fábricas de `CardRequestModel` para pagamento, estorno, impressão, pergunta, notificação e exibição;
- `callerName` em `transaction.post` e `reversal.post`, enviado como o cabeçalho `X-Caller-Name`;
- os campos `cancelledAt`, `chargeOrigin`, `chargeIdentification`, `reversalOrigin` e `reversalIdentification` em `TransactionModel`, com o enum `TefIPTransactionOrigin`;
- `displayImage.postSource`, que exibe uma imagem por URL ou base64;
- os vales `voucherFood`, `voucherMeal` e `voucherFuel` em `TefIPSalePaymentType`;
- as fontes de log `relay` e `unknown` em `TefIPLogSource`.

Também corrige a leitura de logs com fonte `relay` (ou desconhecida) em `log.getAll` e `log.stream`, e a leitura do campo `type` das transações do histórico.

## Como Identificar a Versão

Ao abrir o aplicativo TEF IP, a versão e o adquirente configurado geralmente constam na tela "Sobre" ou no rodapé da tela inicial. Certifique-se de que o logotipo do adquirente no app corresponde ao terminal físico que você possui.
