</details>
  <summary>Sessão 25/10</summary>

# Sessão 25/10

### ATUALIZAÇÕES

**[BACKGROUND]**

* Módulo VGA já foi implementado, os scripts de conversão de imagens já foram feitos e o esquemático do platform design está em andamento.

**[SPRITES]**

* As ideias foram compiladas e organizadas no intuito de começar a modelagem da máquina de estados. O módulo de sprites foi modularizado e foi inicializado os sub-módulos de entrada (conta h_sync), o controlador, ordenador, encontra a linha e encontra camada.

**[PROCESSOR]**

* Foram implementadas algumas operações da ULA e um banco de registradores que já estão conectados. 



### PARA FAZER

**[BACKGROUND]**

* Finalizar o controlador da SDRAM e o Merge.

**[SPRITES]**

* Finalizar a escrita em verilog dos sub-módulos do módulo sprite e interligar todos eles para iniciar o processo de testbench.

**[PROCESSOR]**

* Definir sub-módulos, avaliar um registrador de estados para os registradores, discutir a possibilidade de comunicação com dispositivos de E/S. 



### IDEIAS

**[BACKGROUND]**

* Existe um aplicativo no quartus para gravar a imagem na memória SDRAM. Tem um arquivinho chato que precisa ser mudado para carregar a imagem.

**[SPRITES]**

* Focar na ordenação dos sprites, tentar seguir a sugestão da aula anterior.

**[PROCESSOR]**

* PROCURAR POR SEGA GENESIS MEGA DRIVE CONTROLE FPGA, para decodificar informação e criar a interface para entender as entradas do controle e se comunicar com o processador. É necessário olhar o interfaceamento com o FPGA para quando haver alguma ação de um controle externo haver uma interrupção para que o personagem possa ser movido. Isso pode ser feito por um registrador ou diretamente na memória. O pick manda uma interrupção, analisa a mesma e envia a informação para o processador. O processador executa e empilha a instrução e desvia para uma sub-rotina que trata a leitura da posição de memória/registrador. É possível criar uma função IN/OUT no processador. Universidade de Alberta;
* Utilizar o fowarding para evitar erros do programador.



### IMPORTANTE!!!


	Validar os resultados no Time Analyser e no Multisim para evitar dificuldades nas implementações no FPGA.
	
	É necessário ter 16 pixels antecipados a cada amostragem da imagem no VGA. 
	
	É interessante fazer contadores separados para cada módulo, pra evitar uma temporização errônea. 
	
	É essencial que alguém defina as estruturas primordiais do projeto, como temporização e dados. Fábio ficará responsável por essa tarefa.
	
	É importante começar os testes no FPGA.



### QUESTÕES	

* Como os dados serão configurados?

* Qual a frequência que cada módulo estará operando?


### Grupos
* Time do background (SDRAM e Leitura do bloco RGB)
  * Mauricio
  * Gabriel
  * Yago
  * Vinicius
  * Mauricio T.


* Time do Sprite (Merge em Paralelismo)
  * Elber
  * Matheus
  * João
  * Jeisiane
  * Caique

* Time do Processador
  * Isaac 
  * Leandro
  * Breno
  * Geraldo
  * Fábio
  * Henrique

## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR|Elber Vitor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|SECRETÁRIO|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|
|PARTICIPANTE|Caique Moura Silva|caiquemourasilva@gmail.com|
|PARTICIPANTE|Fábio Barbosa Braga Santana|fabiobrasan@gmail.com|
|PARTICIPANTE|Geraldo Santos de Souza Junior|geraldo.souza@ufba.br|
|PARTICIPANTE|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|PARTICIPANTE|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Maurício dos Santos de Jesus|mauricio_sj@live.com|
|PARTICIPANTE|Maurício Tafarrel|<email>|
|PARTICIPANTE|Yago Cunha Martins Rodrigues|yagocunhamartins@gmail.com|
|PARTICIPANTE|João Rios Costa Silva Júnior|joaorcsj@ufba.br|
|PARTICIPANTE|Gabriel Souza de Andrade|gabriel.andrad4@gmail.com|

</details>










</details>
  <summary>Sessão 11/10</summary>

# Sessão 11/10
## Resumo

### Ideias

**[Sprites]** 

Wagner sugeriu que a linha e a coluna devem estar deslocadas. É preciso estar com 16 pixels de antecedência. Alem disso, é preciso preparar 16 pixels enquanto 16 pixels estão sendo mostrados. Enquanto uma coisa está sendo exibida, a outra está sendo preparada. (16 ou 32, a gente que escolhe, a depender da temporização)

A saída do merge para o VGA tem dois registradores, A e B.  O VGA vai pegar os dados A e exibir os dados do A, depois vai exibir B e assim sucessivamente...

Quem alimenta o A e quem alimenta o B?

* O A é alimentando pelo primeiro registrador do sprites e do background  
* O B é alimentando pelo primeiro registrador do sprites e do background

Sempre vão chegar dois registradores no VGA. Um vai estar sendo lido e o outro vai estar em espera. O que está em espera pode ser sobrescrito. (Estados -> LIDO/ATUALIZADO/LIBERADO PARA ESCRITA)sugeriu explorar a possibilidade usar um clock com 75 MHz.

**[Background]** 

Tanto para o módulo do background, quanto para o módulo do sprites. Ele vai ter que ficar em espera até que o A esteja disponível para receber mais informações. Não tem o que fazer, ele vai ficar em espera.

Uma Flag pode ser utilizada para realizar esse controle de quando a escrita/leitura pode ser feita. Pode ser mais de uma flag, vai depender dos estados possíveis para essa máquina de estado
* O bloco merge decide quem vai para a saída o A ou o B
* O VGA é estúpido, ele pega o que tá na entrada dele e exibe. O dado só precisa ser correto. Pensa numa máquina de estados que trabalha de 32 em 32. De 0 a 15 ela lê dados de A e joga para a saída  De 16 a 31 ela lê dados de B e joga para a saída. Quando ela trocar de registrador A, a gente sabe que o A já está liberado. Processa 16 e trabalha com 32

Esse mesmo sincronismo na inserção de dados tem que ser repetido para outros módulos também. Além do Background, os Sprites também comutam sua saída de A para B. Concretizou os dados no A? Ele vai para B e assim sucessivamente. Não precisa criar um mecanismo muito robusto pra controlar isso. Basta trabalhar com sincronismo, a gente tem tempo de todos os processos.

**[PROCESSOR]** 

Tomando-se como exemplo os registradores R5 e R6, onde nós queremos somar R5 com R6. Na prática eu posso deixar R5 como pendente de execução, assim como R6 pendente de resultado. Nos registradores que não estão sendo operados, eles ficam zerados.

Para criar um pipeline, pode ser criado um contador decrescente. O contador vai informar em que estágio eu posso pegar a informação. O dado pode estar na saída da ULA, MEM_DATA, Entrada do MUX etc. E com um case a gente seleciona de quem a gente lê.
 
É necessário informar uma codificação para ele entender onde ele deve pegar. Além de uma flag para instrução de descarte, basta não mexer na pilha, memória ou write back.

Na coleta do dado de instrução que fica na memória de programa,  considera-se que a memória pode ser indexada a byte, portanto o +4 existe.
*  São 4 leituras.  Mas eu posso fazer uma leitura de 1 a 1;
* A memória por padrão é indexada.

### Fatos

**[Sprites]** 

CMP altera above, equal below

- São 32 níveis de sprites. 
- ID do sprite é o desenho
-  mandou dar um retorno e a pilha tá vazia/pilha cheia/ error é divisão por zero.
- Atribuir OPCODE
- É necessário ter um passo a passo.
- Preciso pensar em algo para já colocar em prática

**[PROCESSOR]**

O Rflag deve fazer operações com 33 bits e observar o bit mais significado

Se ele não é atualizado integralmente. Ele é uma coisa que é resultado de uma sequência de estados. O RFlags é um retrato do resultado de várias instruções



### Questões

**[SPRITES]**

**[BACKGROUND]**

**[PROCESSADOR]**

### Metas

**[SPRITES]**
 * Matheus irá procurar módulos no Plataform Designer que estão prontos e podem ser utilizados para compor o sprite;
 * Elber está tentando redesenhar a máquina de estados considerando paralelismo.

**[BACKGROUND]**
 * Maurício e Vinícius vão utilizar um módulo pronto do Plataform Designer para fazer uma disponibilização do background. [ Wagner] Lembrou que é preciso disponibilizar entradas/saídas para o projeto;
 * Maurício vai comparar o comportamento dos dois módulos e depois vai decidir por qual abordagem seguir;

**[PROCESSADOR]**
* O time do processador essa semana focará no desenvolvimento da arquitetura do processador. O objetivo é criar a arquitetura utilizando como base as instruções, pesquisas dos integrantes do time, detalhamento na folha de projeto e as discussões em sala.

### Grupos
* Time do background (SDRAM e Leitura do bloco RGB)
  * Mauricio
  * Gabriel
  * Yago
  * Vinicius
  * Mauricio T.


* Time do Sprite (Merge em Paralelismo)
  * Elber
  * Matheus
  * João
  * Jeisiane
  * Caique

* Time do Processador
  * Isaac 
  * Leandro
  * Breno
  * Geraldo
  * Fábio
  * Henrique

## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR|Vinícius Reis Ferreira|viniciusrf@ufba.br|
|SECRETÁRIO|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Elber Vitor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|PARTICIPANTE|Caique Moura Silva|caiquemourasilva@gmail.com|
|PARTICIPANTE|Fábio Barbosa Braga Santana|fabiobrasan@gmail.com|
|PARTICIPANTE|Geraldo Santos de Souza Junior|geraldo.souza@ufba.br|
|PARTICIPANTE|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|PARTICIPANTE|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|PARTICIPANTE|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Maurício dos Santos de Jesus|mauricio_sj@live.com|
|PARTICIPANTE|Maurício Tafarrel|<email>|
|PARTICIPANTE|Yago Cunha Martins Rodrigues|yagocunhamartins@gmail.com|
|PARTICIPANTE|João Rios Costa Silva Júnior|joaorcsj@ufba.br|
|PARTICIPANTE|Gabriel Souza de Andrade|gabriel.andrad4@gmail.com|

</details>



</details>
  <summary>Sessão 04/10</summary>

# Sessão 04/10
## Resumo

### Ideias

* [Background] Wagner sugeriu explorar a possibilidade usar um clock com 75 MHz
* [Background] Wagner sugeriu a possibilidade de utilizar a SRAM porque ela é menor, mas é mais rápida. Será que faz sentido?
* [Sprites] Wagner sugeriu -> Primeiro pense em funcionalidade (pense na verificação funcional) e depois pense no paralelismo dessa atividade. Como vai ser feito o tratamento dos sprites? Como vai ser o algoritmo de tratamento dos sprites? 
* [Sprites] [Comparador] Dado a coluna atual do VGA e a linha atual do VGA. Quais são os sprites que estão encaixados na tirinha que no exemplo eram 4 pixels? Há um processo de deslocamento para que se correlacione o display do sprite e o posicionamento da memória
* [Sprites] Essa memória que tem 32 ids, pode ser quebrado em 32 memórias para que o acesso  possa ser feito em paralelo

### Fatos
**SPRITES**
* [Sprites] Relacionar o ID com o posicionamento na memória (SPRITE_POS). Precisamos verificar se um dado sprite está na faixa estabelecida

**BACKGROUND**

**PROCESSADOR**
* Implementar as instruções diretamente no processador é mais rápido do que criar um compilador. Contudo para fazer no processador vai ser mais difícil.


### Questões

**SPRITES**

**BACKGROUND**
* Como carregar as memórias internas na placa?

**PROCESSADOR**

### Metas

**SPRITES**
* Conseguir desenvolver o comparador trabalhado em sala

**BACKGROUND**
 * Vinicius está se preocupando com os atrasos envolvidos no processo de implementação do background. 

**PROCESSADOR**
* O time do processador essa semana focará no desenvolvimento da arquitetura do processador. O objetivo é criar a arquitetura utilizando como base as instruções, pesquisas dos integrantes do time, detalhamento na folha de projeto e as discussões em sala.

### Grupos
* Time do background (SDRAM e Leitura do bloco RGB)
  * Mauricio
  * Gabriel
  * Yago
  * Vinicius
  * Mauricio T.


* Time do Sprite (Merge em Paralelismo)
  * Elber
  * Matheus
  * João
  * Jeisiane
  * Caique

* Time do Processador
  * Isaac 
  * Leandro
  * Breno
  * Geraldo
  * Fábio
  * Henrique

## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|SECRETÁRIO(A)|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Elber Vitor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|PARTICIPANTE|Caique Moura Silva|caiquemourasilva@gmail.com|
|PARTICIPANTE|Fábio Barbosa Braga Santana|fabiobrasan@gmail.com|
|PARTICIPANTE|Geraldo Santos de Souza Junior|geraldo.souza@ufba.br|
|PARTICIPANTE|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|PARTICIPANTE|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Maurício dos Santos de Jesus|mauricio_sj@live.com|
|PARTICIPANTE|Maurício Tafarrel|<email>|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|
|PARTICIPANTE|Yago Cunha Martins Rodrigues|yagocunhamartins@gmail.com|
|PARTICIPANTE|João Rios Costa Silva Júnior|joaorcsj@ufba.br|
|PARTICIPANTE|Gabriel Souza de Andrade|gabriel.andrad4@gmail.com|

</details>

<details>
  <summary>Sessão 27/09</summary>

# Sessão 27/09
## Resumo

### Ideias

* Gravar audio da reuniao pra transcrever

### Fatos
**SPRITES**
* É necessário adaptar a máquina de estados idealizadas para vários sprites (não somente para 1);
* Fatia do vetor de dados utilizando 16 bits

**BACKGROUND**
* Necessario utilizar apenas uma memória.
* Utilização de PLL para divisor de clock para os módulos.
* Modulo MS e Back trabalharem na mesma frequência.
* Merge precisa de coluna para saber qual posição deve e nao deve fazer merge (nao fazer na linha enviada para exibição)

**PROCESSADOR**
* Instruções que permitem trabalhar com cores (?)
* Necessario informar aos modulos de Sprite e Backgroud a posição onde estão.


**GERAL**
* Tamanho interno: 486KB
* Tamanho do programa: 8MB
* Tamanho dos sprits:
* Tamanho do Backgroud:
* Tamanho SDRAM: 64MB
* Tamanho SRAM: 2MB
* Tamanho Flash: 2MB


### Questões

**SPRITES**
* Avaliar se a memória do FPGA é suficiente ou se será necessario utilizar SDRAM ou SRAM
* O principal problema é a ordenação do nível das camadas dos sprites. É necessário que exista algum hardware paralelo para realizar o merge do dos sprites antes de fazer o merge com o background
* Como armazenar os metadados de ancora e prioridade?

**BACKGROUND**
* Qual o tamanho do vetor de pixels (fatias) de comunicação entre os módulos? Decidido ser 16 bits.
* Qual velocidade da SDRAM? (Implica o tamanho da palavra) Chegou em 480 ns em 50MHz.
* Rever cálculo com equipe de vga e tempo por pixel. Chegou em 640 ns.

**PROCESSADOR**
* Em qual clock irá trabalhar? (implica em mais uma saida do PLL)
* Como utilizar as informações de vsync e hsync para encontarmos a posição da imagem? (Pode ser que seja de outro módulo)
* Como guardar as informações do programa, que será carregada pelo processador?


### Metas

**GERAL**
* Começar a utilizar o PD

**SPRITES**
* Estrutura em para comparação em paralelo

**BACKGROUND**
* Olhas as documentações do Nios (recomendação para o grupo background)
* Exibição do VGA
* Acesso da SDRAM

**PROCESSADOR**
* Essa semana irá focar no background

### Grupos
* Time do background (SDRAM e Leitura do bloco RGB)
  * Mauricio
  * Gabriel
  * Yago
  * Vinicius
  * Mauricio T.


* Time do Sprite (Merge em Paralelismo)
  * Elber
  * Matheus
  * João
  * Jeisiane
  * Caique

* Time do Processador
  * Isaac 
  * Leandro
  * Breno
  * Geraldo
  * Fábio
  * Henrique

## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|SECRETÁRIO(A)|Elber Vitor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|PARTICIPANTE|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Caique Moura Silva|caiquemourasilva@gmail.com|
|PARTICIPANTE|Fábio Barbosa Braga Santana|fabiobrasan@gmail.com|
|PARTICIPANTE|Geraldo Santos de Souza Junior|geraldo.souza@ufba.br|
|PARTICIPANTE|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|PARTICIPANTE|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Maurício dos Santos de Jesus|mauricio_sj@live.com|
|PARTICIPANTE|Maurício Tafarrel|<email>|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|



</details>


***
<details>
  <summary>Sessão 20/09</summary>

# Sessão 20/09
## Resumo

### Ideias
* Usar memória de Vídeo para gerenciar as cores dos pixels
* Entre exibir cada linha ou cada sprite, a melhor abordagem pensada foi que, a cada pulso de clock, gerar os sprites, um
por vez.
* ![modelo inicial no quadro ](https://drive.google.com/file/d/1Y97PHZE3iA3a6zt9PxEBdZYMjNckJiAB/view?usp=sharing)
* Time do background
  * Mauricio
  * Gabriel
  * Yago
  * Vinicius

* Time do Sprite
  * Elber
  * Matheus
  * João
  * Jeisiane
* Time do Processador
  * Isaac
  * Leandro
  * Breno
  * Geraldo
  * Fábio
  * Henrique

### Fatos
* Temos no máximo 33 camadas (background + 32 camadas de sprites – SPRITE_LEVEL – 1 por camada, para permitir colisão). Pelo menos as 4 primeiras camadas que têm sprites (as 4 mais próximas do usuário).

### Questões
* Sem Questões

### Metas
* Sem Metas


## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR|Elber Vitor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|SECRETÁRIO(A)|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|PARTICIPANTE|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Gabriel Souza de Andrade|gabriel.andrad4@gmail.com|
|PARTICIPANTE|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|PARTICIPANTE|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|João Rios Costa Silva Júnior|joaorcsj@ufba.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Maurício dos Santos de Jesus|mauricio_sj@live.com|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|
|PARTICIPANTE|Yago Cunha Martins Rodrigues|yagocunhamartins@gmail.com|


</details>


***

<details>
  <summary>Sessão 13/09</summary>

# Sessão 13/09
## Resumo

### Ideias
* Usar como base o trabalho de LAB 1 para fazer a parte do VGA
* ~Construir board no repositório para atribuir as tasks relativas ao trabalho~
* ~Dividir em equipes por módulos proporcionalmente à complexidade~
* Criar uma tarefa para destrinchar cada ponto sobre o que vai ser passado e o que vai ser retornado em cada função

### Fatos
* 24 bits de cores (RGB) por pixel (16x16 sprites) por sprite
* A colisão pode ser feita em diferentes camadas
* O sprite precisa de um ponto de referência para se verificar a posição e saber se ele está no limite da tela ou da imagem de fundo.
* Para conhecer a sobreposição, é necessário identificar as sequências de pixels do fundo para cada aresta do sprite, para não precisar de conhecer todo o fundo. A identificação dos RGB de cada pixel do fundo em que o sprite está deve ter uma tolerância
* É preciso ter uma spritesheets e imagem de fundo para testar o desenvolvimento no final.
* As imagens serão alocadas em espaços de Memória diferentes
* Considerando o barramento compartilhado do Platform designer, a exibição de imagem é prioritária.
* Precisamos deixar possível utilizar E/S para áudio e controle

### Questões
* [X] Quanto de memória puxa cada sprite? Quanto por todo o conjunto? 
> * 128MB (32MBx32b) SDRAM, 2MB (1MB 16bits) SRAM, Flash (8MB (4MBx16b). O platform designer permite usar todas via barramento.
* [X] Qual a quantidade de camadas para utilizar?
> * Precisa ler o módulo 3 direitinho
* [X] Como garantir que os módulos serão compatíveis no final, ao integrar todos eles?
> * Precisa ler o módulo 3 direitinho
* [X] Como trabalhar com VGA e True Color para mostrar um bitmap com fundo transparente?
> * Usar um detector de cor “Se transparente, exibir a cor dacamada abaixo”. Precisamos uma estrutura de comparadores de cor paralelos (sobre a discussão  de se cada sprite exibe a cor de baixo na área transparente, ou se enquanto é transparente, olha o de baixo, senão é sprite embaixo ou background)
* [X] Como saber a tolerância dos pixels?
>  O programador define
* [ ] Qual o retorno da coordenada do sprite? A cor imediatamente abaixo ou a do fundo?

### Metas
|Status|Tipo|Descrição|Prazo|
|-|-|-|-|
|Em Andamento|CURTA|Trazer as respostas para todas as dúvidas na próxima sessão|20/09|
|Em Andamento|CURTA|Todos devem assistir às aulas 1 a 3 do moodle sobre platform designer até a próxima aula|20/09|
|Em Andamento|CURTA|Todos devem se familiarizar com o Github Projects|20/09|
|Concluída|CURTA|Criar no Projects do Github os Projetos dos módulos 1, 2 e 3 e, a partir das atas de PBL, montar lá as tarefas (Matheus, Geraldo, Breno) -https://github.com/brenoamin/plataforma-jogos-laboratorio-iv|20/09|
|Em Andamento|CURTA|Elaborar primeiro Cronograma|20/09|
|Em Andamento|CURTA|Entender os métodos de endereçamento (a registrador, imediato e base-deslocamento)|20/09|

## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR(A)|Geraldo Santos de Souza Júnior|geraldo.souza@ufba.br|
|SECRETÁRIO(A)|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|PARTICIPANTE|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Caique Moura Silva|caiquemourasilva@gmail.com|
|PARTICIPANTE|Elber Vitor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|PARTICIPANTE|Fábio Barbosa Braga Santana|fabiobrasan@gmail.com|
|PARTICIPANTE|Gabriel Souza de Andrade|gabriel.andrad4@gmail.com|
|PARTICIPANTE|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|
|PARTICIPANTE|Yago Cunha Martins Rodrigues|yagocunhamartins@gmail.com|

</details>


***


<details>
  <summary>Sessão 06/09</summary>

# Sessão 06/09
## Resumo

### Ideias
* É necessário verificar no manual da DE2-115 como trabalhar com VGA
* Aplicação de Test Driven Development (TDD) na implementação para facilitar os testes no final
* Rever pasta modelsim para entender melhor módulos 1 e 2 https://github.com/ericksuzart/FPGA- Genius/tree/master
* Criar repositório Git para os códigos a serem implementados

### Fatos
* O primeiro módulo é tratado para armazenar e exibir imagens de fundo
* As imagens de fundo (background, cenário) devem ser maiores do que a tela 9VGA, 640*480), podendo ser scroll vertical, horizontal ou em área Ex: 3x3. Mais exemplos: mario anda para esquerda ou direita, corrida anda para frente e a tela desce, link anda para todas as direções.
* O posicionamento da imagem está descrito nos últimos 3 itens da descrição do módulo 1
* É possível criar nossos próprios módulos no Platform Designer
* True color é assim: https://pt.wikipedia.org/wiki/Truecolor
* Os módulos serão componentes no platform designer

### Questões
* [X] O jogo teste deve ser especificamente sobre o pong? 
> * Não necessariamente. O jogo não deve ser o foco
* [X] É melhor definir equipes separadas ou todo mundo atacando o mesmo problema?
> * Dividindo de acordo com os módulos e suas dificuldades 
* [X] Como seria feito o processamento da imagem? Seriam todos os sprites em 16x16? 
> * Sim, pois é possível utilizar uma cor como transparência (ex: rosa -#FF00FF)
* [ ] Como garantir que os módulos serão compatíveis no final, ao integrar todos eles?
* [X] Como detectar a colisão?
> * Sobreposição de imagens, verificando a posição vertical e horizontal da imagem considerando os 16x16 (TODO O SPRITE, para simplificar o desenvolvimento, ou seja, a HITBOX TEM O MESMO TAMANHO DO SPRITE).
* [X] Como trabalhar com VGA considerando as dimensões e resolução da tela, bem como os aspectos técnicos?
> * Respondido no FATO 2
* [X] Precisamos implementar as 3 formas de disposição da imagem de fundo?
> * Precisamos implementar, mas não precisamos usar na nossa aplicação
* [ ] Como trabalhar com VGA e True Color para mostrar um bitmap com fundo transparente? ![spritesheet megaman](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/e2a832eb-3515-4067-87ee-da3b9abacbcd/deut2b8-433cbf4e-8bab-40c7-8b85-fdd9ab846bc2.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiJcL2ZcL2UyYTgzMmViLTM1MTUtNDA2Ny04N2VlLWRhM2I5YWJhY2JjZFwvZGV1dDJiOC00MzNjYmY0ZS04YmFiLTQwYzctOGI4NS1mZGQ5YWI4NDZiYzIucG5nIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.jeU2dcE3q2SPHavtkBtCvPkrHa82ZLYfp4aL_FC-oMM)

### Metas
|Status|Tipo|Descrição|Prazo|
|-|-|-|-|
|Em Andamento|CURTA|Trazer as respostas para todas as dúvidas na próxima sessão|13/09|
|Em Andamento|CURTA|Todos devem assistir às aulas 1 e 2 do moodle sobre platform designer até a próxima aula|13/09|
|Em Andamento|CURTA|Responder a como implementar o Módulo 1|13/09|
|Em Andamento|CURTA|Elaborar primeiro Cronograma|20/09|
|Em Andamento|CURTA|Criar repositório e compartilhar pelos e-mails informados para a turma - https://github.com/brenoamin/plataforma-jogos-laboratorio-iv|13/09|

## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR(A)|Elber Victor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|SECRETÁRIO(A)|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|PARTICIPANTE|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Caique Moura Silva|caiquemourasilva@gmail.com|
|PARTICIPANTE|Fábio Barbosa Braga Santana|fabiobrasan@gmail.com|
|PARTICIPANTE|Gabriel Souza de Andrade|gabriel.andrad4@gmail.com|
|PARTICIPANTE|Geraldo Santos de Souza Junior|geraldo.souza@ufba.br|
|PARTICIPANTE|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|PARTICIPANTE|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|Joao Rios Costa Silva Junior|joaorcsj@ufba.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|

</details>


<details>
  <summary>Sessão 09/11</summary>

# Sessão 09/11
## Resumo

### Ideias

* Realinhar trabalhos e reabalancear as atividades:
* Reunião a cada dois dias. Sem gravação.
* Reunião agora em geral, em tratar por grupos, para maior sinergia.
* Unir os grupos de BG e Sprit para finalização, por serem módulos de natureza parecida.
* Organização de pessoas e horário para participação das atividades inter-aulas.
* Quem ficar com a placa e puder, testar o módulo de interrupção para uso do controle.

### Fatos
* Faltam 30 dias para entrega. Entrega dia 06/12.
* Processador possui faixas de tempo para poder interferir na estrutura de dados (dos sprites e processadores). A faixa de tempo é quando não há escrita na tela (área visivel). Necessário parar de usar 16 bits antes, quantidade que se está trabalhando o "pedaço".
* Colocar sinal de controle (flag work_progress) em BG e Sprites durante operação. Se o processador precisar fazer algo, precisa verificar o flag. 

**Processador**
* Falta controlador de interrupção.
* O foco está sendo aqui: nas tarefas em nível de instrução.
* Pendente algumas conexões com os demais módulos.
* Feito em Assembly.

**Sprites**
* Sprites já carregados na memória desde o início.

**BG**
* Possível utilizar aplicativo do Altera para carregamento no FPGA.
* Leitura da SDRAM: Via fopen. Está feito.
* TB do VGA. Está feito.
* Saída de V syn e H sync para o merge está ok.

**Sprites:**
* Fluxo de acordo, porém com falha na concepção. Necessário rever o posicionamento do ponto de escrita dentro do sprit antes de trazer os 6 da camada mais alta.

### Questões:
**BG:**
* Questão de receber as posições do BG. Sim. Gerou uma nova máquina de estados.
* Entendimento do retorno dos flags para o registrador (flag do conjunto de instruções).

**Processador:**
* Antecipação de resultados ainda não está sendo feita.

**Sprites:**
* Onde ficará o "controlador" da memória, entre as ações solicitadas pelo processador e as realizadas pelo módulo sprites?

### Metas

**BG:**
* Refazer o merge de acordo com a máquina nova (recebendo as posições do processador).

**Processador:**
* ULA etapa com maior dificuldade. Sem estimativa de tempo para finalização dos passos.
* Distribuição de horários fixos para cumprimento das atividades.

**Sprites:**
* Refazer os módulos considerando os deslocamentos. O encontro do 4 mais altos foi feito antes.
* Já trabalhar com os sprits na memória


## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR(A)|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|SECRETÁRIO(A)|Elber Victor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|PARTICIPANTE|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Caique Moura Silva|caiquemourasilva@gmail.com|
|PARTICIPANTE|Fábio Barbosa Braga Santana|fabiobrasan@gmail.com|
|PARTICIPANTE|Geraldo Santos de Souza Junior|geraldo.souza@ufba.br|
|PARTICIPANTE|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|Joao Rios Costa Silva Junior|joaorcsj@ufba.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Maurício dos Santos de Jesus|mauricio_sj@live.com|
|PARTICIPANTE|Maurício Tafarrel|<email>|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|
|PARTICIPANTE|Yago Cunha Martins Rodrigues|yagocunhamartins@gmail.com|

</details>

<details>
  <summary>Sessão 23/11</summary>



### Adicionar ao Diagrama:
- Flag do VGA para o merge sinalizando qual registrador está sendo exibido (Vinicius).
- Saída H-vsync no módulo de interface VGA para suspender o processador (Mauricio).

---



## Sprites:

### Fatos:
- Carregamento da imagem em formato .mif.
- Coordenadas dos sprites para fornecer os perímetros (pixels).
- Estimativa de tempo de processamento dos sprites.

### Sugestão do Professor:
- Utilizar registradores em vez de memória para os sprites.
- Instanciar registradores como sprites, com atenção à flag de controle.

### Quando:
- No merge, espera-se receber a cada bit um pixel da imagem e do background.
- Identificar se a posição faz parte do perímetro do sprite.
- Variável para controlar qual sprite está sendo lido; salvar transparência se parte do sprite está fora da tela.

## Background:

### Leitura da SDRAM:
- Atraso de nanosegundos; sugestão de buffer antes da SDRAM e transmissão para o merge.

### Dúvida:
- Colisão refere-se à sobreposição do sprite com o background.
- Conhecimento do contorno do sprite para saber o que está embaixo dele.

### Comunicação:
- Processador precisa comunicar o platform design.



### Adicionar ao Diagrama:
- Flag do VGA para o merge sinalizando qual registrador está sendo exibido (Vinicius).
- Saída H-vsync no módulo de interface VGA para suspender o processador (Mauricio).

## Processador:

### Tarefas:
- Divisão de tarefas remanescentes.
- Conclusão da parte da pilha; métodos de alto nível antes dos de baixo nível.
- Possibilidade de finalização em uma semana.
- Geração de interrupção pelo próprio processador; rotinas na memória de programa.

## Controle:

### Definições:
- Conjunto de interrupções para o controle.
- Início do controle remoto na semana de 22/11/2023.
- Determinação das interrupções necessárias para o processador no controle.
- Desvio para sub-rotina com chegada de interrupção do controle.

### Sugestão do Professor:
- Cuidado na integração de módulos; criar bloco de memória de dados do processador.
- Controle da mudança de lugar do sprite pelo controle, gerando e interpretando interrupções.

## Prazo:

- Entrega até 13/12.
- Relatório separado por módulos.
- Finalização em duas semanas, até 06/12.
## Presentes

| Papel | Nome| Email |
|-|-|-|
|COORDENADOR|Matheus Oliver de Carvalho Cerqueira|matheus.oliver@ufba.br|
|SECRETÁRIO(A)|Jeisiane Macedo da Silva|jeisianemacedo@yahoo.com.br|
|PARTICIPANTE|Elber Vitor Gonzaga Cerqueira|elbervitor.gc@gmail.com|
|PARTICIPANTE|Breno Amin Matos Gomes|brenomatos125@gmail.com|
|PARTICIPANTE|Gabriel Souza de Andrade|gabriel.andrad4@gmail.com|
|PARTICIPANTE|Isaac Pereira da Conceição Araújo|isaacpca@ufba.br|
|PARTICIPANTE|João Rios Costa Silva Júnior|joaorcsj@ufba.br|
|PARTICIPANTE|Leandro dos Santos Gama|leandro.gama@ufba.br|
|PARTICIPANTE|Luís Henrique Spínola das Neves|neveshenrique00@gmail.com|
|PARTICIPANTE|Maurício dos Santos de Jesus|mauricio_sj@live.com|
|PARTICIPANTE|Vinícius Reis Ferreira|viniciusrf@ufba.br|
|PARTICIPANTE|Yago Cunha Martins Rodrigues|yagocunhamartins@gmail.com|

</details>

---