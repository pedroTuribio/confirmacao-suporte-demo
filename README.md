# Confirmação automática de pedido de suporte (demonstração)

Protótipo e MVP de demonstração da história mínima (HU1) da Atividade Chefão da disciplina
**Unidade Extensionista em Soluções para Internet**.

## História mínima

> Como pessoa usuária que envia um pedido de suporte técnico, quero receber, na mesma conversa,
> uma mensagem automática confirmando que o pedido foi recebido e informando um número de
> protocolo, para saber que o pedido chegou sem precisar perguntar.

## Critérios de aceitação

- **CA1.1:** ao enviar o pedido, a pessoa recebe na mesma conversa, antes de qualquer atendente,
  a mensagem "Pedido recebido".
- **CA1.2:** a mensagem traz um número de protocolo, diferente a cada pedido.
- **CA1.3 (acessibilidade):** a confirmação é só texto, legível no celular e sem depender de
  imagem ou cor.

## O que a página faz

1. A pessoa descreve o problema e toca em "Enviar pedido".
2. Na área de conversa aparece "Pedido recebido" com o protocolo.

A página funciona com teclado, com fonte aumentada (até 200%), em modo claro e escuro, e a
confirmação é lida por leitores de tela.

## Fora desta versão

Estimativa de triagem, consulta por protocolo, confirmação em áudio, login, painel e
acompanhamento de status.

## Limites

- É uma demonstração com **dados fictícios**. Não está ligada ao WhatsApp ou ao chat reais.
- Não escreva dados pessoais na página.
- O teste de uso foi feito com 3 pessoas; o efeito sobre as mensagens de cobrança ainda não
  foi medido em uso real.


## Autor

Pedro Henrique Carvalho Turibio
