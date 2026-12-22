# Primeiros Passos

Instale e ative o TEF IP. Depois, faça a primeira requisição para confirmar que o servidor da API está respondendo.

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

### Instalação do emulador para testes

Para desenvolver e testar a integração sem um terminal de pagamento, instale a versão com emulador, para Windows ou Android, pelas instruções da página [Emulador](emulator.md#download). Em produção, instale no terminal Android compatível o aplicativo distribuído pelo seu adquirente.

## Ativando o terminal

Na primeira abertura, depois da apresentação do app, o TEF IP pede a ativação. Enquanto o terminal não estiver ativado, o servidor HTTP fica parado.

!!! note "Vídeos de demonstração"
    Os vídeos de ativação usam códigos e cadastros fictícios.

Vídeo: primeira abertura. As quatro telas de apresentação, até o botão **Ativar terminal**.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/tefip-zerado-primeira-abertura.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

1. No painel TEF IP, abra **Terminais** e selecione o terminal. Para cadastrar um, use **Novo terminal**.
2. No aplicativo, na tela **Ative seu terminal**, digite o código de 25 caracteres. No Android, você também pode tocar em **Ler QR Code** e apontar a câmera para o código exibido no painel.
3. Toque em **Ativar terminal**.

O link **Onde encontrar o código**, na tela de ativação, mostra como localizar o código e exibe um QR Code para abrir o painel.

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

Vídeo: parar e iniciar todos os servidores e reabrir a tela **Servidores** pelo menu, em **Configuração**.

<video controls preload="metadata" playsinline width="100%">
  <source src="../assets/videos/servidores-parar-iniciar-e-reabrir.mp4" type="video/mp4">
  Seu navegador não consegue reproduzir este vídeo.
</video>

A porta preferida é `9050`. Se ela estiver ocupada, o TEF IP usa outra porta livre: confira a porta real na tela **Servidores**. A porta preferida e o endereço de rede ficam em **Configurações**, tela **Rede**.

O servidor usa HTTP por padrão. Se ativar **Usar HTTPS** em **Configurações**, tela **Rede**, o endereço passa a começar com `https://`. Os exemplos usam `http://localhost:9050`: troque pelo endereço completo mostrado na tela **Servidores**, com protocolo e porta. O endereço `localhost` só serve quando o seu sistema roda na mesma máquina que o TEF IP. Uma falha ao carregar o certificado ou a chave impede a inicialização HTTPS.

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

1. [Primeira venda com cobrança](primeira-venda.md): venda no visor, cobrança e encerramento, do início ao fim.
2. [Comportamento](comportamento.md): como o servidor lida com operações simultâneas, app em segundo plano e autenticação.
3. [Transações](api/transaction.md): pagamentos e estornos.
4. [Vendas](api/sale.md): carrinho com itens e várias formas de pagamento.
5. [Fila de Ordens](api/card.md): cobranças, impressões e perguntas para o operador executar no terminal.
6. [Swagger UI](api/swagger.md): explore e teste os endpoints no próprio terminal.
