## Memória Virtual

A Memória Virtual é uma abstração construída em conjunto pelo Kernel e pelo hardware da CPU, especificamente pela MMU (Memory Management Unit). Ela desacopla o endereço que um programa enxerga e manipula (Endereço Virtual) da localização real onde os bytes estão armazenados nos pentes de RAM (Endereço Físico).

Quando um programa em C imprime o endereço de um ponteiro (``printf("%p", ptr)``), o valor exibido não corresponde a nenhum pino elétrico do barramento de memória. Todo processo acredita possuir um espaço de endereçamento gigante, linear, contíguo e exclusivo (no x86-64 moderno, com 48 bits de endereçamento virtual, o espaço total é de 256 Terabytes, dos quais cada processo enxerga um espaço de usuário privado de 128 Terabytes, de ``0x0000000000000000`` até ``0x00007FFFFFFFFFFF``), mesmo que a máquina tenha apenas 8 GB ou 16 GB de RAM física instalados.

Existem três problemas que inviabilizam qualquer sistema operacional moderno ao acessar endereços físicos diretamente:

- **Segurança e Isolamento:** Sem tradução intermediária, qualquer programa em Ring 3 poderia apontar um ponteiro para o endereço físico onde o Kernel guarda tabelas de senhas ou onde outro processo armazena dados bancários e ler ou sobrescrever esses bytes.

- **Realocação e Fragmentação Externa:** Se dois programas fossem compilados esperando carregar suas variáveis no endereço físico 0x100000, eles não poderiam rodar ao mesmo tempo. Além disso, conforme processos abrem e fecham, a RAM física fica cheia de "buracos" livres espalhados. Com memória virtual, blocos físicos completamente desconexos podem ser apresentados ao programa como um bloco virtual perfeitamente contínuo.

- **Capacidade Além da RAM Física (Overcommit e Swap):** O sistema pode alocar mais memória virtual do que a RAM física disponível, mantendo na RAM apenas as partes do programa que estão sendo ativamente usadas no momento e deixando o restante em disco (Swap) ou carregando sob demanda.

## Paginação e Molduras

A paginação resolve o problema de traduzir endereços virtuais em endereços físicos sem desperdiçar memória com mapas byte a byte. Em vez de tratar a RAM e o espaço virtual como uma sequência gigante de bytes avulsos, a arquitetura divide ambos em blocos de tamanho fixo.

- **Página Virtual (Page):** É um bloco contíguo do espaço de endereçamento virtual de um processo. Nas arquiteturas mais comuns (como x86-64 e ARM64), o tamanho padrão é de 4 KB ($4096\text{ bytes} = 2^{12}\text{ bytes}$). Embora pareçam contíguas para o programa, páginas virtuais consecutivas não precisam ocupar posições físicas vizinhas na RAM.

- **Moldura de Página (Page Frame, ou quadro):** É um bloco físico da memória RAM com exatamente o mesmo tamanho da página (4 KB na configuração padrão). A RAM inteira é particionada nessas molduras, e o Kernel pode alocar molduras espalhadas em pontos distintos da memória física para atender a um mesmo processo.

A escolha de 4 KB ($4096\text{ bytes}$) é um compromisso de engenharia entre o tamanho das tabelas de controle e o desperdício de memória. Se o tamanho fosse muito pequeno, seriam necessários milhões de entradas para mapear pouca memória. Se fosse muito grande, armazenar uma variável de 10 bytes, por exemplo, geraria um grande desperdício de memória (fragmentação interna). O tamanho de 4 KB consolidou-se como o ponto de equilíbrio histórico em arquiteturas como x86-64 e ARM64, embora sistemas modernos também suportem huge pages (páginas grandes, como 2 MB ou 1 GB) para cargas específicas.

Para resumir de forma simples, as páginas virtuais são blocos de 4 KB na memória virtual que o programa enxerga como contínuos, enquanto as molduras são blocos de 4 KB diretamente na RAM física onde o sistema operacional guarda esses dados, mesmo que fiquem espalhados na memória.

### Anatomia de um Endereço Virtual

Quando um programa lê ou escreve na memória, ele manipula um endereço virtual que precisa ser convertido em um endereço físico na RAM. Como cada página virtual e cada moldura física têm tamanho padrão de 4 KB ($4096\text{ bytes} = 2^{12}\text{ bytes}$), um bloco desse tamanho contém exatamente 4096 posições individuais de bytes, numeradas de `0` até `4095` (ou de `0x000` a `0xFFF` em hexadecimal). Para endereçar qualquer um desses 4096 bytes sem depender de tradução individual para cada um deles, bastam 12 bits, já que $2^{12} = 4096$.

Por causa dessa matemática binária, a **MMU** (*Memory Management Unit*) enxerga todo endereço virtual dividido em duas regiões bem definidas:

$$\text{Endereço Virtual} = \underbrace{\text{VPN (Virtual Page Number)}}_{\text{Bits superiores}} \;\Big\vert{}\; \underbrace{\text{Page Offset (Deslocamento)}}_{\text{12 bits inferiores}}$$

A fatia da direita, formada pelos 12 bits menos significativos, é o Page Offset (deslocamento de página). Ele funciona como a coordenada exata do byte dentro do bloco de 4 KB, contando quantos bytes avançar a partir do início daquela página. Como a moldura física na RAM tem exatamente os mesmos 4096 bytes de tamanho, o deslocamento interno nunca se altera durante a tradução: se um dado está a 74 bytes (`0x04A`) do começo da página virtual, ele também estará a 74 bytes (`0x04A`) do começo da moldura física que abriga aquela página.

Já a fatia da esquerda, composta pelos bits superiores (os bits restantes do endereço virtual após separar os 12 bits de deslocamento), é o VPN (Virtual Page Number, ou número da página virtual). Esse número identifica qual bloco de 4 KB dentro do espaço virtual do processo está sendo acessado naquele momento. Durante a tradução, a MMU usa o VPN para consultar a tabela de páginas do processo e descobrir qual PFN (Physical Frame Number, o número da moldura física na RAM) corresponde àquela página. Em seguida, o hardware simplesmente coloca o PFN no lugar do VPN e mantém os mesmos 12 bits do Page Offset colados ao final, montando assim o endereço físico real que será enviado ao barramento de memória.

## Tabelas de Páginas (Page Tables) e Controle de Acesso

O mapa que associa cada VPN ao seu respectivo PFN é chamado de Tabela de Páginas (Page Table). Essa estrutura fica armazenada na própria memória RAM e é gerenciada exclusivamente pelo Kernel em Ring 0.

Cada linha dessa tabela é uma PTE (Page Table Entry), que ocupa 64 bits (8 bytes) no x86-64. Além do número da moldura física (PFN), a PTE guarda bits de metadados e permissão verificados pelo hardware da MMU a cada acesso à memória:

| Bit / Campo na PTE | Nome | Função no Hardware (MMU) |
| :--- | :--- | :--- |
| P (Bit 0) | Present | 1 se a página está carregada na RAM física; 0 se não está mapeada ou está no disco (dispara Page Fault). |
| R/W (Bit 1) | Read / Write | 0 permite apenas leitura (usado no segmento Text de código); 1 permite leitura e escrita. |
| U/S (Bit 2) | User / Supervisor | 1 acessível em Ring 3; 0 acessível apenas pelo Kernel em Ring 0. |
| A (Bit 5) | Accessed | Marcado como 1 pela CPU sempre que a página é lida ou escrita (ajuda o Kernel a saber quais páginas estão em uso). |
| D (Bit 6) | Dirty | Marcado como 1 pela CPU se a página sofreu escrita (indica que precisa ser salva em disco antes de ser descartada). |
| NX (Bit 63) | No-Execute | Se 1, a CPU recusa executar instruções a partir dessa página (impede que dados na Stack ou Heap sejam executados em ataques de Buffer Overflow). |

### Paginação Multinível

Em arquiteturas modernas de 64 bits (que usam 48 bits efetivos para endereçamento e páginas de 4 KB), cada processo dispõe de um espaço virtual gigantesco com cerca de 68,7 bilhões de páginas possíveis ($2^{36}$). Se o sistema operacional mantivesse uma tabela única e linear mapeando todas essas páginas ao mesmo tempo, seriam necessários 512 GB de RAM apenas para armazenar a tabela de páginas de um único processo, mesmo que ele fosse um programa minúsculo usando apenas 2 MB.

Para evitar esse desperdício absurdo, o hardware organiza o mapeamento em uma árvore hierárquica de 4 níveis (no padrão x86-64): **PML4 $\rightarrow$ PDPT $\rightarrow$ PD $\rightarrow$ PT**. O registrador `CR3` da CPU aponta para o topo dessa árvore (PML4), e os 36 bits do número da página virtual (VPN) são fatiados em quatro índices de 9 bits para navegar de nível em nível até chegar à tabela final (PT), onde fica o endereço da moldura física (PFN). Como cada nível tem 512 entradas de 8 bytes, cada tabela ocupa exatamente uma página de 4 KB. A grande vantagem dessa estrutura é que, se uma região enorme da memória virtual do programa não estiver em uso, o sistema simplesmente marca a entrada superior como ausente (`P = 0`) e não precisa alocar na RAM nenhuma das tabelas dos níveis inferiores para aquela região.

### TLB

Embora a paginação em 4 níveis economize muita memória, ela cria um gargalo severo de desempenho. Sem nenhuma otimização, toda vez que a CPU precisasse ler uma simples variável na RAM, a MMU teria de fazer quatro acessos prévios à memória física apenas para percorrer os níveis da tabela de páginas (*Page Table Walk*) antes de finalmente buscar o dado na quinta viagem.

Para resolver isso, o processador conta com uma memória cache ultrarrápida embutida na própria MMU chamada TLB (Translation Lookaside Buffer), que guarda as traduções mais recentes entre páginas virtuais e molduras físicas. Quando o programa acessa um endereço e a tradução já está na TLB (TLB Hit, o que ocorre na grande maioria das vezes), a MMU resolve o endereço físico em cerca de um ciclo de clock e vai direto ao dado na RAM. Apenas quando a tradução não está na cache (TLB Miss) é que o hardware precisa percorrer os quatro níveis de tabelas na RAM, gravando o resultado na TLB logo em seguida para acelerar os próximos acessos.

## Page Faults
Sempre que um programa tenta acessar um endereço virtual cuja página está marcada como não presente na RAM (`P = 0`) ou tenta realizar uma operação proibida pelos bits de permissão (como escrever em uma área marcada como somente leitura), a MMU interrompe a instrução imediatamente e dispara uma exceção de hardware chamada **Page Fault**. O Kernel assume o controle, lê o registrador `CR2` para descobrir qual endereço exato causou o problema e trata a situação conforme a origem da falha:

- **Minor Page Fault (Alocação sob demanda):** Ocorre quando o programa já reservou aquela faixa de memória (via `malloc()` ou `mmap()`), mas o Kernel ainda não tinha associado uma moldura física a ela para economizar RAM (ou quando a página já está na RAM, mas ainda não foi mapeada na tabela do processo). Ao detectar o primeiro acesso real, o Kernel escolhe uma moldura livre na RAM, atualiza a tabela de páginas e manda a CPU reexecutar a instrução normalmente.
- **Major Page Fault (Paginação em disco / Swap):** Acontece quando a página pertence ao programa, mas havia sido movida temporariamente para o arquivo ou partição de *Swap* no SSD porque a RAM estava cheia. O Kernel suspende a *thread* atual, lê os 4 KB do disco de volta para uma moldura física na RAM, atualiza a tabela e libera a *thread* para continuar.
- **Invalid Page Fault (Violação de acesso):** Ocorre quando o programa tenta acessar um endereço que não faz parte de seu mapa válido (como um ponteiro nulo `0x0`) ou desrespeita permissões de segurança (como tentar alterar código executável ou invadir memória do Kernel). Nesse caso, o sistema operacional encerra o processo imediatamente enviando o sinal `SIGSEGV` (*Segmentation Fault*).

### Isolamento e Otimizações entre Processos

Essa arquitetura de paginação faz com que o isolamento entre programas deixe de depender apenas de verificações de software e passe a ser garantido fisicamente pelo hardware. Como cada processo possui sua própria árvore de tabelas de páginas, basta o Kernel trocar o valor do registrador `CR3` durante uma troca de contexto para que o novo processo enxergue apenas as suas próprias molduras físicas; não existe nenhum caminho nas suas tabelas que permita alcançar a memória privada de outro programa.

Além de isolar, o mecanismo permite economizar RAM de forma inteligente por meio de dois recursos fundamentais. O primeiro é o compartilhamento de bibliotecas dinâmicas: se dezenas de programas usam a mesma biblioteca padrão do sistema (como a `libc.so`), o Kernel mantém apenas uma única cópia dela na RAM física e aponta as tabelas de todos esses processos para as mesmas molduras com permissão de somente leitura (`R/W = 0`). O segundo é o Copy-on-Write (CoW) usado na criação de processos via `fork()`: em vez de duplicar toda a memória do processo pai na hora, o Kernel faz pai e filho apontarem para as mesmas molduras físicas marcadas como somente leitura. Apenas se um dos dois tentar modificar algum dado é que ocorre um *Page Fault*, fazendo o Kernel copiar exclusivamente aquela página de 4 KB afetada para uma nova moldura independente.