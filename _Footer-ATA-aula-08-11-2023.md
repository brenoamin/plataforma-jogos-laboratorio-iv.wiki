**ATA aula 08/11/2023**

**Realinhar trabalhos e reabalancear as atividades:** Decidido a cada dois dias.

**Gravar reunião?** Não.

**Ideias:**
- Reunião a cada dois dias.
- Sem gravação de reunião.
- Reunião agora em geral, em tratar por grupos, para maior sinergia.
- Unir os grupos de BG e Sprit para finalização, por serem módulos de natureza parecida.
- Organização de pessoas e horário para participação das atividades inter-aulas.
- Quem ficar com a placa e puder, testar o módulo de interrupção para uso do controle.

**Fatos:**
- Faltam 30 dias para entrega. Entrega dia 06/11.
- Processador possui faixas para poder interferir na estrutura de dados (dos sprites e processadores).
- Necessário parar de usar 16 bits antes ().
- Colocar sinal de controle (flag work_progress) em BG e Sprites durante operação. Se o processador precisar fazer algo, precisa verificar o flag.
  - Observação: Necessário parar uma quantidade de bits antes, que é a quantidade que se está trabalhando o "pedaço".

**Processador:**
- Falta controlador de interrupção.
- O foco está sendo aqui: nas tarefas em nível de instrução.
- Pendente algumas conexões com os demais módulos.
- Feito em Assembly.

**Sprites:**
- Sprites já carregados na memória desde o início.

**BG:**
- Possível utilizar aplicativo do Altera para carregamento no FPGA.
- Leitura da SDRAM: Via fopen. Está feito.
- TB do VGA. Está feito.
- Saída de V syn e H sync para o merge está ok.

**Sprites:**
- Fluxo de acordo, porém com falha na competição. Necessário rever o posicionamento.

**Questões:**
**BG:**
- Questão de receber as posições do BG. Sim. Gerou uma nova máquina de estados.
- Entendimento do retorno dos flags para o registrador (flag do conjunto de instruções).

**Processador:**
- Antecipação de resultados ainda não está sendo feita.

**Sprites:**
- Onde ficará o "controlador" da memória, entre as ações solicitadas pelo processador e as realizadas pelo módulo sprites?

**Metas:**

**BG:**
- Refazer o merge de acordo com a máquina nova (recebendo as posições do processador).

**Processador:**
- ULA etapa com maior dificuldade. Sem estimativa de tempo para finalização dos passos.
- Distribuição de horários fixos.

**Sprites:**
- Refazer os módulos considerando os deslocamentos. O encontro do 4 mais altos foram feitos antes.

---