# SDK PHP

O [`tefip/sdk`](https://packagist.org/packages/tefip/sdk) é o SDK oficial para PHP 8.3+. Usa as extensões `curl` (com libcurl 7.85.0 ou mais nova) e `json`. Código-fonte: [TefIP/php_tefip](https://github.com/TefIP/php_tefip).

---

## Instalação

```bash
composer require tefip/sdk
```

---

## Configuração

```php
<?php
use TefIP\TefIP;

require __DIR__ . '/vendor/autoload.php';

$tefip = new TefIP(
    baseUrl: 'http://127.0.0.1:9050',
    username: 'pdv',
    password: 'senha-do-pdv',
    timeout: 10,
);

$status = $tefip->status->get();
```

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `baseUrl` | `http://127.0.0.1:9050` | Endereço do terminal ou do relay |
| `username`, `password` | - | Basic Auth (enviado só com os dois) |
| `headers` | `[]` | Cabeçalhos extras em todas as chamadas |
| `timeout` | sem limite | Segundos; não vale para cobrança, estorno e perguntas |
| `transport` | `CurlTransport` | Como as requisições são enviadas |

`new \TefIP\Transport\CurlTransport(caFile: '/caminho/ca.pem')` confia numa autoridade certificadora própria num terminal HTTPS.

!!! warning "Limites de tempo do PHP"
    Uma cobrança espera o cliente no terminal, o que pode levar minutos. `max_execution_time`, o `request_terminate_timeout` do PHP-FPM e os tempos limite do nginx ou do Apache podem encerrar o script antes da resposta, e a cobrança pode ser aprovada mesmo assim. Aumente esses limites para o script de checkout ou rode a cobrança na CLI ou numa fila.

---

## Cobrança e estorno

Os exemplos a seguir usam o cliente da seção Configuração. No PDV, guarde o `referenceId`, o valor e a modalidade junto ao pedido antes de enviar a cobrança.

```php
use TefIP\Enum\TransactionType;
use TefIP\Exception\RequestException;
use TefIP\Exception\UnexpectedResponseException;
use TefIP\Model\Transaction\TransactionRequest;

$referenceId = 'PEDIDO-1001';

try {
    $payment = $tefip->transaction->post(
        new TransactionRequest(tPag: TransactionType::Pix, amount: 10.50, referenceId: $referenceId),
        callerName: 'Caixa 1',
    );
    echo $payment->txid;
} catch (RequestException|UnexpectedResponseException $exception) {
    if (!$exception->outcomeUnknown) {
        throw $exception;
    }
    $transaction = $tefip->transaction->get($referenceId);
    echo $transaction->transactionStatus->value;
}
```

!!! warning "Resposta sem a transação"
    A versão 1.0.0 retorna normalmente, com `nsu` nulo, quando a resposta de sucesso é um JSON sem os dados da transação, como `{}`. Se `$payment->nsu` vier nulo, não considere a cobrança ou o estorno confirmados antes de consultar `GET /transaction/{referenceId}`.

Se a consulta retornar uma transação, confira o valor, a modalidade e o estado antes de atualizar o pedido. Se a consulta falhar ou retornar `404`, mantenha o pedido pendente de conferência no terminal ou na adquirente. Nunca reenvie a cobrança automaticamente. Veja [Resultado desconhecido](sdks.md#resultado-desconhecido).

Execute o estorno separadamente, quando solicitado para uma cobrança aprovada. Se o resultado do estorno ficar desconhecido, consulte a mesma referência e verifique se o estado confirma o cancelamento.

```php
$tefip->reversal->post('PEDIDO-1001', callerName: 'Gerente');
```

---

## Fila de ordens

Crie uma ordem e consulte-a pela mesma referência. A cobrança acontece quando o operador executa a ordem no terminal. Veja [Fila de Ordens](api/card.md).

```php
use TefIP\Model\Card\CardRequest;

$orderId = 'ORDEM-1001';
$tefip->card->post(CardRequest::payment(referenceId: $orderId, amount: 15.00, description: 'Mesa 12'));
$order = $tefip->card->get($orderId);
echo $order->status->value;
```

---

## Venda

Abra a venda, adicione um item, leia o resumo e finalize. A venda atualiza o visor. Para cobrar, use o recurso de transações. Veja [Venda](api/sale.md).

```php
use TefIP\Model\Sale\SaleClosingOptions;
use TefIP\Model\Sale\SaleData;
use TefIP\Model\Sale\SaleItem;

$tefip->sale->post(new SaleData());
$tefip->saleItem->post(new SaleItem(
    id: 'ITEM-1', code: '789', description: 'Café', quantity: 2, unitPrice: 7.50, total: 15.00,
));
$coupon = $tefip->sale->get();
$tefip->saleFinalize->post(new SaleClosingOptions(message: 'Obrigado!'));
```

---

## Impressão

Envie duas linhas de texto ao terminal. Para formatos como imagem, DANFE e ACBr, veja [Impressão](api/print.md).

```php
$tefip->printText->post([
    ['line' => ['content' => 'Pedido 1001']],
    ['line' => ['content' => 'Café: 2 unidades']],
]);
```

---

## Erros

Todas as exceções implementam `TefIP\Exception\TefIPException`.

| Exceção | Quando | Campos |
|---------|--------|--------|
| `ValidationException` | Recusado pelo SDK, nada foi enviado | - |
| `RequestException` | Status de erro; ou `-1` para terminal inacessível, tempo esgotado ou conexão perdida. Um `-1` não garante que nada foi enviado: confira `outcomeUnknown` | `statusCode`, `rawBody`, `outcomeUnknown` |
| `UnexpectedResponseException` | Resposta que não pôde ser lida | `outcomeUnknown` |

Para ver outros métodos, incluindo visor, perguntas e logs, consulte o [README do SDK](https://github.com/TefIP/php_tefip#readme).

O panorama geral e as regras comuns a todos os SDKs ficam em [SDKs](sdks.md).
