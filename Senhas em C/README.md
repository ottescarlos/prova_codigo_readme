
# Sistema de Gerenciamento de Senhas - Clínica

## Descrição
Projeto desenvolvido em linguagem C para gerenciar senhas de atendimento em uma clínica médica, classificando pacientes conforme suas condições de prioridade.

## Funcionalidades
- Cadastro de pacientes.
- Classificação automática de prioridades.
- Geração de senhas sequenciais.
- Filas de atendimento por categoria.
- Chamada de pacientes por prioridade.
- Finalização de atendimentos.
- Painel de acompanhamento das filas.

## Categorias de atendimento

| Código | Categoria | Prioridade |
|--------|-----------|------------|
| U001   | Urgente | 1º |
| P001   | Preferencial | 2º |
| N001   | Normal | 3º |

## Regras de classificação
- Urgente: pacientes com idade superior a 80 anos.
- Preferencial: gestantes, lactantes, pessoas com necessidades especiais, pessoas obesas, mulheres a partir de 60 anos e homens a partir de 65 anos.
- Normal: pacientes que não possuem condições de prioridade.

## Tecnologias utilizadas
- Linguagem C.
- Biblioteca stdio.h.
- Biblioteca string.h.

## Organização do código
O sistema utiliza funções para:
- Inicialização das filas.
- Cadastro de pacientes.
- Classificação de prioridades.
- Geração de senhas.
- Gerenciamento dos atendimentos.
- Exibição do painel.

## Exemplos de senhas

| Paciente | Senha |
|----------|-------|
| Homem, 85 anos | U001 |
| Mulher, 65 anos | P001 |
| Homem, 30 anos | N001 |
| Mulher gestante, 25 anos | P002 |

## Regra de atendimento
A ordem de chamada segue a prioridade:
1. Urgente.
2. Preferencial.
3. Normal.

Dentro de cada categoria, é respeitada a ordem de chegada (FIFO).

## Como executar
O arquivo contém as funções auxiliares, sem a função `main()`. Para executar o sistema, é necessário integrá-las a um programa principal que apresente o menu de opções.

## Autor
Nome: Carlos Henrique

