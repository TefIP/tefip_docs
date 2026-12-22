# Emulador

Use a versão do TEF IP com emulador para desenvolver e testar a integração sem um terminal de pagamento. O emulador simula o equipamento que processa os pagamentos.

!!! warning "Não usar em produção"
    O build com emulador é destinado a desenvolvimento e testes. Para uso em produção, utilize o app distribuído pelo seu adquirente no terminal Android correspondente (veja os [adquirentes suportados](index.md#adquirentes-suportados)).

Veja abaixo um pagamento sendo processado no emulador:

![GIF do terminal processando pagamento manual](assets/gif/emulador-terminal-pagamento-manual.gif){ style="display: block; margin: 0 auto;" }

---

## Download { #download }

| Plataforma | Arquivo | Observação |
|------------|---------|------------|
| Windows 10+ (64 bits) | `TefIPSetup.exe` | Instalador com assistente |
| Android (APK) | `TEF IP-emulador.apk` | Instalação manual; não disponível na Play Store |

!!! info "Onde baixar"
    Os arquivos são disponibilizados pelo canal TEF IP. Entre em contato com o suporte para obter o link da versão mais recente.

---

## Instalação no Windows

1. Execute o instalador `TefIPSetup.exe`.
2. Siga o assistente. O app é instalado em `C:\DJSYSTEM\TEF IP`, com atalho no menu Iniciar; o atalho na área de trabalho é opcional.
3. Na última tela, deixe marcada a opção de abrir o TEF IP, ou abra-o depois pelo menu Iniciar.

O TEF IP no Windows é um aplicativo comum: não é instalado como serviço e não inicia com o Windows. Deixe-o aberto enquanto usar a API.

![GIF de instalação no Windows](assets/gif/emulador-windows-instalacao.gif){ style="display: block; margin: 0 auto;" }

---

## Instalação do APK Android

1. No dispositivo Android, permita a instalação de apps de fontes desconhecidas (o nome da opção varia: "Fontes desconhecidas" ou "Instalar apps desconhecidos").
2. Transfira o arquivo `TEF IP-emulador.apk` para o dispositivo (via USB, e-mail ou link direto).
3. Toque no arquivo `.apk` para iniciar a instalação e confirme.
4. Abra o app **TEF IP** após a instalação.

!!! tip "Dispositivo de testes"
    Qualquer smartphone ou tablet Android com Android 8.0+ funciona para desenvolvimento. Não é necessário nenhum hardware de adquirente.

---

## Ativação

Ative o terminal no TEF IP antes de usar a API. No Windows, digite o código de ativação. No Android, você também pode ler o QR Code. O servidor fica parado até a ativação. Veja as instruções e os vídeos em [Ativando o terminal](getting-started.md#ativando-o-terminal).

---

## Resultado das transações

No emulador, cobranças e estornos não passam por adquirente: o resultado vem da configuração em **Configurações**, tela **Emulador**.

| Opção | Valores | Padrão |
|-------|---------|--------|
| **Resultado das transações** | Perguntar a cada transação, Aprovar sempre, Recusar sempre, Erro do SDK sempre | Perguntar a cada transação |
| **CNPJ da credenciadora** | CNPJ devolvido nas transações aprovadas | `05481336000137` |
| **Bandeira (tBand)** | Código da bandeira na NFC-e devolvido nas aprovações com cartão | `01` |
| **Atraso da aprovação** | Segundos de espera da opção "Aprovar em N s" | `30` |

### Perguntar a cada transação

A cada cobrança ou estorno, o app abre a tela **Simulador** com a operação (Pagamento ou Cancelamento), o valor, a modalidade, a forma de pagamento e a referência. Toque no botão flutuante e escolha o resultado:

- **Aprovar**: aprova na hora.
- **Recusar**: recusa a operação.
- **Erro do SDK**: simula uma falha do SDK da adquirente.
- **Aprovar em N s**: aprova depois do atraso configurado.

Voltar da tela cancela a operação. Se a tela não puder ser aberta, a operação também é cancelada.

### Testar uma resposta perdida

Use o simulador para conferir como o seu sistema reage quando a resposta da cobrança não chega:

1. Envie `POST /transaction` com um `referenceId` anotado no seu sistema e um tempo limite menor que o **Atraso da aprovação**.
2. No simulador, escolha **Aprovar em N s**.
3. Quando o seu cliente desistir, mantenha o pedido pendente. Desistir não cancela a operação no terminal.
4. Depois do atraso, consulte `GET /transaction/{referenceId}` e confira o valor, o tipo e `transactionStatus` igual a `paid`.
5. Confirme que o seu sistema conclui o pedido sem enviar outra cobrança.

### Aprovar, Recusar ou Erro do SDK sempre

Nos outros modos, o app responde sem abrir o simulador.

### Respostas de recusa

Em `POST /transaction` e `POST /transaction/{referenceId}/reversal`, toda recusa do emulador responde `403` com `{"message": "..."}`, como as recusas de adquirente. Nas ordens da [fila](api/card.md), a falha fica registrada na própria ordem.

| Resultado | Mensagem no pagamento | Mensagem no estorno |
|-----------|-----------------------|---------------------|
| Recusar | `Pagamento negado pelo simulador` | `Cancelamento negado pelo simulador` |
| Erro do SDK | `Erro no SDK da adquirente (simulado)` | `Erro no SDK da adquirente (simulado)` |
| Cancelar (voltar da tela) | `Operação cancelada pelo cliente` | `Operação cancelada pelo cliente` |

---

## Próximos passos

- [Primeiros Passos](getting-started.md): configure o servidor e faça a primeira requisição.
- [Referência da API: Transações](api/transaction.md): pagamentos e estornos.
- [Referência da API: Status](api/status.md): monitore e reinicie o servidor remotamente.

!!! tip "Validação rápida"
    Depois da instalação, valide o emulador com `GET /status` usando Basic Auth, no endereço mostrado na tela **Servidores**. No Windows, o endereço é `http://localhost:9050/status` quando a porta `9050` está livre. Para investigar o comportamento interno, consulte também [Logs](api/logs.md).
