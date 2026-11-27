# Construindo um Esquema Conceitual para Banco De dados.
## Desafio da formação **Formação SQL Database Specialist**

Projeto desenvolvido para o desafio **Construindo um Esquema Conceitual para Banco de Dados** (DIO), com o objetivo de elaborar do zero um esquema conceitual a partir da narrativa de gerenciamento e execução de ordens de serviço (OS) em uma oficina mecânica.

## 1. Objetivo e Contexto (Mini-Mundo)

O sistema controla e gerencia a execução de ordens de serviço em uma oficina mecânica com base nas seguintes regras da narrativa:

- **Clientes e veículos:** clientes levam veículos à oficina mecânica para serem consertados ou para passarem por revisões periódicas.
- **Designação e execução pela equipe:** cada veículo é designado a uma equipe de mecânicos, que identifica os serviços a serem executados, preenche uma OS com data de entrega e, posteriormente, avalia e executa os serviços.
- **Composição de valores:** a partir da OS, calcula-se o valor de cada serviço consultando uma tabela de referência de mão de obra, e o valor de cada peça também compõe a OS.
- **Autorização do cliente:** o cliente autoriza a execução dos serviços.
- **Dados de mecânicos e OS:** os mecânicos possuem código, nome, endereço e especialidade; cada OS possui número, data de emissão, valor, status e data para conclusão dos trabalhos.

## 2. Diagrama Conceitual

```mermaid
erDiagram
    CLIENTE ||--o{ VEICULO : leva
    VEICULO ||--o{ ORDEM_SERVICO : gera
    EQUIPE ||--o{ ORDEM_SERVICO : atende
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
        string tipo_atendimento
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
        decimal valor
        string status
        date data_entrega
        date data_conclusao
        boolean autorizacao_cliente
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
---

## 🤝 Conecte-se Comigo

<p align="center">
  <img src="https://github.com/HigorCamposGit.png" width="100px" style="border-radius: 50%;" alt="Foto de Higor de Campos" /><br />
  <b>Projeto atualizado por:</b> <a href="https://github.com/HigorCamposGit">Higor de Campos</a>
</p>

---
