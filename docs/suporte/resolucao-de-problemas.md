# Resolução de Problemas

Situações comuns na instalação e na operação do TEF IP.

---

## Checklist de Conectividade

Se o PDV não conseguir se comunicar com o TEF IP, verifique:

1.  **Rede:** o terminal de pagamento e o computador do PDV estão na mesma rede (Wi-Fi ou cabo)?
2.  **IP e porta:** o endereço configurado no PDV é o mesmo que aparece na tela **Servidores** do app? Se a porta `9050` estiver ocupada, o TEF IP usa outra porta livre.
3.  **Ativação:** o terminal está ativado? Sem ativação, o servidor fica parado.
4.  **Basic Auth:** o usuário e a senha configurados no seu sistema são os mesmos de **Configurações**, tela **API**?
5.  **Firewall:** no Windows, a porta usada pelo TEF IP está liberada para conexões de entrada?

---

## Mensagens de Erro

### Servidor ocupado (503)
Mensagem: `Aplicativo ocupado realizando outra operação, tente mais tarde!`

*   **Causa:** outra operação (pagamento, estorno, impressão ou gravação de configurações) está em andamento. A API responde `503`.
*   **Solução:** aguarde o término da operação atual; `GET /info` mostra `isBusy`. Veja [Servidor ocupado](../comportamento.md#servidor-ocupado).

### App em segundo plano (503)
Mensagem: `Aplicativo em segundo plano. Abra o app para concluir o pagamento.`

*   **Causa:** o app TEF IP estava minimizado e não voltou ao primeiro plano em 15 segundos. No estorno, a mensagem termina com "concluir o estorno".
*   **Solução:** abra o app TEF IP no terminal e reenvie. Veja [App em segundo plano](../comportamento.md#app-em-segundo-plano).

---

## Coletando evidências com logs

Quando o comportamento não estiver claro, use os endpoints de logs para capturar evidências antes de reiniciar o aplicativo:

1. `GET /logs` para consultar erros recentes com filtros por nível, origem e texto.
2. `GET /logs/stream` para acompanhar eventos em tempo real enquanto reproduz o problema.
3. `GET /logs/zip/download` para anexar os registros a um chamado de suporte.

Veja os exemplos completos em [Logs](../api/logs.md).

---

## Como usar o `/restart`

`POST /restart` reinicia o aplicativo TEF IP inteiro. Funciona só no Android; nas outras plataformas responde `403` com a mensagem "Reinicialização disponível apenas para dispositivos móveis". A rota responde mesmo com o terminal ocupado.

Use quando:

*   O terminal não responder a novos comandos mesmo estando ocioso.
*   Houver erros persistentes de comunicação com a adquirente.
*   Você alterar configurações de rede no app.

!!! warning "Cobrança em andamento"
    Não reinicie durante uma cobrança ou um estorno. Se reiniciar, consulte `GET /transaction/{referenceId}` antes de cobrar de novo.
