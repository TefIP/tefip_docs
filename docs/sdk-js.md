# SDK JavaScript

O [`@tefip/sdk`](https://www.npmjs.com/package/@tefip/sdk) é o SDK oficial para JavaScript e TypeScript. Funciona no Node.js 18+ e no navegador, em ESM e CommonJS, com tipos TypeScript e sem dependências. Código-fonte: [TefIP/js_tefip](https://github.com/TefIP/js_tefip).

---

## Instalação

```bash
npm install @tefip/sdk
```

---

## Configuração

```ts
import { TefIP } from '@tefip/sdk';

const tefip = new TefIP({
  baseUrl: 'http://127.0.0.1:9050',
  username: 'pdv',
  password: 'senha-do-pdv',
  timeoutMs: 10000,
});

const status = await tefip.status.get();
```

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `baseUrl` | `http://localhost:9050` | Endereço do terminal ou do relay |
| `username`, `password` | - | Basic Auth (enviado só com os dois) |
| `headers` | - | Cabeçalhos extras em todas as chamadas |
| `timeoutMs` | sem limite | Tempo limite geral (não vale para cobrança, estorno e perguntas) |
| `transport` | padrão da plataforma | Como as requisições são enviadas |

No Node.js, para HTTPS com o certificado do terminal, use `nodeTransport({ ca })`. No navegador, uma página HTTPS não chama um terminal HTTP (conteúdo misto) e o Basic Auth entre origens é bloqueado; use o DJ Local Agent (`dj_local_agent`) ou o seu servidor.

---

## Cobrança e estorno

Os exemplos a seguir usam o cliente da seção Configuração. No PDV, guarde o `referenceId`, o valor e a modalidade junto ao pedido antes de enviar a cobrança.

```ts
import { TefIPRequestError, TefIPTransactionType, TefIPUnexpectedError } from '@tefip/sdk';

const referenceId = 'PEDIDO-1001';

try {
  const payment = await tefip.transaction.post(
    { referenceId, tPag: TefIPTransactionType.pix, amount: 10.50 },
    { callerName: 'Caixa 1' },
  );
  console.log(payment.txid);
} catch (error) {
  if (!(error instanceof TefIPRequestError || error instanceof TefIPUnexpectedError)
      || !error.outcomeUnknown) {
    throw error;
  }
  const transaction = await tefip.transaction.get(referenceId);
  console.log(transaction.transactionStatus);
}
```

Se a consulta retornar uma transação, confira o valor, a modalidade e o estado antes de atualizar o pedido. Se a consulta falhar ou retornar `404`, mantenha o pedido pendente de conferência no terminal ou na adquirente. Nunca reenvie a cobrança automaticamente. Veja [Resultado desconhecido](sdks.md#resultado-desconhecido).

Execute o estorno separadamente, quando solicitado para uma cobrança aprovada. Se o resultado do estorno ficar desconhecido, consulte a mesma referência e verifique se o estado confirma o cancelamento.

```ts
await tefip.reversal.post('PEDIDO-1001', { callerName: 'Gerente' });
```

---

## Fila de ordens

Crie uma ordem e consulte-a pela mesma referência. A cobrança acontece quando o operador executa a ordem no terminal. Veja [Fila de Ordens](api/card.md).

```ts
import { CardRequest } from '@tefip/sdk';

const orderId = 'ORDEM-1001';
await tefip.card.post(CardRequest.payment({
  referenceId: orderId,
  description: 'Mesa 12',
  payload: { amount: 15.00 },
}));
const order = await tefip.card.get(orderId);
console.log(order.status);
```

---

## Venda

Abra a venda, adicione um item, leia o resumo e finalize. A venda atualiza o visor. Para cobrar, use o recurso de transações. Veja [Venda](api/sale.md).

```ts
await tefip.sale.post({});
await tefip.saleItem.post({
  id: 'ITEM-1', code: '789', description: 'Café',
  quantity: 2, unitPrice: 7.50, total: 15.00,
});
const coupon = await tefip.sale.get();
await tefip.saleFinalize.post({ message: 'Obrigado!' });
```

---

## Impressão

Envie duas linhas de texto ao terminal. Para formatos como imagem, DANFE e ACBr, veja [Impressão](api/print.md).

```ts
await tefip.printText.post([
  { line: { content: 'Pedido 1001' } },
  { line: { content: 'Café: 2 unidades' } },
]);
```

---

## Erros

Todas as exceções estendem `TefIPError`. Teste a propriedade `outcomeUnknown`, não a classe.

| Classe | Quando | Campos úteis |
|--------|--------|--------------|
| `TefIPValidationError` | Recusado pelo SDK, nada foi enviado | `message` |
| `TefIPRequestError` | Status de erro; ou `-1` para terminal inacessível, tempo esgotado ou conexão perdida. Um `-1` não garante que nada foi enviado: confira `outcomeUnknown` | `statusCode`, `rawBody`, `outcomeUnknown` |
| `TefIPUnexpectedError` | Resposta de sucesso que não pôde ser lida | `cause`, `outcomeUnknown` |

Para ver outros métodos, incluindo visor, perguntas e logs, consulte o [README do SDK](https://github.com/TefIP/js_tefip#readme).

O panorama geral e as regras comuns a todos os SDKs ficam em [SDKs](sdks.md).
