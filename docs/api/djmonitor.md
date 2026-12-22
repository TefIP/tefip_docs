# Integração com DJMonitor

## Configurações necessárias no DJMonitor

1. **Liberação de módulo**: Solicite ao setor financeiro a liberação do módulo TEF IP para o cliente em questão;
2. **Forma de aprovação**: Altere a forma de aprovação para TEF IP nas formas de pagamentos que serão utilizadas juntamente com o TEF IP conforme print abaixo:

!!! warning "Atenção"
    Para a forma de pagamento PIX, configure “tipo pagto: 17 - dinâmico” e preencha o campo “CNPJ da instituição do pagamento”.

![Configuração da forma de pagamento no DJMonitor](../assets/images/screenshot-djmonitor-forma-pagto.png){ style="width: 420px; display: block; margin: 0 auto;"}


## Configurações necessárias no DJPDV


**Endereço IP:** a única configuração necessária no PDV é o IP do TEF IP, na aba T.E.F do PDV, conforme print abaixo:
![Configuração da forma de endereço no DJPDV](../assets/images/screenshot-pdv-endereco.png){ style="width: 420px; display: block; margin: 0 auto;"}
