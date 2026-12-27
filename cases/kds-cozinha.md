# KDS Cozinha

[← Voltar ao portfólio](../README.md)

**Integração de ERP à operação de produção de pedidos**

Um KDS (Kitchen Display System) precisa apresentar os pedidos para a equipe da cozinha e distinguir o estado da produção, do recebimento e da entrega. No contexto de integração com ERP, a informação precisa chegar à operação sem confundir pagamento confirmado com pedido entregue.

## Escopo técnico

- Integração do ERP com tela de pedidos por setor.
- Acompanhamento das etapas da produção e do status do pagamento.
- Identificação de pedidos pagos que ainda aguardam entrega.

```mermaid
flowchart LR
    A["ERP / caixa"] --> B["Integração"]
    B --> C["Tela de produção"]
    C --> D["Pedido pronto"]
    D --> E["Entrega"]
    B -. "Status de pagamento" .-> C
```

*Representação conceitual, não um diagrama da implementação.*

## Tecnologias

Node.js · Firebird · Integração de sistemas

O código comercial não é disponibilizado. Este estudo apresenta o fluxo de negócio sem dados de pedidos, clientes ou infraestrutura e sem atribuir autoria exclusiva ou resultados não mensurados.
