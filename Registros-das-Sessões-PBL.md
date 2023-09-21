<details>
  <summary>Sessão 20/09</summary>

# Sessão 20/09
## Resumo

| Ideias | Fatos | Questões| Metas | 
|---|---|---|---|
|  |  |  |

## Participantes

</details>

<details>
  <summary>Sessão 13/09</summary>

# Sessão 13/09
## Resumo

| Ideias | Fatos | Questões| Metas | 
|---|---|---|---|
|  |  |  |

## Participantes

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
* [X] É melhor definir equipes separadas ou todo mundo atacando o mesmo
problema?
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
* [ ] Como trabalhar com VGA e True Color para mostrar um bitmap com fundo transparente?

### Metas
|Tipo|Descrição|Prazo|
|-|-|-|
||||
||||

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