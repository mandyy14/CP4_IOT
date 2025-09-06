# Check Point 4  - Disruptive Architectures  
Semestre 2

NOME:

RM: 



COMO SALVAR O ARQUIVO PARA ENVIAR:
 
 Crie um arquivo compactado, com todos os arquivos (dos tipos '.ino', '.md' e imagem), e o nomeie a compactação usando as instruções a seguir:
  
 Seu primeiro nome, o último nome e o número de registro de aluno, como no exemplo:

    primeiroNome_ultimoNome_NRA.zip (ou rar)




# TEORIA 

## Questão 1 (0,5 ponto)

O que são dispositivos IoT? Explique o conceito básico que deu origem à esta sigla, e fale sobre a relevância no que concerne às questões de energia e memória destes dispositivos.

RESPOSTA:





## Questão 2 (0,5 ponto)

Qual a diferença básica entre microcontroladores e microprocessadores? Fale sobre a arquitetura básica, memória, entradas e saídas. O Arduino, que usamos em nossas aulas, está em qual categoria? 

RESPOSTA:





## Questão 3 (1 ponto)

No nosso hardware, que usamos em nossas aulas, existem portas com saídas/entradas analógicas e digitais. Qual a diferença entre estes dois tipos de saídas/entradas? Explique com base em variáveis discretas e contínuas!

* para lembrar destes tipos de variáveis, lembrem-se dos conceitos de números inteiros e números reais. 

RESPOSTA:





## Questão 4 (1 ponto)

O que são sensores e atuadores? Dê alguns exemplos (2 para cada) e cite em quais tipos de portas estes exemplos devem ser utilizados quando usamos o Arduino como plataforma de projeto.

RESPOSTA:





## Questão 5 (2 pontos)

(0,5)
Qual a finalidade do resistor que conectamos entre a porta/pino 'terra' do Arduino e o terminal 'negativo' do LED? 
RESPOSTA:





Usando a equação V=R*I e os dados a seguir, calcule e responda:

    Dados:
    * Tensão V = 5 Volts;

    * Corrente de acionamento = 20 mA (miliampere) *Lembrem-se que o miliAmpere é: 
        1/1000 Ampere;

    * R é a resistência em Ôhms.


    (1,0)
    ### 4a -> Calcule a resistência para que a corrente não passe desta indicada (20mA)!
    
    RESPOSTA:





    (0,5)
    ### 4b -> O que acontece se eu usar um resistos de 10 Ôhms?
    
    RESPOSTA:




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