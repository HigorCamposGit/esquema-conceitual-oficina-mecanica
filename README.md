# Esquema Conceitual de Banco de Dados — Oficina Mecânica

Projeto desenvolvido para o desafio **Construindo um Esquema Conceitual para Banco de Dados** (DIO), com o objetivo de modelar do zero um esquema conceitual a partir da narrativa de gerenciamento e execução de ordens de serviço (OS) em uma oficina mecânica.

## 1. Objetivo e Contexto (Mini-Mundo)

O sistema tem como propósito controlar e gerenciar a execução de ordens de serviço em uma oficina mecânica:

- **Clientes e veículos:** clientes levam seus veículos à oficina para realização de consertos ou revisões periódicas.
- **Designação e atendimento:** cada veículo é designado a uma equipe de mecânicos, que avalia, identifica os serviços necessários, preenche a OS com data de entrega e executa os serviços.
- **Composição de custos:** o valor de cada serviço é calculado a partir de uma tabela de referência de mão de obra, e o valor das peças utilizadas também compõe a OS.
- **Autorização:** o cliente autoriza a execução dos serviços.
- **Cadastro e acompanhamento:** os mecânicos possuem código, nome, endereço e especialidade; cada OS possui número, data de emissão, valor, status e data para conclusão dos trabalhos.

## 2. Diagrama Conceitual

## 2. Diagrama Conceitual

## 2. Diagrama Conceitual

```mermaid
erDiagram
    CLIENTE ||--o{ VEICULO : possui
    VEICULO ||--o{ ORDEM_SERVICO : gera
    EQUIPE ||--o{ ORDEM_SERVICO : executa
    EQUIPE }o--o{ MECANICO : compoe
    ORDEM_SERVICO }o--o{ SERVICO : inclui
    ORDEM_SERVICO }o--o{ PECA : utiliza

    CLIENTE {
        int id_cliente
        string nome
        string documento
        string telefone
        string endereco
    }
    VEICULO {
        int id_veiculo
        string placa
        string marca
        string modelo
        int ano
    }
    EQUIPE {
        int id_equipe
        string nome_equipe
    }
    MECANICO {
        int id_mecanico
        string codigo
        string nome
        string endereco
        string especialidade
    }
    ORDEM_SERVICO {
        int id_os
        string numero_os
        date data_emissao
        decimal valor_total
        string status
        date data_entrega
        date data_conclusao
    }
    SERVICO {
        int id_servico
        string descricao
        decimal valor_mao_de_obra
    }
    PECA {
        int id_peca
        string codigo_peca
        string descricao
        decimal valor_unitario
    }
```

## 3. Entidades e Atributos

As entidades abaixo representam os principais conceitos identificados na narrativa:

- **Cliente:** `id_cliente` (identificador), `nome`, `documento` (CPF/CNPJ), `telefone`, `endereco`.
- **Veículo:** `id_veiculo` (identificador), `placa`, `chassi`/`renavam` (opcional), `marca`, `modelo`, `ano`, `tipo_atendimento` (revisão periódica ou conserto).
- **Equipe:** `id_equipe` (identificador), `nome_equipe` ou `codigo_equipe`.
- **Mecânico:** `id_mecanico` (identificador), `codigo`, `nome`, `endereco`, `especialidade`.
- **Ordem de Serviço (OS):** `id_os` (identificador), `numero_os`, `data_emissao`, `valor_total`, `status`, `data_entrega`, `data_conclusao`, `autorizacao_cliente`.
- **Serviço (Tabela de Mão de Obra):** `id_servico` (identificador), `descricao`, `valor_mao_de_obra` (valor de referência).
- **Peça:** `id_peca` (identificador), `codigo_peca`, `descricao`, `valor_unitario`.

## 4. Relacionamentos e Cardinalidades

- **Cliente ↔ Veículo (1:N):** um cliente pode levar um ou mais veículos; cada veículo pertence a um cliente.
- **Veículo ↔ Ordem de Serviço (1:N):** um veículo pode passar por várias ordens de serviço ao longo do tempo; cada OS refere-se a um veículo.
- **Equipe ↔ Ordem de Serviço / Veículo (1:N):** uma equipe de mecânicos é designada para avaliar, preencher a OS e executar os serviços de veículos/OS; cada OS/atendimento fica sob responsabilidade de uma equipe.
- **Equipe ↔ Mecânico (N:M):** uma equipe é composta por mecânicos, e um mecânico pode participar de equipes conforme a organização da oficina.
- **Ordem de Serviço ↔ Serviço (N:M):** uma OS pode incluir vários serviços da tabela de referência de mão de obra, e um serviço pode constar em várias OS (com registro da quantidade e do valor aplicado).
- **Ordem de Serviço ↔ Peça (N:M):** uma OS pode utilizar diversas peças, e uma peça pode ser empregada em várias OS (com registro da quantidade e do valor unitário considerado).

## 5. Premissas e Decisões de Modelagem (Pontos Não Definidos na Narrativa)

Como o enunciado solicita registrar as decisões tomadas onde a narrativa não especifica detalhes, foram adotadas as seguintes premissas:

1. **Autorização do cliente:** a narrativa menciona que o cliente autoriza a execução dos serviços; assume-se que a autorização é registrada na OS (ex.: status ou indicador de aprovação) antes ou durante o andamento da execução.
2. **Data de entrega e data para conclusão dos trabalhos:** o texto cita ambos os termos; optou-se por contemplar a data de entrega prevista na abertura da OS e a data de conclusão dos trabalhos para controle da execução (podendo coincidir ou ser acompanhadas separadamente conforme o fluxo da oficina).
3. **Cálculo do valor da OS:** o valor da OS é composto pelo somatório dos serviços (com base na tabela de referência de mão de obra) somado ao valor das peças utilizadas.
4. **Histórico de preços:** ao vincular serviços e peças a uma OS, considera-se o registro do valor vigente no momento da OS para preservar a consistência financeira caso a tabela de mão de obra ou o preço das peças seja atualizado futuramente.
5. **Vinculação de mecânicos às equipes:** modelada como relação N:M para permitir flexibilidade na alocação dos mecânicos em equipes de trabalho.

## 6. Estrutura do Repositório

```text
.
├── assets/
│   └── diagrama-conceitual-oficina.png
└── README.md
