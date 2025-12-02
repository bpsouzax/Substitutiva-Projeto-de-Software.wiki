# 01 - Diagrama de Classes de Domínio

O diagrama de classes de domínio representa o **modelo conceitual do negócio**, contendo as entidades principais e seus relacionamentos, sem considerar detalhes de implementação.

---

## Objetivo do Modelo

- Identificar as classes relevantes ao contexto do caso de uso *Assinar Serviço de Feira*.
- Definir atributos conceituais das entidades.
- Estabelecer associações, multiplicidades e nomes semânticos.
- Servir como base para os modelos de interação e projeto.

---

## Diagrama de Domínio

![01   Diagrama de Classes de Domínio](https://github.com/bpsouzax/Substitutiva-Projeto-de-Software/blob/main/Imagens/Classes%20.png)

---

## PlantUML

```plantuml
@startuml
class Assinante {
  - id: String
  - nome: String
  - celular: String
  - endereco: Endereco
}

class Endereco {
  - rua: String
  - numero: String
  - cidade: String
  - cep: String
}

class Plano {
  - id: String
  - nome: String
  - preco: double
  - maxFrutas: int
  - maxLegumes: int
  - maxVerduras: int
}

class Produto {
  - id: String
  - nome: String
  - tipo: Tipo
  - quantidadeDisponivel: int
}

class Cesta {
  - id: String
  - itens: List<ItemCesta>
}

class ItemCesta {
  - produto: Produto
  - quantidade: int
}

class Assinatura {
  - protocolo: String
  - assinante: Assinante
  - plano: Plano
  - cesta: Cesta
}

Assinante "1" -- "1" Endereco
Assinante "1" -- "*" Assinatura : possui
Assinatura "1" -- "1" Plano
Assinatura "1" -- "1" Cesta
Cesta "1" -- "*" ItemCesta
ItemCesta "*" -- "1" Produto
@enduml
