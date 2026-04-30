# Esquema Conceitual para Oficina Mecânica

## Objetivo
Criação de um modelo de dados para gerenciamento de ordens de serviço (OS) em uma oficina, abrangendo desde o cadastro do cliente até a execução do serviço pela equipe técnica.

## Narrativa Aplicada
- **Clientes e Veículos:** Um cliente pode possuir vários veículos, mas cada veículo pertence a apenas um cliente.
- **Equipes e Mecânicos:** Os mecânicos são organizados em equipes para otimizar a execução dos serviços.
- **Ordem de Serviço (OS):** Centraliza as informações de custo, prazos e status. O valor total é a soma dos serviços (mão-de-obra) e das peças utilizadas.
- **Tabela de Referência:** Os valores de mão-de-obra são consultados em uma tabela de referência pré-definida.

## Estrutura do Modelo
O esquema conta com entidades principais para Clientes, Veículos, Equipes e Mecânicos, além de tabelas associativas para o detalhamento de peças e serviços dentro de cada OS.

![Esquema Conceitual de Oficina](proj_oficina.png)
