# 04 - Mapeamento UML → Código (Java)

Esta página descreve como cada elemento dos modelos UML foi implementado no código Java do projeto.

---

## Objetivo

Garantir a rastreabilidade entre:

- Diagrama de Sequência  
- Diagrama de Classes de Projeto  
- Implementação Java  

---

## Tabela de Mapeamento

| Modelo UML              | Classe no Projeto    | Método(s) Correspondente(s)      |
|-------------------------|----------------------|----------------------------------|
| Ator                    | UI / App             | interação via `Scanner`          |
| Controller              | AssinaturaController | `iniciarFluxo()`                 |
| Envio SMS               | SMSService           | `sendCode()`                     |
| Pagamento               | PagamentoService     | `processarPagamento()`           |
| Carregamento CSV        | CSVLoader            | `loadPlanos()`, `loadProdutos()` |
| Repositório de Planos   | PlanoRepository      | `findById()`, `getAll()`         |
| Repositório de Produtos | ProdutoRepository    | `findByTipo()`                   |
| Entidade Assinante      | Assinante            | getters/setters                  |
| Entidade Cesta          | Cesta                | `adicionarItem()`                |
| Entidade Assinatura     | Assinatura           | construtor + dados               |

---

## Observações

- Todas as mensagens do diagrama de sequência viraram métodos no controller.
- Todas as entidades do diagrama de domínio foram implementadas em `model/`.
- Os serviços simulam integrações externas (SMS/pagamento).
- Os repositórios usam coleções em memória para armazenar dados carregados dos CSVs.

