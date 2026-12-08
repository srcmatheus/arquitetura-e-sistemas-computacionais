## Concorrência

É a capacidade de estruturar e gerenciar múltiplas tarefas que progridem dentro de intervalos de tempo sobrepostos. Múltiplas tarefas intercalam sua execução ao longo do tempo. Mesmo em uma CPU de apenas um núcleo físico, o Kernel alterna rapidamente entre as tarefas, criando a ilusão de simultaneidade.

Para ilustrar de forma prática, imagine que você está utilizando um navegador web para baixar um arquivo grande enquanto digita um documento em um editor de texto. Em uma máquina com apenas um núcleo de CPU, o processador não consegue executar as duas coisas literalmente no mesmo nanossegundo. Em vez disso, ele executa uma fração de milissegundo do navegador, pausa-o, executa uma fração de milissegundo do editor de texto e repete esse ciclo milhares de vezes por segundo.

As tarefas estão sobrepostas porque, se analisarmos o intervalo de um segundo, ambas avançaram e progrediram, compartilhando esse período de tempo, mesmo que a CPU estivesse prestando atenção em apenas uma delas em cada instante microscópico.

Portanto, a dinâmica não é uma substituição permanente. Quando o Kernel decide alternar de tarefa, o processo mais antigo não é apagado; ele é apenas pausado temporariamente. O Kernel salva o estado atual de seus registradores no Bloco de Controle de Processo, carrega o contexto do novo processo para a CPU por uma fatia de tempo limitada (time slice) e, logo em seguida, pode retornar para o processo anterior e retomar a execução exatamente do ponto onde ela havia sido interrompida. É essa alternância veloz controlada pelo escalonador que define a concorrência.

## Paralelismo

O paralelismo é uma propriedade estritamente de hardware que ocorre quando duas ou mais tarefas executam instruções literalmente no mesmo instante físico, em circuitos de processamento independentes.

Enquanto a concorrência lida com a organização lógica, alternando rapidamente o foco de execução entre várias tarefas para dar a impressão de simultaneidade, o paralelismo exige a infraestrutura física de múltiplos núcleos (cores) ou processadores dedicados trabalhando em conjunto na placa-mãe.

Para ilustrar de forma prática: imagine que você possui um computador equipado com um processador de quatro núcleos (quad-core). Se o sistema operacional executa a compilação de um programa pesado no Núcleo 1, renderiza os gráficos de um jogo no Núcleo 2, reproduz uma música no Núcleo 3 e gerencia o sistema de arquivos no Núcleo 4, todas essas tarefas estão ocorrendo em paralelismo real. Cada fluxo de instruções avança em nanossegundos idênticos, sem que nenhum deles precise ser pausado para ceder a CPU ao outro.

Portanto, enquanto a concorrência permite estruturar e gerenciar um número arbitrário de tarefas em qualquer máquina (mesmo com um único núcleo), o paralelismo traduz esse gerenciamento em desempenho bruto por meio da divisão física simultânea da carga de trabalho entre múltiplos circuitos de execução.

## Processo

Enquanto um programa armazenado no disco, como um arquivo executável ELF no Linux ou PE no Windows, permanece como uma entidade puramente passiva, constituída apenas por código binário estático e dados em repouso, um processo representa a sua materialização dinâmica e viva na memória. Para o Kernel, o processo atua como um contêiner hermético que encapsula e protege todos os recursos necessários para a execução de uma tarefa de forma independente.

Esse isolamento rigoroso fundamenta-se em três pilares arquiteturais geridos pelo hardware e pelo núcleo:

- **Espaço de Endereçamento Virtual Exclusivo:** Por meio da MMU e de tabelas de páginas independentes, cada processo enxerga um mapa de memória próprio, dividido em seções estruturadas (Text, Data, BSS, Heap e Stack). Um mesmo endereço virtual em processos distintos mapeia para células físicas de RAM completamente diferentes, impedindo que um programa acesse acidental ou maliciosamente o espaço de endereçamento de outro.

- **Descritores de Arquivos e Recursos de E/S:** Cada processo mantém sua própria tabela isolada de arquivos abertos, descritores de rede (sockets), canais de comunicação (pipes) e contextos de privilégio (como UID e GID), garantindo que o acesso a periféricos seja rigorosamente filtrado.

- **Bloco de Controle de Processo (PCB):** No espaço exclusivo do Kernel (Ring 0), cada processo é catalogado por uma estrutura de dados robusta, conhecida como `struct task_struct` no Linux. É nela que o núcleo armazena o identificador único (PID), o estado atual de execução (Running, Ready, Blocked), as referências de hardware (como o ponteiro da tabela de páginas carregado no registrador CR3 da CPU em arquiteturas x86) e os limites de consumo de recursos.

Como consequência direta dessa arquitetura, os processos oferecem resiliência e segurança absolutas: se um aplicativo falhar catastroficamente por falha de segmentação (Segmentation Fault) ou esgotamento de memória, o Kernel isola a falha e encerra apenas aquela instância, preservando a integridade de todo o restante do sistema operacional.

Em contrapartida, essa robustez possui um custo computacional: operações como a duplicação de processos (`fork()`) e a troca de dados entre eles (IPC, Inter-Process Communication, realizada via pipes, sockets ou memória compartilhada) exigem a intervenção do Kernel para sua criação, gerenciamento ou mediação.

## Threads

Enquanto um processo atua como o contêiner pesado que isola e protege os recursos de memória e arquivos, as threads representam os fluxos de trabalho que realizam o processamento propriamente dito. Quando um aplicativo complexo precisa executar múltiplas tarefas ao mesmo tempo, como processar física, áudio e gráficos em um jogo, ele cria várias threads dentro do mesmo processo. Como todas elas compartilham o mesmo espaço de endereçamento virtual e a mesma tabela de arquivos, a troca de dados e a criação de novas tarefas tornam-se extremamente leves e eficientes, eliminando a burocracia de gerenciar processos inteiros separados.

Para compreender como essas unidades operam, é fundamental diferenciar as threads de software (virtuais/lógicas) das threads de hardware (físicas):

- **Threads de Software (Gerenciadas pelo Sistema Operacional):** São os fluxos de execução criados pelas aplicações e gerenciados diretamente pelo escalonador do Kernel. Um único processo pode conter dezenas ou milhares de threads de software, que competem pelo tempo de processamento da CPU. O Kernel decide quando cada uma delas é executada, pausada ou retomada.

- **Threads de Hardware (Executadas pelo Processador):** Estão associadas à arquitetura física do chip da CPU. Graças a tecnologias como o SMT (*Simultaneous Multithreading* ou *Hyper-Threading*), um único núcleo físico da CPU é capaz de duplicar algumas de suas estruturas de controle para gerenciar dois fluxos de instruções físicos simultaneamente. Isso significa que um núcleo físico pode apresentar duas threads de hardware capazes de executar instruções em paralelo, compartilhando as unidades de execução desse mesmo núcleo.

Enquanto as threads de software definem a estrutura lógica que o programa utiliza para dividir suas tarefas, as threads de hardware representam a capacidade física do processador de executá-las. O papel do Kernel é justamente fazer a ponte, distribuindo e escalonando as numerosas threads de software entre as threads e os núcleos de hardware disponíveis na máquina.

Cada processo possui threads que compartilham o mesmo espaço de endereçamento virtual. Isso significa que o código, as variáveis globais, a memória dinâmica (Heap) e os arquivos abertos são compartilhados. O que é privado são os registradores da CPU (incluindo o Program Counter) e as pilhas de execução (Stacks). Cada thread tem seu próprio espaço para rodar suas funções e guardar variáveis locais sem interferir nas outras.

Um ponto importante em relação à segurança: as threads não possuem barreiras de isolamento entre si. Como elas compartilham a mesma Heap e o mesmo espaço de memória virtual, não existe proteção de hardware (MMU) impedindo que uma thread acesse os dados de outra. Por exemplo: se uma thread tiver um bug de programação, como um ponteiro corrompido que escreve lixo em um endereço aleatório da Heap, ela pode destruir os dados que outra thread estava usando. Outro exemplo ocorre quando uma thread causa uma exceção fatal (como uma falha de segmentação ao tentar ler um ponteiro nulo): o Kernel não consegue isolar apenas aquela thread, e o processo inteiro é encerrado, finalizando todas as outras threads instantaneamente.

Portanto, essa liberdade total de acesso é o que torna o multithreading extremamente rápido, mas também exige rigor absoluto dos programadores e o uso de mecanismos de sincronização para evitar corrupção de dados e falhas catastróficas.

## Troca de Contexto (Context Switching)

A Troca de Contexto (Context Switching) é o mecanismo fundamental pelo qual o Kernel do sistema operacional suspende a execução de uma tarefa (Tarefa A) para retomar ou iniciar outra (Tarefa B) em um mesmo núcleo da CPU. Isso ocorre por três motivos principais:

- **Esgotamento da fatia de tempo (Time-Slice):** O processo usou todo o seu tempo alocado no escalonador.

- **Interrupção de hardware:** Um evento externo de alta prioridade (como um pacote chegando na placa de rede) exige atenção imediata e pode despertar uma tarefa mais prioritária.

- **Chamada bloqueante (Blocking Syscall):** Uma tarefa aguarda um recurso que ainda não está pronto (ex.: ler de um socket vazio via ``read()``).

Durante essa transição, a CPU não executa nenhuma instrução útil para o usuário; ela gasta tempo exclusivamente reorganizando seu estado interno. Esse custo divide-se em duas camadas:

- **Custo Direto:** É o tempo que o Kernel gasta executando tarefas obrigatórias na CPU, como salvar os registradores da tarefa atual na RAM, atualizar seu estado, escolher a próxima tarefa e carregar os dados dela.

- **Custo Indireto:** É o prejuízo invisível que acontece porque a nova tarefa "despeja" os dados que estavam salvos nas memórias ultrarrápidas da CPU (como as caches L1/L2/L3 e a TLB). Isso obriga o processador a buscar dados na lenta memória RAM e a refazer os cálculos de endereços e previsões de código, deixando a máquina mais lenta até que tudo "reaqueça".

De forma resumida, enquanto o custo direto reflete apenas o trabalho lógico do Kernel, o custo indireto explica por que alternar excessivamente entre processos degrada o desempenho geral do sistema e ilustra por que o uso de threads dentro de um mesmo processo é arquiteturalmente muito mais eficiente (já que preserva a TLB e o contexto de memória virtual).

A troca de contexto existe porque o hardware físico da CPU é um recurso limitado, enquanto o sistema operacional precisa gerenciar dezenas ou centenas de tarefas ativas simultaneamente. Por exemplo:

Se você tem um processador com 4 núcleos (ou 8 threads de hardware) e o seu computador está rodando o navegador, um editor de vídeo, o Spotify e o sistema operacional, existem centenas de threads ativas disputando atenção, mas apenas 8 lugares físicos para executá-las ao mesmo tempo.

Nesse cenário, a troca de contexto é o mecanismo obrigatório que permite ao Kernel revezar o uso da CPU. O escalonador pausa a Thread A por alguns milissegundos para dar lugar à Thread B, garantindo que todas avancem e que nenhuma aplicação monopolize o processador. Sem a troca de contexto, apenas 8 threads rodariam para sempre e todas as outras ficariam travadas esperando.

## Condições de Corrida (Race Conditions)

Como as threads compartilham a mesma Heap e as variáveis globais sem a intermediação de uma MMU para protegê-las umas das outras, a velocidade extrema do acesso à memória cobra um preço alto em termos de determinismo. O cerne do problema está na ilusão de atomicidade de operações que parecem simples no código-fonte, mas que se decompõem em múltiplas instruções em nível de máquina.

A condição de corrida (race condition) ocorre quando duas ou mais threads acessam a mesma variável na memória ao mesmo tempo, sendo que pelo menos uma delas tenta modificá-la, sem nenhuma barreira de proteção.

Como até uma operação simples, como somar 1 a um contador, exige que o processador leia o valor da RAM, some no registrador e grave o resultado de volta, o escalonador pode interromper uma thread bem no meio desse processo e colocar outra para rodar, ou dois núcleos físicos podem executar essas etapas em paralelo.

Quando isso acontece, a segunda thread lê o valor antigo antes de ele ser atualizado e salva um número errado, fazendo com que a operação de uma delas seja perdida e o resultado final do programa fique imprevisível e corrompido.

Para resolver esse problema e garantir que o código funcione de forma segura, o sistema operacional e o hardware utilizam ferramentas de sincronização, como mutexes e instruções atômicas, que protegem essa região crítica (obrigando uma thread a esperar a outra terminar antes de mexer no mesmo dado) ou garantem que a operação seja executada de forma indivisível no nível do hardware.