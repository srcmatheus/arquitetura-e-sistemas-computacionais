## O Kernel

O Kerlenl é o núcleo central de um sistema operacional, sendo o primeiro componente a ser carregado na memória principal (RAM) durante a inicialização do computador. Ele é responsável por gerenciar o processador, endereços físicos de memória e enviar sinais elétricos para o controlador do disco rígido ou da placa de rede. Sem ele, cada programa do computador precisaria gerenciar o hardware individualmente, o que geraria um caos extremo na máquina.

O Kernel exerce dois papéis simultâneos:

- Gerenciador de Recursos (Árbitro): Decide quem usa a CPU, quanto de memória RAM cada programa recebe e em que ordem os dispositivos de entrada/saída (E/S) são acessados.

- Máquina Estendida (Abstração): Esconde a complexidade brutal do hardware físico por trás de interfaces limpas e padronizadas (como arquivos, processos e sockets de rede).

<img src="./imgs/application-layers.jpeg" style="display: block; margin: 0 auto; width: 720px;">

</br>

Observe no diagrama acima a fronteira pontilhada (System Call Interface). Ela divide o computador em dois mundos com níveis de poder completamente distintos.

A arquitetura do Kernel geralmente é dividia em espaço do usuário e espaço do Kernel. Essa divisão impede que programas com defeito ou até mesmo maliciosos sobrescrevam a memória de outro programa ou trave o hadrware inteiro.

- **Modo usuário (User Space):** é onde os programas comums rodam, como por exemplo: navegadores, editores de texto, jogos e etc. Neste modo, o processador bloqueia fisicamente a execução de instruções críticas. Um programa localizado no espaço do usuário não pode acessar endereços físicos na RAM de forma arbitrária, desativar instruções e não pode se comunicar diretamente com as portas do hardware. Caso isso ocorra, a CPU dispara uma exceção de hadrware e o Kernel encerra o processo imediatamente (o clássico Segmentation Fault).

- **Modo Kernek (Kernel Space):** é o modo irrestriro em que o Kernel opera. Nesse nível, a CPU permite executar qualquer instrução ISA, manipular tabelas de memória, ler e escrever diretamente nos registradores dos controladores de dispositivos e ter acesso total ao hadrware da máquina, inclusive a placa de rede.

Na arquitetura x86, esse isolamento é orfganizado em Anéis de Proteção (Protection Rings) númerados de 0 a 3:

- Ring 0 (Mais privilegiado): Onde o Kernel reside com acesso total ao silício.

- Rings 1 e 2: Historicamente projetados para drivers de dispositivos em sistemas antigos; hoje raramente usados pelos sistemas operacionais modernos (Linux e Windows utilizam basicamente apenas Ring 0 e Ring 3).

- Ring 3 (Menos privilegiado): Onde todas as aplicações do usuário ficam confinadas.

Para que aplicativos possam pedir serviços ao sistema operacional de forma segura, a transição entre o Modo Usuário e o Kernel não pode ser feita por um simples salto de assembly (JMP), que é bloqueado pela CPU. Em vez disso, o sistema utiliza instruções especiais de hardware, como SYSCALL ou SVC, que forçam o processador a alterar o nível de privilégio e saltar exclusivamente para endereços pré-registrados e controlados pelo próprio Kernel.

Esse poder absoluto do Ring 0 explica tanto a necessidade de ferramentas de segurança avançadas quanto os riscos profundos envolvidos. Softwares como o anti-cheat Riot Vanguard operam no Kernel justamente para combater trapaças que também tentam atuar nesse nível. No entanto, se um invasor ou um driver defeituoso atinge o Ring 0, as consequências são extremas: ele ganha controle total da máquina, podendo ler qualquer dado da memória, interceptar o tráfego de rede, capturar a tela, burlar antivírus comuns e derrubar o sistema inteiro, causando a famosa Tela Azul da Morte (BSOD).

## Os Quatro Pilares do Gerenciamento de Hardware

O trabalho interno do Kernel se divide-se em quatro subsistemas fundamentais que governam os componentes físicos da máquina.

### Gerenciamento de Processador e Escalonamento

Um computador moderno executa centenas de processos simultaneamente, mesmo quando possui apenas 4, 8 ou 16 núcleos físicos de processamento. O Kernel cria a ilusão de paralelismo total por meio do Escalonador (Scheduler).
O tempo da CPU é dividido pelo Kernel em fatias minúsculas (geralmente de milissegundos). Isso acontece para criar a ilusão de que todos os processos estão rodando ao mesmo tempo durante o uso do computador.Para nós, humanos, a troca é tão imperceptível que temos a ilusão de paralelismo total, dando a impressão de que o navegador, o editor e o jogo estão rodando exatamente ao mesmo tempo.

De forma mais detalhada, existe um temporizador físico na placa-mãe que dispara um sinal elétrico periódico para a CPU. Quando o tempo de um programa acaba, o Kernel interrompe sua execução à força (preempção), escolhe o próximo programa pronto na fila usando algoritmos de prioridade (como o EEVDF ou o CFS no Linux) e entrega o núcleo a ele.

Para que um programa possa ser retomado depois sem perceber que foi pausado, ocorre a troca de contexto (Context Switch): o Kernel salva o estado exato de todos os registradores da CPU daquele programa, incluindo o Program Counter e o ponteiro da pilha (Stack Pointer), dentro de uma estrutura na RAM chamada PCB (Process Control Block), carregando em seguida os registradores do próximo processo.

### Gerenciamento de Memória Física e Virtual

Vimos anteriormente que a memória é dividida em física e virtual. O Kernel é o responsável pelo gerenciamento de ambas:

Na alocação física de memória, o Kernel mantém uma espécie de "planta baixa" ou mapa de toda a memória RAM física. Ele sabe exatamente quais partes da memória RAM estão libres e quais já estão sendo utilizadas por cada programa.

A CPU não lida diretamente com a memória RAM o tempo todo, ela utiliza endereços virtuais (números fictícios que os programas acham que são reais). Quem realiza a conexão entre o endereço virtual e o endereço físico real é um chip físico na CPU chamado MMU(Memory Management Unit). O Kernal apenas fica responsável por criar as regras (as Page Tables ou Tabelas de Páginas) e entrega para a MMU.

Esse processo garante queo endereço virtual `0x7ffd1234` do Processo A aponte para uma célula física completamente diferente do endereço virtual `0x7ffd1234` do Processo B, impedindo que um leia os dados do outro, a menos que o Kernel configure explicitamente uma região de memória compartilhada.
Para todos os outros aplicativos (navegadores, jogos, editores), esse bloqueio é o que garante que o computador seja seguro e estável. Se um programa travar ou tentar invadir o espaço do outro, a CPU corta o acesso na mesma hora, impedindo que o sistema inteiro vá abaixo.

### Gerenciamento de Entrada/Saída (E/S) e Drivers