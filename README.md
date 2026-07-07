# 🚨 Sensor de Movimento com Arduino (PIR + Buzzer)

Projeto simples de eletrônica embarcada: um sistema de detecção de movimento usando sensor PIR, Arduino Uno e buzzer, alimentado por bateria 9V (funciona sem estar conectado ao PC).

## 📋 Sobre o projeto

Sistema autônomo de alarme por movimento. O sensor PIR (infravermelho passivo) detecta presença/movimento na área e aciona um buzzer sonoro imediatamente. Todo o circuito roda de forma independente, alimentado por bateria, sem necessidade de computador após a gravação do código.

## 🛠️ Componentes utilizados

- Arduino Uno
- Sensor de movimento PIR (Flying-Fish)
- Buzzer
- Bateria 9V + conector jack
- Protoboard e jumpers

## 🔌 Esquema de ligação

| Sensor PIR | Arduino |
|------------|---------|
| VCC        | 5V      |
| OUT        | Pino 2  |
| GND        | GND     |

| Buzzer          | Arduino |
|-----------------|---------|
| + (perna maior) | Pino 8  |
| − (perna menor) | GND     |

## 💻 Código

```cpp
const int pinoPIR = 2;
const int pinoBuzzer = 8;

int estadoPIR = LOW;

void setup() {
  pinMode(pinoPIR, INPUT);
  pinMode(pinoBuzzer, OUTPUT);
  Serial.begin(9600);
  Serial.println("Calibrando PIR...");
  delay(30000); // tempo de calibração do sensor
  Serial.println("Pronto! Monitorando movimento.");
}

void loop() {
  estadoPIR = digitalRead(pinoPIR);

  if (estadoPIR == HIGH) {
    digitalWrite(pinoBuzzer, HIGH);
    Serial.println("Movimento detectado!");
  } else {
    digitalWrite(pinoBuzzer, LOW);
  }

  delay(100);
}
```

## ⚙️ Como funciona

1. Ao ligar, o sensor PIR passa por um período de calibração de ~30 segundos (necessário para estabilizar a leitura infravermelha do ambiente).
2. Após calibrado, o Arduino monitora continuamente a saída digital do PIR.
3. Ao detectar movimento, o buzzer é acionado instantaneamente.
4. O sistema funciona de forma independente do computador, alimentado apenas pela bateria 9V conectada ao jack de energia do Arduino.

## 🎯 Aprendizados

- Configuração do ambiente Arduino IDE e resolução de problemas comuns de driver USB (CH340) e conexão serial.
- Leitura de sensores digitais (`digitalRead`) e controle de saídas (`digitalWrite`).
- Uso do Monitor Serial para debug em tempo real.
- Alimentação autônoma de projetos embarcados via bateria.

## 🚀 Possíveis expansões

- Substituir o buzzer por um relé para acionar cargas maiores (lâmpada, sirene).
- Registrar horário das detecções com módulo RTC.
- Enviar notificações via módulo ESP-01 (Wi-Fi).

---

Projeto desenvolvido como parte dos meus estudos em Engenharia de Computação (UNIFATEC).
