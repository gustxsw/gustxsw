# Zaaap

[← Voltar ao portfólio](../README.md)

**Emissão de NF-e por painel e WhatsApp**

O Zaaap é um produto da Alldev que busca tornar a emissão fiscal mais acessível: a operação pode começar tanto em um painel web quanto em uma conversa pelo WhatsApp.

## Minha atuação

Fui responsável por todo o desenvolvimento do Zaaap, hoje em produção. Apliquei minha experiência em suporte a ERP e documentos fiscais eletrônicos às necessidades da operação.

- Emissão de NF-e por painel e WhatsApp.
- Validação de informações e integração com a SEFAZ.
- Tratamento de respostas e acompanhamento do estado da emissão.
- Evolução das rotinas fiscais conforme as necessidades do produto.

## Visão funcional

```mermaid
flowchart LR
    A["Painel web"] --> C["Fluxo de emissão"]
    B["WhatsApp"] --> C
    C --> D["Validação das informações"]
    D --> E["Integração SEFAZ"]
    E --> F["Retorno ao emissor"]
```

*Fluxo conceitual. Não representa detalhes de autenticação, transmissão ou infraestrutura.*

## Tecnologias

React · TypeScript · Node.js · Python · XML · PostgreSQL

## O que esse projeto representa

O ponto central é conectar a experiência do usuário ao processo fiscal, sem perder de vista a validação, o estado de uma operação e a investigação de inconsistências. É uma aplicação direta do conhecimento adquirido no suporte a sistemas de gestão.

O código comercial permanece privado. Não são publicados XMLs reais, chaves de acesso, certificados, dados de empresas ou informações de clientes. A descrição não constitui garantia de conformidade fiscal.
