# 03 - Diagrama de Classes de Projeto

Este modelo descreve a **estrutura da solução** para realizar o caso de uso *Assinar Serviço de Feira*.  
Inclui classes de fronteira, controle, serviços, repositórios e entidades envolvidas no fluxo.

---

## Objetivos do Modelo

- Detalhar a implementação do caso de uso.
- Mapear mensagens do diagrama de sequência para métodos concretos.
- Definir dependências entre classes da camada de aplicação.

---

## Diagrama de Classes de Projeto

(Insira aqui a imagem do diagrama)

---

## 📄 PlantUML

```plantuml
@startuml
skinparam packageStyle rectangle

package "Fronteira" {
  class UI {
    + iniciarFluxo()
  }
}

package "Controller" {
  class AssinaturaController {
    - planoRepo: PlanoRepository
    - produtoRepo: ProdutoRepository
    - sms: SMSService
    - pagamento: PagamentoService

    + iniciarFluxo(Scanner): String
    - mostrarPorTipo(tipo: Produto.Tipo)
    - processarSelecao(s: String, max: int, cesta: Cesta, tipo: Produto.Tipo)
  }
}

package "Serviços" {
  class SMSService {
    + sendCode(celular: String): String
  }

  class PagamentoService {
    + processarPagamento(cartao: String, valor: double): boolean
  }

  class CSVLoader {
    + loadPlanos(path: String, repo: PlanoRepository)
    + loadProdutos(path: String, repo: ProdutoRepository)
  }
}

package "Repositórios" {
  class PlanoRepository {
    + addPlano(p: Plano)
    + getAll(): Collection<Plano>
    + findById(id: String): Plano
  }

  class ProdutoRepository {
    + add(p: Produto)
    + getAll(): Collection<Produto>
    + findById(id: String): Produto
    + findByTipo(tipo: Produto.Tipo): List<Produto>
  }
}

package "Entidades" {
  class Assinante
  class Endereco
  class Plano
  class Produto
  class ItemCesta
  class Cesta
  class Assinatura
}

UI --> AssinaturaController
AssinaturaController --> SMSService
AssinaturaController --> PlanoRepository
AssinaturaController --> ProdutoRepository
AssinaturaController --> PagamentoService

AssinaturaController --> Assinante
AssinaturaController --> Cesta
AssinaturaController --> ItemCesta
AssinaturaController --> Assinatura
@enduml
