# Red Queen Protocol

## 📊 Info  
- Dificuldade: Fácil  
- Categoria: Reverse Engineering / Binary Analysis  
- Data: 11/08/2026  
- Link: `https://tryhackme.com/room/redqueenprotocol`    

## 🔍 Resumo  
Uma introdução prática e guiada à engenharia reversa  

### 🔵 **Task 1: Introdução**  

Imersão onde você acorda em uma instalação de pesquisa subterrânea selada, controlada por uma inteligência artificial chamada "Red Queen". 
O objetivo é entender os fundamentos da engenharia reversa e preparar o ambiente para os desafios práticos que se seguem.  

**Objetivos:**  
- Compreender o que é engenharia reversa e quando aplicar diferentes técnicas.  
- Utilizar filtros de texto simples e ferramentas de identificação de arquivos para inspecionar binários desconhecidos.  
- Usar o Ghidra para descompilar e reverter um esquema de codificação simples.  
- Utilizar o GDB com a extensão GEF para inspecionar a memória de um programa em execução.  
- Empregar o angr para resolver lógicas de validação baseadas em restrições usando execução simbólica.  

### 🔵 **Task 2: Análise Simples**

Introdução prática aos fundamentos da engenharia reversa.

- **Engenharia Reversa:** O processo de analisar um programa compilado para entender seu comportamento e lógica sem acesso ao código-fonte original.  
- **Análise Simples (Simple Analysis):** A técnica de buscar strings legíveis (texto plano) dentro do binário, já que compiladores frequentemente armazenam literais de string (como mensagens de erro, senhas ou flags) na seção de dados somente leitura (`.rodata`).  
- **Ferramentas de Suporte:**  
  - `file`: Identifica o tipo de arquivo (ex: ELF 64-bit) e sua arquitetura com base nos *magic bytes*.  
  - `xxd`: Exibe o dump hexadecimal do arquivo, permitindo a verificação manual da assinatura do formato (ex: `7f 45 4c 46` para ELF).  
  - `checksec`: Audita as proteções de segurança compiladas no binário, como Canary (proteção contra buffer overflow), NX (memória não executável), PIE (Endereçamento Independente de Posição) e RELRO.  
  - `strings`: Extrai sequências de caracteres imprimíveis do binário, sendo a ferramenta mais rápida para encontrar dados em texto plano.

- **Pergunta:** Qual string se destaca na lista extraída do binário `hive_terminal`?  
**Resposta:** 'THM{WELCOME_TO_THE_HIVE}'  
***Nota: Ao executar o comando `strings ./hive_terminal`, a flag de boas-vindas aparece claramente no meio da saída de texto, demonstrando como dados sensíveis podem ser expostos quando armazenados em texto plano no binário.***

### 🔵 **Task 3: Análise Estática**

Quando a análise simples (como o comando `strings`) não revela informações em texto plano, o próximo passo natural é examinar a lógica interna do programa sem executá-lo. Esta tarefa introduz a análise estática para reverter um esquema de codificação simples.

- **Análise Estática:** O processo de inspecionar as instruções desmontadas ou o pseudocódigo descompilado de um binário para entender seu comportamento. Ferramentas padrão incluem Ghidra, IDA Free, Binary Ninja e `objdump`.  
- **Ghidra:** Uma suíte de engenharia reversa gratuita e de código aberto da NSA, capaz de desmontar binários, descompilar funções em pseudocódigo legível e permitir a navegação por estruturas de dados e referências cruzadas.  
- **Codificação XOR:** Um método leve e reversível frequentemente usado em desafios de CTF e malware. Sua propriedade matemática fundamental é que se `A XOR B = C`, então `C XOR B = A`. Portanto, a mesma chave usada para codificar pode ser usada para decodificar.  
- **Automação com Python:** Em vez de decodificar manualmente cada byte, é possível extrair o array de valores codificados do Ghidra e usar um script Python simples para aplicar a operação XOR (`^`) com a chave identificada (`0x5A`), recuperando a string original de forma rápida e sem erros.

- **Pergunta:** Uma vez que os valores são decodificados, qual é a flag que eles revelam?  
**Resposta:** 'THM{THERE_WAS_AN_INCIDENT}'  
***Nota: Ao analisar a função `decode_code` no Ghidra, identifica-se um array de bytes codificados sendo processados por um loop com a chave XOR `0x5A`. A extração desses valores e a aplicação do script Python de decodificação revelam a flag em texto plano.***

### 🔵 **Task 4: Análise Dinâmica**

Quando a codificação utilizada pelo programa se torna complexa demais para ser revertida apenas lendo o código estático (como uma chave que muda a cada caractere), a solução mais eficiente é observar o programa em ação. Esta tarefa introduz a análise dinâmica para capturar valores sensíveis diretamente da memória durante a execução.
 
- **Análise Dinâmica:** O processo de executar um programa sob a supervisão de um debugger para inspecionar seu estado em tempo real, permitindo pausar a execução, examinar registradores e memória, e avançar instrução por instrução.  
- **GDB (GNU Debugger) e GEF:** O GDB é o debugger padrão do Linux. A extensão GEF (GDB Enhanced Features) enriquece a experiência, adicionando exibição automática de registradores, memória e outros recursos visuais que aceleram significativamente a inspeção em tempo de execução.  
- **Breakpoints:** Pontos de interrupção definidos em endereços de memória específicos (ex: `b *0x000055555555531e`) que pausam a execução do programa, permitindo examinar o estado do sistema antes que uma instrução crítica (como uma comparação de senha) seja executada.  
- **Registradores x86-64:** Na arquitetura x86-64 do Linux, os argumentos de funções são passados através de registradores específicos. Para a função `strcmp`, os registradores `rdi` e `rsi` contêm os ponteiros para as strings que estão sendo comparadas.  
- **PIE e ASLR:** Embora o PIE (Position Independent Executable) randomize os endereços de memória a cada execução, o GDB desabilita o ASLR automaticamente por padrão, garantindo que os endereços de memória permaneçam fixos durante a sessão de depuração.

- **Pergunta:** Qual é a flag encontrada em um dos registradores?  
**Resposta:** 'THM{LOCKDOWN_PROTOCOLS_INITIATED}'  
***Nota: Ao definir um breakpoint imediatamente antes da chamada da função `strcmp` no GDB e inspecionar os registradores `rdi` e `rsi` (usando `x/s $rsi`), a flag esperada pelo programa é revelada em texto plano na memória, prontamente disponível para a comparação.***

### 🔵 **Task 5: Execução Simbólica**

Quando a lógica do programa é complexa demais para ser revertida manualmente e a resposta correta não está armazenada em lugar nenhum (nem em texto plano, nem codificada), a execução simbólica entra em ação. Esta tarefa final demonstra como resolver validações baseadas em múltiplas restrições de forma automatizada.

- **Execução Simbólica:** Uma técnica avançada de análise que executa o programa usando variáveis matemáticas desconhecidas (símbolos) em vez de valores concretos. Cada verificação condicional no código é transformada em uma equação (restrição).  
- **SMT Solver (Z3):** Um resolvedor de "Satisfiability Modulo Theories" que recebe o conjunto acumulado de equações e calcula quais valores de entrada satisfazem todas as condições simultaneamente para alcançar o caminho de sucesso.  
- **Angr:** Um poderoso framework de análise de binários em Python, construído sobre o solver Z3, amplamente utilizado em CTFs e pesquisas de segurança para automatizar a descoberta de inputs válidos.  
- **Desafios da Técnica:** A execução simbólica pode ser lenta e sofrer com "explosão de caminhos" (path explosion) em binários com loops complexos ou operações criptográficas pesadas. Além disso, o solver pode retornar múltiplas soluções matematicamente válidas, exigindo que o analista refine as restrições para obter a resposta esperada.

- **Pergunta:** Após executar o resolvedor Python `angr`, qual é a flag revelada?  
**Resposta:** 'THM{I_REMEMBER_EVERYTHING}'  
***Nota: O script `task5_solve.py` configura o `angr` para tratar cada caractere da entrada como um byte simbólico, explora os caminhos de execução até encontrar o bloco de sucesso e utiliza o solver Z3 para calcular a string exata que satisfaz todas as restrições da função de validação, desbloqueando o acesso e revelando a flag.***

### 🔵 **Task 6: Epílogo**

O desfecho da narrativa e a consolidação dos principais aprendizados.

- **Abordagem Escalonável:** A regra de ouro é começar sempre pela técnica mais simples e barata que possa funcionar (como `strings`) e escalar para métodos mais complexos apenas quando a abordagem anterior não trouxer resultados.  
- **Ferramentas de Triagem:** Comandos rápidos como `file`, `xxd` e `checksec` levam apenas alguns segundos, mas fornecem um ponto de partida extremamente sólido sobre a arquitetura, o formato e as proteções do binário.  
- **Reconhecimento de Padrões:** Grande parte do trabalho de engenharia reversa consiste em identificar padrões lógicos e operações no código. Portanto, a familiaridade com a estrutura de binários e a leitura de código assembly é um diferencial enorme.  
- **Resolução de Restrições:** Quando a lógica do programa é demasiado complexa ou emaranhada para ser rastreada manualmente, a execução simbólica (com ferramentas como `angr`) surge como a solução definitiva para resolver múltiplas condições simultaneamente.
