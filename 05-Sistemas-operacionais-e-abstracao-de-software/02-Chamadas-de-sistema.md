## Chamadas de sistema (Syscall)

Como visto anteriormente, a arquitetura dos sistemas operacionais modernos impõe uma separação rígida entre aplicações comuns e o núcleo do sistema por meio dos anéis de proteção da CPU. Enquanto o modo usuário (Ring 3) restringe a execução de um código a um ambiente isolado, impedindo o acesso direto ao hardware, a estruturas críticas de memória ou a registradores privilegiados, o modo Kernel (Ring 0) detém o controle absoluto da máquina.

É nesse cenário que as Chamadas de Sistema (System Calls ou Syscalls) ocorrem, atuando como uma ponte oficial e controlada para atravessar a fronteira entre o espaço do usuário e o espaço do Kernel. De forma simples, uma chamada de sistema é uma rotina que permite que um aplicativo do usuário solicite ações que requerem privilégios especiais, as quais somente podem ser executadas pelo Kernel do sistema.

Quando um programa comum precisa realizar uma operação sensível, como ler um arquivo no disco, abrir uma conexão de rede ou alocar memória, ele não pode executar essa operação por conta própria, sob pena de provocar uma exceção de violação de privilégio e ser encerrado pelo Kernel.

Em vez disso, o aplicativo invoca uma syscall, disparando uma instrução especial de transição de privilégio (como SYSCALL ou SVC). Essa instrução força a CPU a elevar imediatamente seu nível de privilégio para Ring 0, transferindo o controle de execução para rotinas validadas do Kernel. O núcleo examina a requisição, certifica-se de que o processo possui as permissões necessárias para realizá-la, executa a tarefa em nome da aplicação e, por fim, devolve o resultado para o espaço do usuário, rebaixando novamente o nível de privilégio.

Esse mecanismo garante que o hardware seja compartilhado de forma segura e ordenada, impedindo que um software corrompido ou malicioso comprometa a estabilidade de todo o sistema operacional.

### Instrução ``CALL``

É uma instrução nativa da arquitetura do processador (presente no conjunto de instruções da CPU, como x86 e x64). Ela funciona como uma ferramenta padrão de navegação interna de um programa.

Quando um trecho de código precisa executar uma função interna (por exemplo, calcular a raiz quadrada de um número em uma biblioteca matemática), a CPU executa o CALL. Essa instrução realiza duas ações automáticas: empilha o endereço da instrução seguinte na pilha do programa (User Stack) para que a CPU saiba para onde retornar depois e altera o registrador de controle de fluxo (o RIP, Instruction Pointer) para o endereço de memória onde a nova função começa. O CALL foi projetado estritamente para operar dentro do mesmo espaço de endereçamento e no mesmo nível de privilégio (como o Ring 3, no caso de aplicações). Ele pressupõe que o código de destino é confiável e pertence ao próprio aplicativo.

Para que fique mais claro, vamos a um exemplo: quando uma função simples em C, como `int funcao(int a, int b) { return a + b; }`, é executada, o compilador traduz esse código para instruções de montagem (*assembly*) que utilizam o comando `CALL`.

Nesse momento, a dinâmica de hardware ocorre da seguinte forma:

1. **Salvamento do Retorno:** Antes de desviar o fluxo para o início da função, a CPU precisa registrar o ponto de origem. Para isso, ela empilha o endereço da instrução seguinte no topo da **User Stack** (a pilha de execução da aplicação).
2. **Atualização do Ponteiro:** Em seguida, a CPU altera o registrador de controle de fluxo, o RIP (Instruction Pointer), substituindo-o pelo endereço de memória exato onde o código da função começa.
3. **Execução e Retorno (`RET`):** A CPU processa as instruções contidas na função. Ao encontrar o comando de retorno (`RET`), ela desempilha o endereço armazenado na pilha, devolve-o ao registrador RIP, e o programa principal retoma a execução exatamente de onde parou.

Como todo esse ciclo ocorre estritamente dentro do mesmo espaço de endereçamento e no mesmo nível de privilégio (**Ring 3**), a operação é direta e altamente performática, sem a necessidade de intervenção do Kernel ou de troca de anéis de proteção.

### A diferença entre ``Syscall`` e ``CALL``

Em uma execução normal, quando um aplicativo em linguagem C invoca uma função interna através de uma instrução comum de salto (CALL), tudo ocorre dentro do mesmo ambiente. No entanto, se um programa tentar executar um salto direto para o espaço de memória reservado ao Kernel, o hardware da CPU impede a ação de forma imediata por meio de duas barreiras intransponíveis:

- **Proteção de Paginação (MMU):** As páginas de memória onde o Kernel reside possuem uma marcação de privilégio específica (o bit User/Supervisor configurado como 0). Como o aplicativo está rodando em Ring 3, qualquer tentativa de acessar ou executar instruções nessas áreas de memória faz com que a Unidade de Gerenciamento de Memória gere uma exceção (Page Fault), resultando no encerramento imediato do processo por falha de segmentação (Segmentation Fault).

- **Isolamento de Pilha (Stack):** O núcleo do sistema jamais utiliza a pilha de execução da aplicação para processar chamadas privilegiadas, pois ela é controlada pelo espaço do usuário e pode estar corrompida, maliciosa ou mal dimensionada. Por segurança, a transição exige a troca imediata para uma pilha dedicada e isolada (Kernel Stack) pertencente exclusivamente àquela thread.

As trocas de modo entre o Modo Usuário (Ring 3) e o Modo Kernel (Ring 0) ocorrem sempre que um programa comum precisa realizar uma operação que exige privilégios de sistema ou acesso direto aos recursos físicos da máquina, os quais são bloqueados pela CPU por motivos de segurança e estabilidade.

Isso acontece em momentos específicos da execução de qualquer software, tais como:

- **Operações de Entrada e Saída (E/S):** Sempre que um aplicativo precisa ler ou gravar um arquivo no disco rígido, enviar ou receber dados pela rede, imprimir um documento ou receber o clique do mouse e o caractere digitado no teclado.

- **Alocação de Memória:** Quando um programa esgota a memória RAM que lhe foi atribuída e precisa solicitar ao Kernel blocos adicionais de endereçamento virtual por meio de chamadas como `brk` ou `mmap`.

- **Criação e Gerenciamento de Processos:** Quando um programa precisa iniciar um novo processo (como as chamadas `fork` ou `exec` no Linux), criar novas *threads* ou encerrar a própria execução de forma controlada (`exit`).

- **Comunicação e Sincronização:** Quando processos diferentes precisam trocar mensagens de forma segura, utilizar recursos de rede de baixo nível ou sincronizar o acesso a dados compartilhados por meio de primitivas do sistema.

- **Tratamento de Exceções e Interrupções:** Quando ocorre um evento assíncrono (como a chegada de um pacote de dados na placa de rede gerando um IRQ) ou síncrono (como uma tentativa de divisão por zero ou um *Page Fault* gerado pela CPU), forçando o Kernel a assumir o controle imediatamente para tratar a ocorrência.

A diferença fundamental entre uma instrução CALL e uma SYSCALL reside no escopo de execução, no nível de privilégio da CPU e no destino da chamada.

Portanto, em condições normais de funcionamento, a grande maioria do tempo de execução de um programa focado em lógica pura ou processamento interno ocorre isoladamente no Ring 3. O Kernel só é acionado, através de uma syscall ou de uma interrupção de hardware, no exato instante em que o aplicativo esbarra nos limites do seu ambiente isolado e precisa interagir com o mundo externo ou com o restante do hardware.

### Bibliotecas de Sistema (glibc Wrappers)

Na prática, desenvolvedores raramente escrevem instruções SYSCALL manualmente. Quando você chama ``write()`` ou ``open()`` em C, você não está chamando o Kernel diretamente; está chamando uma função wrapper dentro da biblioteca padrão C ou de uma biblioteca de sistema (como a glibc no Linux ou a ntdll.dll no Windows), que roda em Ring 3.

O wrapper da glibc realiza três tarefas essenciais:

- Recebe os argumentos pela convenção padrão da linguagem C e os reorganiza nos registradores exigidos pela ABI do Kernel (na arquitetura x86-64, movendo RCX para R10, por exemplo).

- Carrega o número da syscall em RAX e executa a instrução SYSCALL.

- Trata erros (``errno``): No retorno do Kernel, o Linux sinaliza erros retornando um valor negativo em RAX entre -1 e -4095 (ex.: ``-EACCES`` ou ``-ENOENT``). O wrapper da glibc detecta esse valor negativo, inverte seu sinal, armazena-o na variável por thread ``errno`` e retorna -1 limpo para a sua aplicação.

Embora o Linux possua mais de 400 syscalls distintas, praticamente todas se organizam em cinco domínios fundamentais de controle de recursos:

| Categoria | Exemplos (POSIX / Linux) | Função no Kernel |
| :--- | :--- | :--- |
| **Controle de Processos** | `fork(), clone(), execve(), exit(), wait4()` | Criação de processos/threads, substituição de imagem binária na memória e encerramento. |
| **Manipulação de Arquivos** | `openat(), read(), write(), close(), lseek()` | Abertura de descritores de arquivo (File Descriptors), leitura/escrita via VFS e controle de posição. |
| **Gerenciamento de Memória** | `brk(), mmap(), munmap(), mprotect()` | Expansão da Heap, mapeamento de páginas virtuais anônimas ou de arquivos e alteração de permissões (RWX). |
| **Comunicação (IPC) e Rede** | `pipe(), socket(), bind(), connect(), epoll_wait()` | Criação de canais entre processos, sockets de rede e multiplexação de eventos de E/S. |
| **Dispositivos e Sistema** | `ioctl(), clock_gettime(), kill(), getpid()` | Controle específico de drivers, leitura de relógios de hardware e envio de sinais entre processos. |

### O Custo de Performance e a Otimização vDSO

Atravessar a fronteira entre Ring 3 e Ring 0 é ordens de grandeza mais lento do que uma chamada de função normal (levando centenas ou milhares de ciclos de clock contra apenas 1 a 3 ciclos de um CALL). Os principais fatores desse custo são:

- Esvaziamento do Pipeline e Validações: A CPU precisa validar privilégios, alternar pilhas e salvar dezenas de registradores.

- Poluição de Cache e TLB: O código e os dados do Kernel disputam espaço nas caches L1/L2 da CPU com os dados da aplicação.

- Mitigações de Segurança de Hardware (KPTI): Após vulnerabilidades como Meltdown, os kernels modernos passaram a isolar ainda mais as tabelas de páginas entre usuário e núcleo (além de aplicarem outras mitigações contra ataques como Spectre), exigindo troca de tabelas de páginas em cada transição.

Para evitar esse gargalo em chamadas de leitura muito frequentes que não alteram o estado do sistema, como consultar a hora atual (``gettimeofday()`` ou ``clock_gettime()``), o Kernel Linux utiliza o vDSO (Virtual Dynamic Shared Object). O Kernel mapeia pequenas páginas de memória física contendo dados atualizados de tempo e código de leitura diretamente no espaço de endereçamento virtual de todos os processos, sem permissão de escrita. Assim, a aplicação lê o relógio do sistema em nanossegundos dentro do próprio Ring 3, sem nunca precisar disparar a instrução SYSCALL.