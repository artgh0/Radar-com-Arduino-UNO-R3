Este projeto consiste num sistema de radar automatizado utilizando um Arduino Nano/Uno, um servo motor MG90 para varredura de 15° a 165° e um sensor ultrassónico HC-SR04 para deteção de obstáculos. O sistema possui alertas sonoros e visuais baseados na proximidade de objetos.

---

## Sistema

O radar funciona em dois estados principais baseados numa distância limite de **30 cm**:

* **Área Limpa (Sem obstáculos):** O LED Vermelho permanece aceso e o buzzer fica totalmente em silêncio.
* **Obstáculo Detetado:** O LED Verde acende, o LED Vermelho apaga e o Buzzer dispara um sinal sonoro de 1000Hz para alertar a presença do objeto.

---

## Componentes Utilizados

* 1x Arduino (Uno, Nano ou Pro Mini)
* 1x Sensor Ultrassónico HC-SR04
* 1x Servo Motor MG90 (Engrenagens metálicas)
* 1x LED Difuso Verde
* 1x LED Difuso Vermelho
* 1x Buzzer (Ativo ou Passivo)
* 2x Resistores de **330Ω** ou **160Ω** (Para os LEDs)
* 1x Resistor de **120Ω** (Para o Buzzer)
* 1x Protoboard e Jumpers

---

## Pinagem

### 1. Sensor Ultrassónico (HC-SR04)
* **VCC** ➡️ Pino 5V do Arduino
* **Trig** ➡️ Pino Digital 10 do Arduino
* **Echo** ➡️ Pino Digital 11 do Arduino
* **GND** ➡️ Pino GND do Arduino

### 2. Servo Motor (MG90)
* **Fio Vermelho (VCC)** ➡️ Pino 5V do Arduino *(Nota: Se ocorrerem resets no Arduino, utilizar fonte externa de 5V partilhando o GND)*
* **Fio Marrom/Preto (GND)** ➡️ Pino GND do Arduino
* **Fio Laranja/Amarelo (Sinal)** ➡️ Pino Digital 9 do Arduino

### 3. Alertas Visual e Sonoro (LEDs e Buzzer)
* **LED Verde:** Pino Digital 5 ➡️ Resistor (330Ω ou 160Ω) ➡️ Perna Longa (Anodo) | Perna Curta (Catodo) ➡️ GND
* **LED Vermelho:** Pino Digital 6 ➡️ Resistor (330Ω ou 160Ω) ➡️ Perna Longa (Anodo) | Perna Curta (Catodo) ➡️ GND
* **Buzzer:** Pino Digital 7 ➡️ Resistor (120Ω) ➡️ Perna Positiva (+) | Perna Negativa (-) ➡️ GND

---

## Código Fonte

O código utiliza a biblioteca nativa `Servo.h` para o controlo do ângulo e a função `pulseIn()` para o cálculo preciso do tempo de resposta do sensor.

```cpp
#include <Servo.h>

// Definição dos pinos
const int pinoServo = 9;
const int pinoTrig = 10;
const int pinoEcho = 11;
const int ledVerde = 5;
const int ledVermelho = 6;
const int pinoBuzzer = 7;

// Configurações do Radar
const int distanciaMaxima = 30; // Distância limite para detecção (em centímetros)

Servo meuServo;

void setup() {
  pinMode(pinoTrig, OUTPUT);
  pinMode(pinoEcho, INPUT);
  pinMode(ledVerde, OUTPUT);
  pinMode(ledVermelho, OUTPUT);
  pinMode(pinoBuzzer, OUTPUT);
  
  meuServo.attach(pinoServo);
  Serial.begin(9600);
}

void loop() {
  // Varredura de 15 a 165 graus (Ida)
  for (int angulo = 15; angulo <= 165; angulo++) {  
    meuServo.write(angulo);
    delay(30); 
    
    int distancia = calcularDistancia();
    verificarObstaculo(distancia);
  }
  
  // Varredura de 165 a 15 graus (Volta)
  for (int angulo = 165; angulo >= 15; angulo--) {  
    meuServo.write(angulo);
    delay(30);
    
    int distancia = calcularDistancia();
    verificarObstaculo(distancia);
  }
}

int calcularDistancia() {
  digitalWrite(pinoTrig, LOW); 
  delayMicroseconds(2);
  digitalWrite(pinoTrig, HIGH); 
  delayMicroseconds(10);
  digitalWrite(pinoTrig, LOW);
  
  long duracao = pulseIn(pinoEcho, HIGH);
  int distanciaCm = duracao * 0.034 / 2;
  return distanciaCm;
}

void verificarObstaculo(int distancia) {
  // SE DETECTAR ALGO dentro do limite
  if (distancia > 0 && distancia <= distanciaMaxima) {
    digitalWrite(ledVerde, HIGH);     // Acende o VERDE (Detectou)
    digitalWrite(ledVermelho, LOW);    // Apaga o VERMELHO
    tone(pinoBuzzer, 1000);            // Dispara o Buzzer (1000Hz)
  } 
  // SE NÃO DETECTAR NADA (Área limpa)
  else {
    digitalWrite(ledVerde, LOW);       // Apaga o VERDE
    digitalWrite(ledVermelho, HIGH);   // Acende o VERMELHO
    noTone(pinoBuzzer);                // Desliga o Buzzer
  }
}
