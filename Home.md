# Diagrama de Classes de Domínio - Serviço de Assinatura de Marmitas

**Aluna:** Rayane Yumi Da Silva Tahara
**TIA:** 10410892

---

## 1. Descrição do Cenário

Este diagrama representa o modelo de domínio da plataforma **Minha Refeição**, 
referente ao cenário de uso "Assinar Plano de Refeições", no qual o Assinante 
contrata um plano de assinatura, define periodicidade e preferências alimentares, 
seleciona pratos, acompanhamentos e sobremesas, informa endereço de entrega e 
efetua o pagamento via cartão de crédito.

## 2. Diagrama de Classes

```mermaid
classDiagram
    class Assinante {
        -numeroCelular: String
        -nome: String
    }

    class Assinatura {
        -status: String
        -numeroProtocolo: String
    }

    class PlanoAssinatura {
        -quantidadeRefeicoes: int
        -periodicidade: String
        -valor: BigDecimal
    }

    class PreferenciaAlimentar {
        -tipo: String
    }

    class Pedido {
        -status: String
        -valorTotal: BigDecimal
    }

    class ItemPedido {
        -quantidade: int
        -categoria: String
    }

    class ItemCardapio {
        -nome: String
        -categoria: String
    }

    class EnderecoEntrega {
        -logradouro: String
        -cidade: String
        -cep: String
    }

    class Pagamento {
        -valor: BigDecimal
        -statusAutorizacao: String
    }

    class OperadoraCartaoCredito {
        -nome: String
    }

    Assinante "1" -- "0..*" Assinatura : possui
    Assinatura "1" -- "1" PlanoAssinatura : contrata
    Assinatura "1" -- "1..*" PreferenciaAlimentar : registra
    Assinatura "1" *-- "1" Pedido : gera
    Assinatura "1" -- "1" EnderecoEntrega : entrega em
    Assinatura "1" -- "0..1" Pagamento : confirma via

    Pedido "1" *-- "1..*" ItemPedido : compoe
    ItemPedido "1" -- "1" ItemCardapio : referencia

    Pagamento "1" -- "1" OperadoraCartaoCredito : autorizado por
