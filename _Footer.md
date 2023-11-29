<details>
  <summary><strong>Sessão dia 22/11/2023:</strong></summary>

  ## Adicionar ao Diagrama:
  - Flag do VGA para o merge sinalizando qual registrador está sendo exibido (Vinicius).
  - Saída H-vsync no módulo de interface VGA para suspender o processador (Mauricio).

</details>

---

# Resumo da Reunião - Sessão 09/11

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

