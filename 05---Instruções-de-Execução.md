# 05 - Instruções de Execução

Este documento explica como compilar e executar o projeto.

---

## Requisitos

- Java 11+
- Maven

---

## Como compilar

mvn package


---

## Como executar

java -cp target/feira-subscription-1.0.jar br.ufm.feira.App


---

## Estrutura do Projeto

src/main/java/br/ufm/feira/...
resources/Plano.csv
resources/Produto.csv
pom.xml
README.md


---

## Observações

- CSVs devem manter o formato `;`
- O fluxo principal é totalmente executado via console (Scanner)

