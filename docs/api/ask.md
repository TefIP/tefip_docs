# Perguntas (Ask)

Endpoints para exibir perguntas na tela do terminal e coletar respostas: CPF, CNPJ, e-mail, texto livre, valores, datas e listas de opções.

!!! warning "Autenticação"
    Use as credenciais configuradas no TEF IP. Veja [Autenticação da API](../comportamento.md#autenticacao-da-api).

!!! info "Servidor ocupado"
    Enquanto um pagamento, estorno ou impressão está em andamento, as rotas `/ask` respondem `503`. Veja [Servidor ocupado](../comportamento.md#servidor-ocupado).

---

## Como funciona

A requisição HTTP fica aberta até o usuário confirmar ou cancelar no terminal, ou até o PDV enviar `POST /ask/cancel`. Use `/ask` para uma pergunta avulsa e `/ask/form` para exibir várias perguntas na mesma tela; no formulário, as respostas chegam todas juntas ao final.

!!! info "Timeout"
    Configure o timeout do cliente para pelo menos 60 segundos, pois a resposta depende da interação no terminal. Se outra tela substituir a pergunta (por exemplo, uma nova venda iniciada com `POST /sale`), a requisição não recebe resposta e só termina pelo timeout do cliente.

---

## POST /ask

Exibe uma única pergunta na tela do terminal e aguarda a resposta.

**Corpo da requisição**

```json
{
  "parameters": {
    "buttonText": "Confirmar",
    "showCancelButton": false,
    "buttonCancelText": "Cancelar",
    "showSuccessMessage": false,
    "successMessage": null,
    "successMessageInterval": 3000,
    "confirmAnswer": false
  },
  "question": {
    "id": 0,
    "question": "Informe seu CPF",
    "type": "CPF",
    "required": false,
    "defaultValue": null,
    "regex": null,
    "errorMessage": null,
    "options": null
  }
}
```

`parameters` e `question` são obrigatórios. Dentro deles, todos os campos são opcionais; `parameters` pode ser `{}`.

**Campos de `parameters`**

| Campo | Tipo | Padrão | Descrição |
|-------|------|--------|-----------|
| `buttonText` | string | `"Confirmar"` | Texto do botão de confirmação |
| `showCancelButton` | bool | `false` | Exibe o botão de cancelamento |
| `buttonCancelText` | string | `"Cancelar"` | Texto do botão de cancelamento |
| `showSuccessMessage` | bool | `false` | Exibe uma tela de sucesso após a confirmação |
| `successMessage` | string | `null` | Texto da tela de sucesso. Sem valor, exibe `Mensagem enviada com sucesso!` |
| `successMessageInterval` | int | `3000` | Duração (ms) da tela de sucesso. A resposta HTTP só sai depois dela |
| `confirmAnswer` | bool | `false` | Pede confirmação ao usuário antes de enviar a resposta |

**Campos de `question`**

| Campo | Tipo | Padrão | Descrição |
|-------|------|--------|-----------|
| `id` | int | `0` | Identificador da pergunta (usado na resposta de `/ask/form`) |
| `question` | string | `null` | Texto exibido. Sem valor, usa o texto padrão do tipo (ex.: `Informe o CPF`) |
| `type` | string | `"TEXT"` | Tipo de entrada (tabela abaixo) |
| `required` | bool | `false` | Impede enviar a resposta vazia |
| `defaultValue` | string | `null` | Valor pré-preenchido. Em `LIST` e `BUTTON` do formulário, o `id` da opção pré-selecionada |
| `regex` | string | `null` | Expressão regular que a resposta deve atender (sem diferenciar maiúsculas). Vale para todos os tipos de texto, não só `REGEX` |
| `errorMessage` | string | `null` | Mensagem exibida quando a resposta não passa na validação do tipo ou do `regex` |
| `options` | array | `null` | Opções de `LIST` e `BUTTON` |
| `minLength` | int | `0` | Aceito, mas não aplicado pelo terminal |
| `maxLength` | int | `255` | Aceito, mas não aplicado pelo terminal |
| `mask` | string | `null` | Aceito, mas não aplicado. A máscara vem do `type` |

**Tipos de entrada (`type`)**

| Valor | Formato e validação | Teclado virtual |
|-------|---------------------|-----------------|
| `"TEXT"` | Texto livre | Texto |
| `"NUMBER"` | Número com sinal opcional, milhar com `.` e decimais com `,` (ex.: `1.234,56`) | Numérico |
| `"PHONE"` | Máscara `(00) 00000-0000`, 10 ou 11 dígitos | Texto |
| `"CPF"` | Máscara `000.000.000-00`, dígitos verificadores conferidos | Numérico |
| `"CNPJ"` | Máscara `00.000.000/0000-00`, dígitos verificadores conferidos | CNPJ |
| `"CPFORCNPJ"` | Máscara de CPF ou CNPJ conforme a quantidade de dígitos (11 ou 14), dígitos verificadores conferidos | CNPJ |
| `"EMAIL"` | Endereço no formato `nome@dominio.tld` | Texto |
| `"CEP"` | Máscara `00000-000`, 8 dígitos (o endereço não é consultado) | Numérico |
| `"DATE"` | `DD/MM/AAAA`, data válida | Numérico |
| `"TIME"` | `HH:MM`, horário válido | Numérico |
| `"MONEY"` | Valor em reais com máscara `R$ 0,00` | Valor |
| `"REGEX"` | Texto livre validado pelo campo `regex` | Texto |
| `"LIST"` | Lista de opções (requer `options`) | - |
| `"BUTTON"` | Botões de opção (requer `options`) | - |

O teclado virtual do TEF IP só aparece em `/ask` e só quando a opção **Usar teclado do sistema para responder perguntas** está desligada (em **Configurações**, abra **Formulários**). Ela vem ligada por padrão; nesse caso, e em `/ask/form`, o terminal usa o teclado do sistema.

Os vídeos de cada tipo estão em [Vídeos por tipo de entrada](#videos-por-tipo-de-entrada). O de `BUTTON` está em [POST /ask/form](#post-askform).

**Formato de `options`**

```json
[
  { "id": 1, "name": "Sim" },
  { "id": 2, "name": "Não" }
]
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|:-----------:|-----------|
| `id` | int | Sim | Identificador da opção. É o que volta na resposta |
| `name` | string | Sim | Texto exibido na tela |
| `value` | string | Não | Aceito, mas não volta na resposta |

**Resposta 200**

```json
{
  "id": 0,
  "value": "123.456.789-09"
}
```

| Tipo da pergunta | `id` | `value` |
|------------------|------|---------|
| Tipos de texto (todos exceto `LIST` e `BUTTON`) | Sempre `0` | Texto digitado, com a máscara do tipo (ex.: `"123.456.789-09"`, `"R$ 10,00"`) |
| `LIST` e `BUTTON` | `id` da opção escolhida | `id` da opção escolhida, como string (ex.: `"2"`) |

**Resposta 400** (JSON malformado)

```json
{ "code": 400, "message": "Requisição inválida: <detalhe do erro>" }
```

**Resposta 499** (cancelada no terminal ou por `POST /ask/cancel`)

```json
{ "code": 499, "message": "Pergunta cancelada" }
```

**Resposta 500** (`type` desconhecido, `parameters` ou `question` ausente)

```json
{ "code": -1, "message": "Erro inesperado ocorreu!" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/ask \
         -d '{
           "parameters": { "buttonText": "Confirmar" },
           "question": { "type": "CPF", "question": "Informe seu CPF" }
         }'
    ```

=== "Dart"

    ```dart
    // pub.dev/packages/dart_tefip: configure uma vez; os demais exemplos desta página omitem esta etapa
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';
    final answer = await TefIP.instance.ask.post(
      questionRequest: AskSingleQuestionRequestModel(
        parameters: AskParametersModel(buttonText: 'Confirmar'),
        question: AskQuestionModel(
          question: 'Informe seu CPF',
          type: TefIPQuestionType.cpf,
        ),
      ),
    );
    print(answer.value);
    ```

=== "JavaScript"

    ```js
    // @tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import { TefIP } from '@tefip/sdk';

    const tefip = new TefIP({
      baseUrl: 'http://localhost:9050',
      username: 'admin',
      password: '1234',
    });

    const answer = await tefip.ask.post({
      parameters: { buttonText: 'Confirmar' },
      question: { type: 'CPF', question: 'Informe seu CPF' },
    });
    console.log(answer.value);
    ```

=== "PHP"

    ```php
    <?php
    // tefip/sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    require __DIR__ . '/vendor/autoload.php';

    use TefIP\Enum\QuestionType;
    use TefIP\Model\Ask\AskParameters;
    use TefIP\Model\Ask\AskQuestion;
    use TefIP\Model\Ask\AskRequest;
    use TefIP\TefIP;

    $tefip = new TefIP(
        baseUrl: 'http://localhost:9050',
        username: 'admin',
        password: '1234',
    );

    $answer = $tefip->ask->post(new AskRequest(
        parameters: new AskParameters(buttonText: 'Confirmar'),
        question: new AskQuestion(question: 'Informe seu CPF', type: QuestionType::Cpf),
    ));
    echo $answer->value, PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/ask')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = {
      parameters: { buttonText: 'Confirmar' },
      question: { type: 'CPF', question: 'Informe seu CPF' },
    }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.Answer;
    import br.com.tefip.sdk.AskParameters;
    import br.com.tefip.sdk.AskQuestion;
    import br.com.tefip.sdk.AskRequest;
    import br.com.tefip.sdk.QuestionType;
    import br.com.tefip.sdk.TefIPClient;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    AskQuestion question =
        AskQuestion.builder().question("Informe seu CPF").type(QuestionType.CPF).build();
    AskParameters parameters = AskParameters.builder().buttonText("Confirmar").build();
    Answer answer = tefip.ask().post(AskRequest.of(question, parameters));
    System.out.println(answer.getValue());
    ```

=== "Kotlin"

    ```kotlin
    // tefip-sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    import br.com.tefip.sdk.AskParameters
    import br.com.tefip.sdk.AskQuestion
    import br.com.tefip.sdk.AskRequest
    import br.com.tefip.sdk.QuestionType
    import br.com.tefip.sdk.TefIPClient

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val question = AskQuestion.builder().question("Informe seu CPF").type(QuestionType.CPF).build()
    val parameters = AskParameters.builder().buttonText("Confirmar").build()
    val answer = tefip.ask().post(AskRequest.of(question, parameters))
    println(answer.value)
    ```

=== "C#"

    ```csharp
    // TefIP.Sdk: configure uma vez; os demais exemplos desta página omitem esta etapa
    using System;
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var answer = await tefip.Ask.PostAsync(new AskRequest(
        new AskQuestion { Question = "Informe seu CPF", Type = QuestionType.Cpf },
        new AskParameters { ButtonText = "Confirmar" }));
    Console.WriteLine(answer.Value);
    ```

### Vídeos por tipo de entrada

As gravações usam dados fictícios. Os campos digitados usam o teclado na tela do TEF IP, que exige a opção **Usar teclado do sistema para responder perguntas** desligada.

??? example "Vídeo: TEXT"

    O operador digita o primeiro nome e o PDV recebe o texto.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-texto.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: NUMBER"

    Quantidade de pessoas, com teclado numérico.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-numero.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: PHONE"

    Telefone com máscara; a resposta é `(11) 98765-4321`.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-telefone.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: CPF"

    CPF com máscara e validação; a resposta volta com a pontuação.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-cpf.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: CNPJ"

    Desliga **Usar teclado do sistema para responder perguntas** em **Configurações**, tela **Formulários**, salva e informa um CNPJ no teclado na tela.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-cnpj-teclado-na-tela.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: CPFORCNPJ"

    O operador informa um CPF no campo que aceita CPF ou CNPJ.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-cpf-ou-cnpj.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: EMAIL"

    E-mail para envio da nota; a resposta é `ana@mail.com`.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-email.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: CEP"

    CEP com máscara; a resposta é `01310-100`.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-cep.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: DATE"

    Data de entrega; a resposta é `25/12/2026`.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-data.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: TIME"

    Horário de recebimento; a resposta é `14:25`.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-horario.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: MONEY"

    Valor adicional; a resposta é `R$ 25,50`.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-valor-monetario.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: REGEX"

    Código de retirada de 6 dígitos. A tela mostra o `errorMessage` enquanto a entrada não atende ao `regex`; a resposta é `019042`.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-regex.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>

??? example "Vídeo: LIST"

    Escolha da forma de recebimento em uma lista. A gravação não mostra a resposta HTTP.

    <video controls preload="metadata" playsinline width="100%">
      <source src="../../assets/videos/perguntas-lista.mp4" type="video/mp4">
      Seu navegador não consegue reproduzir este vídeo.
    </video>


---

## POST /ask/form

Exibe todas as perguntas em uma única tela (título `Preencha o formulário`). O usuário preenche os campos e confirma uma vez; cada campo é validado como em `/ask`.

!!! tip "IDs automáticos"
    Se todas as perguntas tiverem `id` igual a `0` (ou omitido), o TEF IP numera as perguntas na ordem de envio (0, 1, 2...). Para usar IDs próprios, cada pergunta precisa de um `id` único; IDs repetidos retornam `400`.

Vídeo: formulário completo. A tela reúne lista, botões, CPF, e-mail e valor. O operador responde a lista e os botões, finaliza e vê a mensagem de sucesso. O corpo da resposta fica fora do quadro.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/perguntas-visao-geral.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: opções em botões. Uma pergunta `BUTTON` oferece seis formas de recebimento. O operador escolhe uma e finaliza. O corpo da resposta fica fora do quadro.

<video controls preload="metadata" playsinline width="100%">
  <source src="../../assets/videos/perguntas-botoes.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

**Corpo da requisição**

```json
{
  "parameters": {
    "buttonText": "Próximo",
    "showCancelButton": true,
    "buttonCancelText": "Cancelar"
  },
  "questions": [
    {
      "id": 1,
      "question": "Nome completo",
      "type": "TEXT",
      "required": true
    },
    {
      "id": 2,
      "question": "CPF",
      "type": "CPF",
      "required": true
    },
    {
      "id": 3,
      "question": "Como prefere pagar?",
      "type": "LIST",
      "options": [
        { "id": 1, "name": "Crédito" },
        { "id": 2, "name": "Débito" },
        { "id": 3, "name": "PIX" }
      ]
    }
  ]
}
```

`parameters` tem os mesmos campos de `/ask`. Cada item de `questions` segue o formato de `question` em `/ask`.

**Resposta 200**

Array com uma resposta por pergunta, na ordem de envio. `id` é o `id` da pergunta. Em `LIST` e `BUTTON`, `value` é o `id` da opção escolhida, como string (vazio se nenhuma foi escolhida); nos demais tipos, o texto digitado com a máscara do tipo.

```json
[
  { "id": 1, "value": "João Silva" },
  { "id": 2, "value": "123.456.789-09" },
  { "id": 3, "value": "3" }
]
```

**Resposta 400**

```json
{ "code": 400, "message": "Nenhuma pergunta recebida" }
```
```json
{ "code": 400, "message": "Existem perguntas com IDs duplicados no formulário" }
```

JSON malformado também retorna `400`, com `"message": "Requisição inválida: <detalhe do erro>"`.

**Resposta 499** (cancelado no terminal ou por `POST /ask/cancel`)

```json
{ "code": 499, "message": "Pergunta cancelada" }
```

**Resposta 500** (`type` desconhecido, `parameters` ou `questions` ausente, opção sem `id` ou `name`)

```json
{ "code": -1, "message": "Erro inesperado ocorreu!" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -H "Content-Type: application/json" \
         -X POST http://localhost:9050/ask/form \
         -d '{
           "parameters": { "buttonText": "Próximo" },
           "questions": [
             { "id": 1, "question": "Nome", "type": "TEXT" },
             { "id": 2, "question": "CPF",  "type": "CPF"  }
           ]
         }'
    ```

=== "Dart"

    ```dart
    final answers = await TefIP.instance.askForm.post(
      form: AskFormRequestModel(
        parameters: AskParametersModel(buttonText: 'Próximo'),
        questions: [
          AskQuestionModel(id: 1, question: 'Nome', type: TefIPQuestionType.text),
          AskQuestionModel(id: 2, question: 'CPF',  type: TefIPQuestionType.cpf),
        ],
      ),
    );
    for (final a in answers) {
      print('${a.id}: ${a.value}');
    }
    ```

=== "JavaScript"

    ```js
    const answers = await tefip.askForm.post({
      parameters: { buttonText: 'Próximo' },
      questions: [
        { id: 1, question: 'Nome', type: 'TEXT' },
        { id: 2, question: 'CPF', type: 'CPF' },
      ],
    });
    for (const answer of answers) {
      console.log(`${answer.id}: ${answer.value}`);
    }
    ```

=== "PHP"

    ```php
    <?php
    use TefIP\Enum\QuestionType;
    use TefIP\Model\Ask\AskFormRequest;
    use TefIP\Model\Ask\AskParameters;
    use TefIP\Model\Ask\AskQuestion;

    $answers = $tefip->askForm->post(new AskFormRequest(
        parameters: new AskParameters(buttonText: 'Próximo'),
        questions: [
            new AskQuestion(id: 1, question: 'Nome', type: QuestionType::Text),
            new AskQuestion(id: 2, question: 'CPF', type: QuestionType::Cpf),
        ],
    ));
    foreach ($answers as $answer) {
        echo "{$answer->id}: {$answer->value}", PHP_EOL;
    }
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/ask/form')
    req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
    req.basic_auth('admin', '1234')
    req.body = {
      parameters: { buttonText: 'Próximo' },
      questions: [
        { id: 1, question: 'Nome', type: 'TEXT' },
        { id: 2, question: 'CPF',  type: 'CPF'  },
      ],
    }.to_json
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.Answer;
    import br.com.tefip.sdk.AskFormRequest;
    import br.com.tefip.sdk.AskParameters;
    import br.com.tefip.sdk.AskQuestion;
    import br.com.tefip.sdk.QuestionType;
    import java.util.Arrays;

    AskFormRequest form =
        AskFormRequest.of(
            Arrays.asList(
                AskQuestion.builder().id(1).question("Nome").type(QuestionType.TEXT).build(),
                AskQuestion.builder().id(2).question("CPF").type(QuestionType.CPF).build()),
            AskParameters.builder().buttonText("Próximo").build());
    for (Answer answer : tefip.askForm().post(form)) {
      System.out.println(answer.getId() + ": " + answer.getValue());
    }
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.AskFormRequest
    import br.com.tefip.sdk.AskParameters
    import br.com.tefip.sdk.AskQuestion
    import br.com.tefip.sdk.QuestionType

    val form = AskFormRequest.of(
        listOf(
            AskQuestion.builder().id(1).question("Nome").type(QuestionType.TEXT).build(),
            AskQuestion.builder().id(2).question("CPF").type(QuestionType.CPF).build(),
        ),
        AskParameters.builder().buttonText("Próximo").build(),
    )
    for (answer in tefip.askForm().post(form)) {
        println("${answer.id}: ${answer.value}")
    }
    ```

=== "C#"

    ```csharp
    using System;
    using TefIP;

    var answers = await tefip.AskForm.PostAsync(new AskFormRequest(
        new[]
        {
            new AskQuestion { Id = 1, Question = "Nome", Type = QuestionType.Text },
            new AskQuestion { Id = 2, Question = "CPF", Type = QuestionType.Cpf },
        },
        new AskParameters { ButtonText = "Próximo" }));
    foreach (var answer in answers)
    {
        Console.WriteLine($"{answer.Id}: {answer.Value}");
    }
    ```

---

## POST /ask/cancel

Cancela a pergunta ou o formulário em exibição. A requisição pendente em `/ask` ou `/ask/form` recebe `499`.

Não há corpo na requisição.

**Resposta 200**

```json
{
  "message": "Pergunta cancelada com sucesso"
}
```

**Resposta 404** (nenhuma pergunta em exibição)

```json
{ "code": 404, "message": "Pergunta não encontrada" }
```

### Exemplos de integração

=== "cURL"

    ```bash
    curl -u admin:1234 \
         -X POST http://localhost:9050/ask/cancel
    ```

=== "Dart"

    ```dart
    await TefIP.instance.askCancel.post();
    ```

=== "JavaScript"

    ```js
    await tefip.askCancel.post();
    ```

=== "PHP"

    ```php
    <?php
    $tefip->askCancel->post();
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/ask/cancel')
    req = Net::HTTP::Post.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    ```

=== "Java"

    ```java
    tefip.askCancel().post();
    ```

=== "Kotlin"

    ```kotlin
    tefip.askCancel().post()
    ```

=== "C#"

    ```csharp
    await tefip.AskCancel.PostAsync();
    ```
