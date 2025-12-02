
# 02 - Modelo de Interação – Diagrama de Sequência

Este diagrama descreve a realização do caso de uso **Assinar Serviço de Feira**, ilustrando como os objetos interagem ao longo do fluxo principal.

---

## Objetivos do Diagrama

- Identificar os estímulos do ator.
- Modelar a troca de mensagens entre objetos.
- Identificar as classes necessárias no diagrama de projeto.
- Definir a ordem das operações do fluxo.

---

## Diagrama de Sequência

(Insira aqui a imagem do diagrama)

---

## PlantUML

```plantuml
@startuml
actor Assinante
boundary UI
control AssinaturaController
entity PlanoRepository
entity ProdutoRepository
control SMSService
control PagamentoService

Assinante -> UI: iniciar fluxo
UI -> AssinaturaController: iniciarFluxo(celular)

AssinaturaController -> SMSService: sendCode(celular)
SMSService --> AssinaturaController: código

Assinante -> UI: informar código
UI -> AssinaturaController: validateCode()

AssinaturaController -> PlanoRepository: getAll()
Assinante -> UI: escolher plano
UI -> AssinaturaController: selecionarPlano(id)

AssinaturaController -> ProdutoRepository: findByTipo(FRUTA)
Assinante -> UI: selecionar frutas

AssinaturaController -> ProdutoRepository: findByTipo(LEGUME)
Assinante -> UI: selecionar legumes

AssinaturaController -> ProdutoRepository: findByTipo(VERDURA)
Assinante -> UI: selecionar verduras

Assinante -> UI: informar endereço
AssinaturaController -> PagamentoService: processarPagamento()
PagamentoService --> AssinaturaController: aprovado

AssinaturaController -> UI: mostrarProtocolo()
@enduml
