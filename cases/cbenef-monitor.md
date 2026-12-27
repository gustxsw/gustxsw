# cBenef Monitor

[← Voltar ao portfólio](../README.md)

**Ferramenta para apoiar a manutenção de códigos de benefício fiscal no ERP**

Na rotina do suporte a ERP, informações em documentos fiscais podem auxiliar na análise de inconsistências cadastrais. O cBenef Monitor foi desenvolvido para extrair informações de XMLs de NF-e e apoiar a manutenção do código de benefício fiscal associado ao produto.

## Escopo técnico

- Leitura de informações dos XMLs.
- Organização dos registros para apoiar a investigação do cadastro.
- Integração com o ERP para automatizar parte da manutenção.

```mermaid
flowchart LR
    A["XML de NF-e"] --> B["Extração estruturada"]
    B --> C["Análise de registros"]
    C --> D["Cadastro no ERP"]
    E["Validação tributária"] -.-> D
```

*Fluxo conceitual. A aprovação da regra fiscal depende da validação adequada, não apenas do XML.*

## Tecnologias

Python · XML · SQL · ERP

A ferramenta não substitui orientação contábil ou validação tributária. O código comercial permanece privado, sem XMLs reais, dados de empresas ou credenciais publicados.
