# Primeiros Passos

Este guia vai da instalação até a primeira resposta do terminal de pagamento: servidor rodando e respondendo às suas requisições.

## Pré-requisitos

- **Hardware:** terminal Android compatível (veja os [adquirentes suportados](index.md#adquirentes-suportados)) ou computador com Windows 10 ou superior
- **Rede local:** o PDV e o terminal devem estar na mesma rede (ou usar `localhost` quando o TEF IP rodar na mesma máquina)
- **Internet na ativação:** a ativação do terminal consulta o servidor TEF IP


### No Terminal Adquirente (SmartPOS)

1. **Conectividade:** o terminal deve estar na mesma rede Wi-Fi que o PDV.
2. **IP estático:** configure um IP fixo para o terminal no roteador para que o PDV não perca a conexão.
3. **Apps de apoio:** garanta que os apps do adquirente listados em [Versões](suporte/versoes.md#versoes-disponiveis) estejam instalados e atualizados.
4. **Permissões:** ao abrir o TEF IP pela primeira vez, aceite as permissões que o app pedir (por exemplo, notificações e câmera para ler o QR Code de ativação).

### No Windows (Emulador)

1. **Porta 9050:** libere a porta `9050` no Firewall do Windows para conexões de entrada.
2. **Basic Auth:** configure o usuário e a senha em **Configurações**, tela **API**.

---
## Instalação

### Terminais Android (Adquirentes)

A instalação em terminais físicos é feita pela loja ou canal de distribuição do seu adquirente, e o processo varia para cada um:

- **Stone:** distribuído pela Stone via portal de parceiros.
- **Getnet:** distribuído pela Getnet via canal de desenvolvedores.
- **Rede:** distribuído pela Rede via canal de parceiros.

Caso encontre alguma dificuldade, entre em contato com o nosso [suporte](https://wa.me/551533243333?text=Ol%C3%A1%2C+tenho+interesse+em+come%C3%A7ar+a+usar+o+TEF+IP+e+preciso+de+mais+informa%C3%A7%C3%B5es.).

### Windows (emulador, para desenvolvimento e testes)

1. Obtenha o instalador `TefIPSetup.exe` (veja a [página do Emulador](emulator.md#download)).
2. Execute o instalador e siga o assistente.
3. Ao final, marque a opção de abrir o TEF IP ou abra-o pelo menu Iniciar.

O TEF IP no Windows é um aplicativo comum: não é instalado como serviço e não inicia com o Windows. Deixe-o aberto enquanto usar a API.

!!! info "Build com emulador"
    O instalador Windows inclui o emulador de hardware, para desenvolvimento e testes sem terminal físico. Para uso em produção, utilize o app distribuído pelo seu adquirente no terminal Android correspondente.

### Emulador (APK Android, para desenvolvimento e testes)

O APK Android disponível na [página do Emulador](emulator.md#download) é o build com emulador de hardware, destinado a desenvolvimento e testes sem terminal físico.

!!! warning "Não usar em produção"
    Este APK não deve ser instalado em terminais físicos de produção. Para terminais físicos, obtenha o app pelo canal do seu adquirente, como descrito acima.

## Ativando o terminal

Na primeira abertura, depois da apresentação do app, o TEF IP pede a ativação. Enquanto o terminal não estiver ativado, o servidor HTTP fica parado.

!!! note "Vídeos de demonstração"
    Os vídeos de ativação usam códigos e cadastros fictícios.

Vídeo: primeira abertura. As quatro telas de apresentação, até o botão **Ativar terminal**.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/tefip-zerado-primeira-abertura.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

1. Na tela **Ative seu terminal**, digite o código do terminal (25 caracteres).
2. Ou, no Android, toque em **Ler QR Code** e aponte a câmera para o QR Code exibido no painel TEF IP.
3. Toque em **Ativar terminal**.

O código fica no painel TEF IP: em **Terminais**, abra o terminal ou cadastre um em **Novo terminal**. O link **Onde encontrar o código**, na tela de ativação, mostra esse caminho e um QR Code para abrir o painel.

Vídeo: no painel TEF IP, cadastro em **Novo terminal**, código de ativação com QR Code e detalhe do terminal.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/painel-cadastrar-e-abrir-terminal.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: na tela de ativação, o link **Onde encontrar o código** abre o passo a passo, o QR Code e o botão para abrir o painel.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/tefip-zerado-onde-encontrar-codigo-ativacao.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

Vídeo: digitação do código na tela de ativação e chegada à tela inicial.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/tefip-ativar-terminal-pelo-codigo-do-painel.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

## Iniciando o servidor

Depois da ativação, o servidor inicia automaticamente (opção padrão).

Para verificar os servidores ativos:

1. Abra o aplicativo TEF IP no terminal.
2. Toque no botão **Servidores** da tela inicial.
3. Se o botão não aparecer, abra o menu lateral, toque em **Configuração** e depois em **Servidores**.

Nessa tela aparecem os endereços e portas em uso, com os botões **Iniciar todos**, **Parar todos** e **Reiniciar todos**.

Vídeo: parar e iniciar os servidores. **Parar todos** e **Iniciar todos** alternam os endereços entre parado e ativo; depois, a tela **Servidores** é reaberta pelo menu, em **Configuração**.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/servidores-parar-iniciar-e-reabrir.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

A porta preferida é `9050`. Se ela estiver ocupada, o TEF IP usa outra porta livre: confira a porta real na tela **Servidores**. A porta preferida e o endereço de rede ficam em **Configurações**, tela **Rede**.

O servidor usa HTTP por padrão. Se ativar **Usar HTTPS** em **Configurações**, tela **Rede**, use `https://` nos exemplos. Uma falha ao carregar o certificado ou a chave impede a inicialização HTTPS.

![GIF do TEF IP entrando nos servidores ativos](assets/gif/emulador-terminal-entrar-servidores.gif){ style="display: block; margin: 0 auto;" }

## Verificando a conexão

!!! warning "Autenticação"
    `GET /status` exige credenciais válidas quando a autenticação local está configurada. Veja [Autenticação da API](comportamento.md#autenticacao-da-api).

Use o endpoint `GET /status` para confirmar que o servidor está respondendo:

=== "cURL"

    ```bash
    curl -u admin:1234 \
         http://localhost:9050/status
    ```

=== "Dart"

    ```dart
    import 'package:dart_tefip/dart_tefip.dart';

    TefIP.baseUrl = 'http://localhost:9050';
    TefIP.username = 'admin';
    TefIP.password = '1234';

    final status = await TefIP.instance.status.get();
    print(status);
    ```

=== "JavaScript"

    ```js
    import { TefIP } from '@tefip/sdk';

    const tefip = new TefIP({
      baseUrl: 'http://localhost:9050',
      username: 'admin',
      password: '1234',
    });

    const status = await tefip.status.get();
    console.log(status.uptimeSeconds);
    ```

=== "PHP"

    ```php
    <?php
    require __DIR__ . '/vendor/autoload.php';

    use TefIP\TefIP;

    $tefip = new TefIP(
        baseUrl: 'http://localhost:9050',
        username: 'admin',
        password: '1234',
    );

    $status = $tefip->status->get();
    echo $status->uptimeSeconds, PHP_EOL;
    ```

=== "Ruby"

    ```ruby
    require 'net/http'
    require 'json'

    uri = URI('http://localhost:9050/status')
    req = Net::HTTP::Get.new(uri)
    req.basic_auth('admin', '1234')
    res = Net::HTTP.start(uri.hostname, uri.port) { |h| h.request(req) }
    data = JSON.parse(res.body)
    puts data
    ```

=== "Java"

    ```java
    import br.com.tefip.sdk.TefIPClient;
    import br.com.tefip.sdk.TerminalStatus;

    TefIPClient tefip =
        TefIPClient.builder()
            .baseUrl("http://localhost:9050")
            .credentials("admin", "1234")
            .build();

    TerminalStatus status = tefip.status().get();
    System.out.println(status.getUptimeSeconds());
    ```

=== "Kotlin"

    ```kotlin
    import br.com.tefip.sdk.TefIPClient

    val tefip = TefIPClient.builder()
        .baseUrl("http://localhost:9050")
        .credentials("admin", "1234")
        .build()

    val status = tefip.status().get()
    println(status.uptimeSeconds)
    ```

=== "C#"

    ```csharp
    using System;
    using TefIP;

    var tefip = new TefIPClient("http://localhost:9050", "admin", "1234");

    var status = await tefip.Status.GetAsync();
    Console.WriteLine(status.UptimeSeconds);
    ```

**Resposta esperada:**

```json
{
  "status": "ok",
  "uptimeSeconds": 144,
  "startedAt": "2026-01-28T16:20:53.223883"
}
```

## Próximos passos

Com o servidor respondendo, siga para:

1. [Comportamento](comportamento.md): como o servidor lida com operações simultâneas, app em segundo plano e autenticação.
2. [Transações](api/transaction.md): pagamentos e estornos.
3. [Vendas](api/sale.md): carrinho com itens e várias formas de pagamento.
4. [Fila de Ordens](api/card.md): cobranças, impressões e perguntas para o operador executar no terminal.
5. [Swagger UI](api/swagger.md): explore e teste os endpoints no próprio terminal.
