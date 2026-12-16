# Seleção de Políticas de Implantação por Serviço (Backtracking CSP)

Solução desenvolvida em **Java** para o problema de seleção de políticas de implantação em serviços de um data center, modelado como um **Problema de Satisfação de Restrições (CSP)** e resolvido por meio de **Backtracking com poda e verificação de fecho transitivo**.

---

## Sobre o Problema

Dado um conjunto de $S$ serviços em um data center, cada um com uma lista própria de políticas candidatas, e $R$ regras de restrição entre políticas, o objetivo é encontrar uma combinação válida que atribua **exatamente uma política para cada serviço**, satisfazendo simultaneamente:

1. **Unicidade por serviço:** Cada serviço recebe exatamente uma política dentre suas opções disponíveis.
2. **Exigência (`EXIGE A B`):** Se a política `A` for escolhida, a política `B` também deve ser obrigatoriamente escolhida (incluindo cadeias transitivas).
3. **Incompatibilidade (`INCOMPATIVEL A B`):** As políticas `A` e `B` não podem ser escolhidas juntas (relação simétrica).

Como se trata de um problema de viabilidade (sem função objetivo de custo ou benefício), o programa retorna `SIM` acompanhado da política atribuída a cada serviço, ou `NÃO` caso nenhuma combinação válida exista.

---

## Abordagem Algorítmica

* **Paradigma:** *Backtracking* (busca sistemática em profundidade com retrocesso).
* **Poda Antecipada (`eValido`):** Antes de avançar na árvore de recursão, o algoritmo valida:
  * Auto-incompatibilidade e conflitos diretos com políticas já selecionadas.
  * **Fecho transitivo das exigências (`EXIGE`):** Utiliza busca em largura (BFS) para identificar todas as políticas implicadas direta ou indiretamente pela candidata, rejeitando imediatamente o ramo caso exija uma política diferente para um serviço já atribuído, conflite com o próprio serviço atual ou gere incompatibilidade com escolhas anteriores.
  * Coerência com exigências de políticas selecionadas em passos anteriores.
* **Validação Final (`validarSolucaoCompleta`):** Confirma integralmente todas as restrições sobre a atribuição completa antes de retornar o resultado.

---

## Estrutura do Projeto

```text
├── Main.java                       # Ponto de entrada, leitura de argumentos e exibição da saída
├── InstanciaProblema.java          # Representação dos serviços, políticas e grafos de restrições
├── LeitorEntrada.java              # Parser e validação dos arquivos de entrada (UTF-8)
├── SolucionadorBacktracking.java   # Motor de resolução via Backtracking e fecho transitivo
├── Q12-FORMATO.txt                 # Especificação detalhada do formato de entrada e saída
├── Q12-exemplo.txt                 # Instância pequena para testes iniciais
├── Q12-medio.txt                   # Instância intermediária
├── Q12-oficial.txt                 # Instância principal de avaliação
├── teste_limite.txt                # Caso de teste de fronteira / inviabilidade
├── teste_extra_1.txt               # Caso de teste adicional
└── resultados/                     # Saídas esperadas e validadas para cada instância
    ├── saida_exemplo.txt
    ├── saida_medio.txt
    ├── saida_oficial.txt
    ├── saida_teste_limite.txt
    └── saida_teste_extra_1.txt
