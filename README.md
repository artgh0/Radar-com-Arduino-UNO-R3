#  Radar Ultrassônico Automatizado com Arduino

Sistema de radar automatizado desenvolvido com Arduino, utilizando um servo motor MG90 para realizar uma varredura angular de 15° a 165° e um sensor ultrassônico HC-SR04 para detecção de obstáculos em tempo real. O sistema conta com sinalização visual (LEDs) e sonora (buzzer) para indicar a presença ou ausência de objetos dentro do alcance definido.



##  Sumário

- [Objetivo](#-objetivo)
- [Funcionamento do Sistema](#-funcionamento-do-sistema)
- [Componentes Utilizados](#️-componentes-utilizados)
- [Esquema de Ligações](#-esquema-de-ligações-pinagem)
- [Código Fonte](#-código-fonte)
- [Testes e Resultados](#-testes-e-resultados)
- [Possíveis Melhorias](#-possíveis-melhorias)
- [Autor](#-autor)



##  Objetivo

Projetar e implementar um sistema de detecção de obstáculos baseado em varredura angular, similar a um radar, capaz de identificar objetos dentro de uma distância limite pré-definida e sinalizar essa detecção ao usuário por meio de LEDs e um alerta sonoro.



## Funcionamento do Sistema

O radar opera em dois estados principais, definidos por uma distância limite de **30 cm**:

| Estado | LED Verde | LED Vermelho | Buzzer |
|---|---|---|---|
| **Área limpa** (sem obstáculos) | Apagado | Aceso | Silencioso |
| **Obstáculo detectado** | Aceso | Apagado | Ativo (1000 Hz) |

O servo motor realiza uma varredura contínua de 15° a 165° e de volta, e a cada passo angular o sensor HC-SR04 mede a distância até o objeto mais próximo naquela direção, atualizando os alertas em tempo real.

---

## Componentes Utilizados

| Componente | Quantidade |
|---|---|
| Arduino (Uno, Nano ou Pro Mini) | 1 |
| Sensor Ultrassônico HC-SR04 | 1 |
| Servo Motor MG90 (engrenagens metálicas) | 1 |
| LED Difuso Verde | 1 |
| LED Difuso Vermelho | 1 |
| Buzzer (ativo ou passivo) | 1 |
| Resistor 330Ω ou 160Ω (LEDs) | 2 |
| Resistor 120Ω (Buzzer) | 1 |
| Protoboard e Jumpers | conforme necessário |



##  Esquema de Ligações (Pinagem)

### 1. Sensor Ultrassônico (HC-SR04)
- **VCC** → 5V do Arduino
- **Trig** → Pino Digital 10
- **Echo** → Pino Digital 11
- **GND** → GND do Arduino

### 2. Servo Motor (MG90)
- **Fio Vermelho (VCC)** → 5V do Arduino *(caso o Arduino sofra resets, utilizar fonte externa de 5V compartilhando o GND com o Arduino)*
- **Fio Marrom/Preto (GND)** → GND do Arduino
- **Fio Laranja/Amarelo (Sinal)** → Pino Digital 9

### 3. Alertas Visual e Sonoro
- **LED Verde:** Pino Digital 5 → Resistor (330Ω ou 160Ω) → Anodo | Catodo → GND
- **LED Vermelho:** Pino Digital 6 → Resistor (330Ω ou 160Ω) → Anodo | Catodo → GND
- **Buzzer:** Pino Digital 7 → Resistor (120Ω) → Terminal (+) | Terminal (−) → GND




## 💻 Código Fonte

O firmware utiliza a biblioteca `Servo.h` para controle angular e a função `pulseIn()` para calcular o tempo de eco do sensor ultrassônico, convertendo-o em distância.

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
  // Varredura de 15 a 165 graus (ida)
  for (int angulo = 15; angulo <= 165; angulo++) {
    meuServo.write(angulo);
    delay(30);

    int distancia = calcularDistancia();
    verificarObstaculo(distancia);
  }

  // Varredura de 165 a 15 graus (volta)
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
    digitalWrite(ledVerde, HIGH);      // Acende o VERDE (detectou)
    digitalWrite(ledVermelho, LOW);    // Apaga o VERMELHO
    tone(pinoBuzzer, 1000);            // Dispara o buzzer (1000Hz)
  }
  // SE NÃO DETECTAR NADA (área limpa)
  else {
    digitalWrite(ledVerde, LOW);       // Apaga o VERDE
    digitalWrite(ledVermelho, HIGH);   // Acende o VERMELHO
    noTone(pinoBuzzer);                // Desliga o buzzer
  }
}
```

---




## 👤 Autor

Projeto desenvolvido por **[seu nome]** para a disciplina **SSC0180 — [nome da disciplina]**, ICMC-USP.
