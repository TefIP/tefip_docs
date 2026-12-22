# Swagger / OpenAPI

Use o Swagger UI para consultar e testar as rotas da API no navegador. O próprio terminal disponibiliza a interface e o arquivo da especificação OpenAPI.

!!! info "Rotas públicas"
    `GET /docs` e `GET /openapi.bundle.yaml` não exigem autenticação e podem ser abertas no navegador. A página inicial (`GET /`) também é pública.

---

## GET /docs

Abre a interface Swagger UI no navegador, para explorar e testar os endpoints da API.

**Como acessar**

Abra o navegador e acesse `http://<ip-do-terminal>:9050/docs`, sem barra final. Com `/docs/`, a interface busca a especificação em `/docs/openapi.bundle.yaml`, caminho que exige autenticação.

![TODO: adicionar screenshot da Swagger UI do TEF IP](../assets/images/screenshot-swagger-ui.png)

---

## GET /openapi.bundle.yaml

Retorna a especificação OpenAPI completa em YAML (`Content-Type: application/yaml`). Ao final do arquivo, o TEF IP acrescenta em `servers` os endereços locais configurados neste terminal, cada um com o status `Online` (servidor no ar) ou `Offline`.

**Resposta 200**

```yaml
openapi: 3.0.0
info:
  version: "1.0.0"
  title: "TEF IP"
# ...
servers:
  - url: http://127.0.0.1:9050
    description: Online
  - url: https://127.0.0.1:9051
    description: Offline
```

Com a [comunicação remota](../comportamento.md#comunicacao-remota) ativa, `servers` traz também o endereço do relay, com o status `Online` ou `Offline`. O código do terminal não aparece no arquivo: o endereço usa a variável `{codigoTerminal}`, com o valor padrão `CODIGO_DO_TERMINAL`. Na Swagger UI, troque esse valor pelo código mostrado em **Configurações**, tela **Comunicação remota**.

```yaml
  - url: https://<relay>/t/{codigoTerminal}
    description: Relay (comunicação remota) - Online
    variables:
      codigoTerminal:
        default: CODIGO_DO_TERMINAL
        description: Código do terminal, em Configurações, Comunicação remota
```

O arquivo pode ser importado em ferramentas compatíveis com OpenAPI, como Postman e Insomnia.

### Como importar no Postman

1. Abra o Postman e clique em **Import**.
2. Selecione **Link** e cole `http://<ip-do-terminal>:9050/openapi.bundle.yaml`.
3. Clique em **Continue** e confirme a importação.

### Como importar no Insomnia

1. Abra o Insomnia, clique em **Create** e depois em **Import from URL**.
2. Cole `http://<ip-do-terminal>:9050/openapi.bundle.yaml`.
3. Confirme a importação.
