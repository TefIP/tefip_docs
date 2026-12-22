<a name="readme-top"></a>

# TEF IP Docs

[![Documentação](https://img.shields.io/badge/docs-tefip.github.io%2Ftefip__docs-blue)](https://tefip.github.io/tefip_docs/)
[![MkDocs Material](https://img.shields.io/badge/MkDocs-Material-526CFE?logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)

Site de documentação pública da API do [TEF IP](https://github.com/TefIP), um app Flutter que roda um servidor HTTP embarcado para integrar terminais de pagamento (Stone, Rede, Cielo, Getnet, PagSeguro, Sicoob, Vero e SiTef) a sistemas de PDV/POS.

---

## Conteúdo da documentação

| Página | Descrição |
|--------|-----------|
| [Início](https://tefip.github.io/tefip_docs/) | Visão geral do TEF IP e como ele funciona |
| [Primeiros passos](https://tefip.github.io/tefip_docs/getting-started/) | Instalação, ativação e primeira requisição |
| [Primeira venda com cobrança](https://tefip.github.io/tefip_docs/primeira-venda/) | Venda no visor, cobrança e encerramento, do início ao fim |
| [Emulador](https://tefip.github.io/tefip_docs/emulator/) | Build com emulador para testes sem terminal físico |
| [Comportamento](https://tefip.github.io/tefip_docs/comportamento/) | Servidor ocupado, app em segundo plano, autenticação e comunicação remota |
| [API: Erros](https://tefip.github.io/tefip_docs/api/erros/) | Códigos HTTP e formato das respostas de erro |
| [API: Vendas](https://tefip.github.io/tefip_docs/api/sale/) | Mostrar a venda na tela do terminal (itens, descontos, acréscimos, pagamentos) |
| [API: Coleta de Dados](https://tefip.github.io/tefip_docs/api/ask/) | Exibir perguntas e formulários e coletar respostas no terminal |
| [API: Impressão](https://tefip.github.io/tefip_docs/api/print/) | Imprimir imagens, texto, DANFE (XML) e conteúdo ACBr |
| [API: Visor do Terminal](https://tefip.github.io/tefip_docs/api/display/) | Exibir imagens, texto e carrossel na tela do terminal |
| [API: Transações](https://tefip.github.io/tefip_docs/api/transaction/) | Processar pagamentos, consultar histórico e realizar estornos |
| [API: Fila de Ordens](https://tefip.github.io/tefip_docs/api/card/) | Enfileirar ordens de cobrança, estorno, impressão, pergunta e exibição para o operador |
| [API: Status](https://tefip.github.io/tefip_docs/api/status/) | Consultar status e informações do app e reiniciar o app |
| [API: Logs](https://tefip.github.io/tefip_docs/api/logs/) | Consultar, acompanhar e baixar os logs do terminal |
| [API: Notificações](https://tefip.github.io/tefip_docs/api/notification/) | Enviar notificações ao operador |
| [API: Swagger](https://tefip.github.io/tefip_docs/api/swagger/) | Documentação OpenAPI interativa disponível no próprio terminal |
| [Integração com DJMonitor](https://tefip.github.io/tefip_docs/api/djmonitor/) | Configuração do DJMonitor e do DJPDV |
| [Integração com Xpos](https://tefip.github.io/tefip_docs/api/xpos/) | Configuração do Xpos |
| [SDKs](https://tefip.github.io/tefip_docs/sdks/) | SDKs Dart, JavaScript, PHP, C# e Java |
| [Versões](https://tefip.github.io/tefip_docs/suporte/versoes/) | Builds por adquirente e versão do SDK Dart |
| [Resolução de problemas](https://tefip.github.io/tefip_docs/suporte/resolucao-de-problemas/) | Conectividade, mensagens de erro, logs e `/restart` |

Os exemplos de integração das páginas da API estão em **cURL, Dart, JavaScript, PHP, Java, Kotlin e C#**.

---

## Pré-requisitos

- Python 3.9+
- pip

---

## Instalação

```bash
pip install mkdocs-material
```

---

## Desenvolvimento local

```bash
mkdocs serve
# abre em http://127.0.0.1:8000
```

---

## Build

```bash
mkdocs build
# gera o site estático em site/
```

---

## Estrutura

```
mkdocs.yml                  configuração do MkDocs Material
docs/
  index.md                  página inicial
  getting-started.md        instalação, ativação e primeira requisição
  primeira-venda.md         roteiro da primeira venda com cobrança
  emulator.md               emulador para testes sem hardware
  comportamento.md          regras do servidor (ocupado, segundo plano, autenticação, relay)
  sdks.md                   visão geral dos SDKs
  sdk-dart.md · sdk-js.md · sdk-php.md · sdk-csharp.md · sdk-java.md
  assets/                   imagens, GIFs e diagramas
  api/
    erros.md                códigos HTTP e formato de erro
    ask.md                  POST /ask · /ask/form · /ask/cancel
    display.md              POST /display/image · text · carousel · clear · pop
    sale.md                 /sale · item · payment · discount · addition · finalize · cancel
    print.md                POST /print/image · text · xml · acbr
    status.md               GET /status · /info · POST /restart
    transaction.md          POST/GET /transaction · reversal
    card.md                 POST /card · GET/DELETE /card/{referenceId} · /complete
    logs.md                 GET /logs · /logs/stream · /logs/zip/download · /logs/viewer
    notification.md         POST /notification
    swagger.md              GET /docs · /openapi.bundle.yaml
    djmonitor.md            integração com DJMonitor/DJPDV
    xpos.md                 integração com Xpos
  suporte/
    versoes.md              builds e versão do SDK Dart
    resolucao-de-problemas.md
```

---

## Como contribuir

1. Clone o repositório e instale as dependências (`pip install mkdocs-material`).
2. Rode `mkdocs serve` para visualizar as mudanças em tempo real.
3. Edite ou crie arquivos em `docs/`. Veja `CLAUDE.md` para convenções de estilo e o template de tabs de integração.
4. Rode `mkdocs build` para verificar se o build passa sem erros antes de abrir um PR.

---

## Contato

* GitHub: [TEF IP](https://github.com/TefIP)
* Site: [https://www.djsystem.com.br](https://www.djsystem.com.br)

---

## Mantido por

<p align="center">
  <a href="https://www.djsystem.com.br/">
    <img src="https://avatars.githubusercontent.com/u/85188542?s=200&v=4" />
    <p align="center">Desenvolvido e mantido por DJSYSTEM.</p>
  </a>
</p>

<p align="right">(<a href="#readme-top">Voltar ao topo</a>)</p>
