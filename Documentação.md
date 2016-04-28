Nesta página encontram-se informações da documentação técnica do projeto.

### MIT AppInventor Bluetooth Teste
Foi criada uma pequena aplicação com o MIT AppInventor para testar a comunicação BlueTooth com o Arduino. O Objetivo é testar se as funções do Arduino estão respondendo as mensagens enviadas via BlueTooh.

Basta realizar o download do arquivo .aia, e abrir no MIT AppInventor (appinventor.mit.edu)

![](https://github.com/ferauche/RoboAlegria/blob/master/images/pgm_aia.jpeg)

A aplicação possui um botão para realizar a conexão Bluetooth, e 4 botões para testar as funcionalidades (Alegre, Triste, Levantar o Braço e Abaixar o Braço)

![](https://github.com/ferauche/RoboAlegria/blob/master/images/layout_aia.jpeg)

### Arduino
As funções atuais do Arduino permitem comandar os olhos de maneira stand alone, sem receber os comandos via BlueTooth.

Foram utilizadas duas matriz de leds 8x8 com o CI MAX7219.

A programação utilizou a biblioteca LedControl.h disponível em: https://github.com/wayoda/LedControl

Não é necessário baixar a biblioteca, a mesma já se encontra dentro do diretório ./RoboAlegria/arduino/LedControl

Basta adicionar esse diretório na console da IDE Arduino através do Menu Sketch -> Import Library -> Add Library

Depois abrir o arquivo ./RoboAlegria/arduino/olhos/olhos.ino

As representações dos olhos foram colocadas em matrizes de bytes:

    `byte neutral[8] = {B01111110,
                        B11111111,
                        B11111111,
                        B11100111,
                        B11100111,
                        B11111111,
                        B11111111,
                        B01111110};

A função **display(byte data[])** que recebe como parâmetro a matriz de uma representação, e faz a matriz acender:

    void display(byte data[]) {
        for(int i=0;i<8;i++) {
            lc.setColumn(0,i,data[i]);
            lc.setColumn(1,i,data[i]);
        }
    }


Aparência de como fica o resultado final ligando somente os olhos

![](https://github.com/ferauche/RoboAlegria/blob/master/images/robot_eye.jpg)

O Robô possui também a utilização de dois servos motores para simularem dois braços. 
Foi utilizado um módulo Bluetooth HC-06 para fazer a comunicação do Arduino com o Android.


#### Lista de Componentes
* 1x Arduino Uno
* 5x Matriz de Leds max7219
* 1x Módulo Bluetooth HC-06
* 2x Servos 9g SG-90

#### Esquema de ligações 

![](https://cloud.githubusercontent.com/assets/18287667/14768930/013e02d0-0a24-11e6-96e4-ad4b586fff65.png)