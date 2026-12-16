Seleção de Políticas por Serviço (Constraint Satisfaction com Backtracking)

Solução em Java puro para um problema clássico de Satisfação de Restrições (CSP — Constraint Satisfaction Problem) aplicado à configuração de políticas de implantação em ambientes de data center.

📋 Sobre o Problema

Em uma infraestrutura de data center, cada serviço precisa receber exatamente uma política de implantação dentre as opções disponíveis para ele. No entanto, as políticas possuem dependências e conflitos entre si que devem ser respeitados globalmente:

Exigência (EXIGE A B): Se a política A for escolhida para qualquer serviço, a política B obrigatoriamente deve ser escolhida por algum serviço na configuração final.

Incompatibilidade (INCOMPATIVEL A B): As políticas A e B não podem coexistir na solução final (relação simétrica).

Objetivo: Determinar se existe uma atribuição válida que satisfaça todas as restrições simultaneamente e, em caso positivo (SIM), exibir uma combinação válida; caso contrário, retornar NÃO.

🧠 Abordagem Algorítmica

O problema é modelado como uma busca em árvore de decisão utilizando Backtracking com Poda Antecipada:

Validação Incremental de Incompatibilidades: A cada nível da recursão (correspondente a um serviço), antes de avançar para o próximo serviço, o algoritmo verifica se a política candidata viola alguma regra de INCOMPATIVEL com as políticas já atribuídas anteriormente, podando ramos inválidos imediatamente.

Verificação de Exigências: Ao alcançar uma atribuição completa para todos os serviços (folha da árvore), o solucionador valida se todas as implicações lógicas (EXIGE) foram atendidas.

Encerramento Antecipado (Early Exit): Como o objetivo é encontrar qualquer combinação válida (problema de viabilidade, sem função objetivo), a busca é encerrada assim que a primeira solução consistente é encontrada.

🏗️ Estrutura do Projeto

O código foi estruturado com separação clara de responsabilidades entre modelagem de domínio, leitura de arquivos e motor de busca:

├── src/
│   ├── Main.java                       # Ponto de entrada e orquestração da execução
│   ├── InstanciaProblema.java          # Estrutura de dados dos serviços, políticas e regras
│   ├── LeitorEntrada.java              # Parser e validação dos arquivos de entrada
│   └── SolucionadorBacktracking.java   # Implementação do algoritmo de busca e poda
├── entradas/                           # Casos de teste (exemplo, médio, oficial e limite)
│   ├── Q12-exemplo.txt
│   ├── Q12-medio.txt
│   ├── Q12-oficial.txt
│   ├── teste_extra_1.txt
│   └── teste_limite.txt
└── resultados/                         # Saídas esperadas e validadas para cada instância
    ├── saida_exemplo.txt
    ├── saida_medio.txt
    ├── saida_oficial.txt
    ├── saida_teste_extra_1.txt
    └── saida_teste_limite.txt


🚀 Como Executar

Pré-requisitos

JDK 11 ou superior instalado e configurado no PATH.

Compilação e Execução

Clone o repositório:

git clone https://github.com/seu-usuario/selecao-politicas-servico-java.git
cd selecao-politicas-servico-java


Compile os arquivos fonte:

javac -d out src/*.java


Execute passando um arquivo de entrada:

java -cp out Main entradas/Q12-exemplo.txt


(Caso o programa leia via entrada padrão stdin, utilize: java -cp out Main < entradas/Q12-exemplo.txt)

📄 Formato de Entrada e Saída

Exemplo de Entrada

SERVICOS 3
S1 P1 P2
S2 P2 P3
S3 P1 P4
REGRAS 2
EXIGE P1 P3
INCOMPATIVEL P2 P4


Exemplo de Saída (Caso Viável)

SIM
S1 P1
S2 P3
S3 P1


Exemplo de Saída (Caso Inviável)

NÃO


🧪 Casos de Teste Incluídos

Q12-exemplo.txt: Instância básica para validação funcional das regras de exigência e incompatibilidade.

Q12-medio.txt: Cenário intermediário com múltiplos serviços e encadeamento de restrições.

Q12-oficial.txt: Instância principal de avaliação do problema.

teste_extra_1.txt: Caso adicional para validação de caminhos alternativos de busca.

teste_limite.txt: Teste de borda contendo conflitos insolúveis para validar o retorno NÃO.
