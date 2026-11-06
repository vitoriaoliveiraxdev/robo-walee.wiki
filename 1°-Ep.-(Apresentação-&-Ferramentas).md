**Welcome to the robo-walee wiki!**

**Ferramentas; **
Arduino Uno
Sonsor HC-SR04
<img width="2268" height="3024" alt="IMG_3627 (1)" src="https://github.com/user-attachments/assets/78c58fce-a8d6-480f-a367-e9386b45076c" />

Jumpers coloridos
Cabo USB

**Parte 1**

Funcionamento do Sonar.

**Código**
/** Robô Walee desvia obstáculos - Sensor HC-SRO4

 @authors Vitória, Augusto, Julio e Paulo. 
 @version 1.0
 @link https://github.com/vitoriaoliveiraxdev/robo-walee.git
 
*/

// Define os pinos (sem ponto e virgula)
#define echo 12  // Recebe o pulso
#define trig 13  // envia o pulso


void setup() {
  pinMode(11, OUTPUT);  // LED (provisório)
  pinMode(trig, OUTPUT);
  pinMode(echo, INPUT);
  Serial.begin(9600);  // Teste do sonar (provisório)
}

void loop() {
  // executa a função ping (dispara o pulso) e guarda na variavel distancia
  int distancia = ping();
  Serial.print(distancia);
  Serial.println("cm");

  //logica principal
  if (distancia < 15) {
    digitalWrite(11, HIGH);
  } else {
    digitalWrite(11, LOW);
  }

  delay(60); //60ms entre leituras para evita
<img width="290" height="386" alt="IMG_3627 (1) (1)" src="https://github.com/user-attachments/assets/92569de0-8a31-407f-a543-ab8c1406b182" />
r eco residual

<img width="2268" height="3024" alt="IMG_3627 (1)" src="https://github.com/user-attachments/assets/4eada7c8-f4dc-41ed-be39-697aa84fe566" />

}

// Função para ler o sensor e retornar o valor em cm.

int ping() {
  // iniciar o trig desligado
  digitalWrite(trig, LOW);
  delayMicroseconds(2);
  // enviar pulso de 10 microsegundos
  digitalWrite(trig, HIGH);
  delayMicroseconds(10);
  digitalWrite(trig, LOW);
  // ler o tempo de deração (retorno) no echo
  long duracao = pulseIn(echo, HIGH);
  // converter para centímetros
  int distancia = duracao / 58.0;
  // retorna o valor da distância em cm
  return distancia;
}
 

Informações relevantes;

Int = Varíavel.
Hashtag = Define os pinos de saída. 
Echo = Recebe Pulso. 
Trig = Envia o puslo.
**Nesse caso fizemos com o LED, caso a distancia entre o obstaculo seja menor que 15cm, a luz vermelha acende**