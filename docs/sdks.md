# SDKs

Os SDKs do TEF IP são opcionais. A API continua sendo HTTP puro com Basic Auth, então qualquer linguagem pode integrar diretamente mesmo sem pacote dedicado.

---

## Panorama atual

| Linguagem | Pacote | Versão publicada | Guia | Código-fonte |
|-----------|--------|------------------|------|--------------|
| Dart / Flutter | [`dart_tefip`](https://pub.dev/packages/dart_tefip) (pub.dev) | 1.6.0 | [SDK Dart](sdk-dart.md) | [dart_tefip](https://github.com/TefIP/dart_tefip) |
| JavaScript / TypeScript | [`@tefip/sdk`](https://www.npmjs.com/package/@tefip/sdk) (npm) | 1.0.3 | [SDK JavaScript](sdk-js.md) | [js_tefip](https://github.com/TefIP/js_tefip) |
| PHP | [`tefip/sdk`](https://packagist.org/packages/tefip/sdk) (Packagist) | 1.0.0 | [SDK PHP](sdk-php.md) | [php_tefip](https://github.com/TefIP/php_tefip) |
| C# / .NET | [`TefIP.Sdk`](https://www.nuget.org/packages/TefIP.Sdk) (NuGet) | 1.0.0 | [SDK C#](sdk-csharp.md) | [cs_tefip](https://github.com/TefIP/cs_tefip) |
| Java / Kotlin | [`br.com.tefip:tefip-sdk`](https://central.sonatype.com/artifact/br.com.tefip/tefip-sdk) (Maven Central) | 1.0.0 | [SDK Java](sdk-java.md) | [java_tefip](https://github.com/TefIP/java_tefip) |

O código de todos os SDKs fica na organização [TefIP no GitHub](https://github.com/TefIP), sob licença MIT.

---

## O que os SDKs garantem

Os SDKs de JavaScript, PHP, C# e Java seguem as mesmas regras de segurança para dinheiro:

- Cobrança e estorno são enviados no máximo uma vez. O SDK nunca repete a chamada sozinho e não segue redirecionamento. Os SDKs PHP, C# e Java, e o JavaScript no Node.js, abrem uma conexão nova a cada chamada.
- Cobrança, estorno e perguntas esperam o tempo que o terminal levar. Eles ignoram o tempo limite geral do cliente; só vale um tempo limite passado na própria chamada, e desistir do seu lado não cancela nada no terminal.
- Resultado desconhecido é sinalizado. Quando a cobrança ou o estorno podem ter acontecido (conexão perdida depois do envio, tempo esgotado, resposta de sucesso ilegível, HTTP `408` ou `5xx`), a exceção traz o indicador de resultado desconhecido (`outcomeUnknown`, `OutcomeUnknown` ou `isOutcomeUnknown()`). O SDK PHP tem uma exceção a essa regra, descrita abaixo. O único `503` tratado como resultado conhecido é o do próprio terminal ocupado, `{"code":503,"message":...}`.
- Valores são conferidos antes do envio. Valor positivo em reais com no máximo 2 casas decimais; o SDK nunca arredonda.
- Senha fora das mensagens. A senha e o cabeçalho `Authorization` não aparecem em mensagens de erro. Nos SDKs PHP, C# e Java, também não aparecem ao imprimir o cliente (`var_dump`, `ToString()`, `toString()`).

O `dart_tefip` 1.6.0, publicado no pub.dev, não sinaliza resultado desconhecido nem confere valores antes do envio. A versão 1.7.0, ainda não publicada, passa a sinalizar o resultado desconhecido (`outcomeUnknown`) e a conferir valores e identificadores antes do envio; veja [Valores e validações](sdk-dart.md#valores-e-validacoes).

O `tefip/sdk` 1.0.0 (PHP) e o `dart_tefip` (1.6.0 e a 1.7.0 ainda não publicada) não sinalizam uma resposta de sucesso em JSON sem os dados da transação, como `{}`: a chamada retorna normalmente, com `nsu` nulo. Nesses SDKs, se `nsu` vier nulo, não considere a cobrança ou o estorno confirmados antes de consultar `GET /transaction/{referenceId}`.

## Resultado desconhecido

Guarde o `referenceId`, o valor e a modalidade junto ao pedido antes de enviar a cobrança. Se o resultado ficar desconhecido, consulte `GET /transaction/{referenceId}` e confira valor, modalidade e estado. Em um estorno, confira também se a transação já consta como cancelada.

Se a consulta falhar, responder `404` ou mostrar um estado inconclusivo, mantenha o pedido pendente e confirme no terminal ou na adquirente. O terminal grava a transação depois da resposta da adquirente. Nunca repita a cobrança ou o estorno automaticamente.

Use um `referenceId` novo para cada cobrança e guarde-o junto do pedido antes de cobrar. O terminal recusa com `403` um `referenceId` que já está gravado no histórico. Essa proteção não cobre uma cobrança que a adquirente aprovou e o terminal não conseguiu gravar: repetir a chamada nesse caso cobra o cliente de novo.

---

## Quando usar SDK

| Cenário | Recomendação |
|---------|--------------|
| App Flutter ou Dart | `dart_tefip` |
| PDV ou backend em Node.js, navegador ou TypeScript | `@tefip/sdk` |
| PDV ou backend em PHP | `tefip/sdk` |
| PDV em .NET (Windows Forms, WPF, ASP.NET) | `TefIP.Sdk` |
| PDV em Java, Kotlin ou Android | `br.com.tefip:tefip-sdk` |
| Outra linguagem, ou prova de conceito | HTTP direto (cURL ou o cliente HTTP da linguagem) |

Um sistema na nuvem não alcança o terminal na rede da loja. Nesse caso, ative a **Comunicação remota** no terminal e use o endereço do relay mostrado ali como URL base em qualquer SDK. Pelo relay, o download do zip de logs, o stream de logs e as ordens da fila cujo `referenceId` contém `/` não estão disponíveis.

A [referência da API](api/transaction.md) traz exemplos em cURL, Dart, JavaScript, PHP, Java, Kotlin e C#. Os de Dart, JavaScript, PHP, Java, Kotlin e C# usam os SDKs oficiais; o cURL chama a API direto por HTTP.
