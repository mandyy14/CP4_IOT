# Check Point 4  - Disruptive Architectures  
Semestre 2

NOME: Amanda Mesquita Cirino da Silva

RM: 559177



COMO SALVAR O ARQUIVO PARA ENVIAR:
 
 Crie um arquivo compactado, com todos os arquivos (dos tipos '.ino', '.md' e imagem), e o nomeie a compactação usando as instruções a seguir:
  
 Seu primeiro nome, o último nome e o número de registro de aluno, como no exemplo:

    primeiroNome_ultimoNome_NRA.zip (ou rar)




# TEORIA 

## Questão 1 (0,5 ponto)

O que são dispositivos IoT? Explique o conceito básico que deu origem à esta sigla, e fale sobre a relevância no que concerne às questões de energia e memória destes dispositivos.

RESPOSTA:
Dispositivos IoT são aparelhos conectados à internet,sensores, câmeras e outros objetos do dia a dia. Eles foram pensados para serem pequenos e eficientes, por isso usam pouca memória e consomem pouca energia, já que muitos funcionam com bateria e precisam durar bastante tempo.



## Questão 2 (0,5 ponto)

Qual a diferença básica entre microcontroladores e microprocessadores? Fale sobre a arquitetura básica, memória, entradas e saídas. O Arduino, que usamos em nossas aulas, está em qual categoria? 

RESPOSTA:
O microprocessador é só o processador, ele precisa de memória, entradas e saídas externas para funcionar. Já o microcontrolador é mais completo, ele tem o processador, a memória e as entradas/saidas dentro de um mesmo chip. O Arduino que usamos é um microcontrolador, porque já vem preparado para ligar em sensores e atuadores direto.



## Questão 3 (1 ponto)

No nosso hardware, que usamos em nossas aulas, existem portas com saídas/entradas analógicas e digitais. Qual a diferença entre estes dois tipos de saídas/entradas? Explique com base em variáveis discretas e contínuas!

* para lembrar destes tipos de variáveis, lembrem-se dos conceitos de números inteiros e números reais. 

RESPOSTA:
As portas digitais trabalham só com dois estados: ligado/desligado (0 ou 1). Já as portas analógicas conseguem medir valores que variam dentro de uma faixa, como de 0 a 5 volts. É como comparar números inteiros (digital) com números reais (analógico).
Um botão por exemplo é digital (ou está apertado ou não), já um sensor de temperatura é analógico, porque a leitura varia de acordo com a temperatura.




## Questão 4 (1 ponto)

O que são sensores e atuadores? Dê alguns exemplos (2 para cada) e cite em quais tipos de portas estes exemplos devem ser utilizados quando usamos o Arduino como plataforma de projeto.

RESPOSTA:
Sensores: pegam informações do ambiente. Ex: sensor de temperatura (analógico), sensor de luminosidade (analógico).

Atuadores: fazem uma ação no mundo real. Ex: LED (digital), motor (digital).
No Arduino, sensores que variam valores usamos nas portas analógicas, e atuadores ou sensores de “ligado/desligado” usamos nas digitais.




## Questão 5 (2 pontos)

(0,5)
Qual a finalidade do resistor que conectamos entre a porta/pino 'terra' do Arduino e o terminal 'negativo' do LED? 
RESPOSTA:
O resistor serve para limitar a corrente que passa pelo LED. Sem ele, a corrente seria muito alta e o LED poderia queimar.




Usando a equação V=R*I e os dados a seguir, calcule e responda:

    Dados:
    * Tensão V = 5 Volts;

    * Corrente de acionamento = 20 mA (miliampere) *Lembrem-se que o miliAmpere é: 
        1/1000 Ampere;

    * R é a resistência em Ôhms.


    (1,0)
    ### 4a -> Calcule a resistência para que a corrente não passe desta indicada (20mA)!
    
    RESPOSTA:
    A resistência certa para não passar de 20 mA é 250




    (0,5)
    ### 4b -> O que acontece se eu usar um resistos de 10 Ôhms?
    
    RESPOSTA:
    A corrente vai ficar muito alta (cerca de 500 mA), o LED vai queimar e pode até danificar o Arduino.



# PRATICA

Questões 6 a 8 devem ser implementadas, no Arduino IDE e TinkerCad, com as entreguas sugeridas abaixo:


## Questão 6  (1 ponto)

No modelo de firmware que utilizamos no arduíno, temos duas funções que 'nascem' prontas ao criarmos um novo programa nesta IDE. Qual é a utilidade destas funções no uso do equipamento, e qual a sequência e tempo ded execução destas funções? 

* Escreva esta resposta como comentário no programa criado no Arduino IDE!!

* Nomeie o programa como leds_6e7_CP_Seunome_Seusobrenome.ino




## Questão 7 (2 pontos)

Programa led, para criar no Arduino IDE:

    (0,5)
    ### 7a -> No mesmo programa do exercício anterior, crie duas varíáveis, do tipo inteiro, que usaremos como 'ponteiros' para para as portas digitais 2 e 4 do nosso Arduíno (ledVermelho e ledAmarelo), **e na função correspondente do nosso firmware**, inicialize estas portas como 'SAÍDAS'.

    (0,5)
    ### 7b -> Agora, **na outra função correspondente do nosso firmware**, crie uma rotina que acenda os dois leds, mantendo-os acesos por 1 segundo, e depois apagando-os por mais 1 segundo.

    (1,0)
    ### 7c -> Crie o circuito no simulador de sua preferência, (Fritzing, TinkerCad ...) e insira uma imagem dele na entrega.

    * Para isso pode fazer um print da tela, ou exportar como imagem, a parti do simulador utilizado!!

    * salve a imagem como leds_6e7_CP_Seunome_Seusobrenome_IMG.extenssaoDoArquivo



## Questão 8 (2 pontos)

Programa leds, para criar no Arduino IDE, e usar um simulador só para montar o circuito:

Crie um programa e o nomeie como leds_8_CP_Seunome_Seusobrenome.ino

    (1,0)
    ### 8a -> Crie duas varíáveis, do tipo inteiro, que usaremos como 'ponteiros' para para as portas digitais 2, 4 e 6 do nosso Arduíno (ledVermelho, ledAmarelo, ledAzul), **e na função correspondente do nosso firmware**, inicialize estas portas como 'SAÍDAS', e **na outra função correspondente do nosso firmware**, crie uma rotina que acenda os três leds, na sequência abaixo:

        1. ledAmarelo;
        2. ledVermelho;
        3. ledAzul.
    
    * Cada led deve ser mantido aceso por 0,7 segundo quando então o próximo passo da rotina é executado.



    (1,0)
    ### 8b -> Crie o circuito no simulador de sua preferência, (Fritzing, TinkerCad ...) e insira uma imagem dele na entrega.

    * Para isso pode fazer um print da tela, ou exportar como imagem, a parti do simulador utilizado!!

    * salve a imagem como leds_8_CP_Seunome_Seusobrenome_IMG.extenssaoDoArquivo


!!! Salvem todos os arquivos na mesma pasta e para entregar façam a compactação com o nome que está descrito no topo desta instrução !!!