# Robodex
Integrante: Arantza Ramos
/*
  Base Pista B - Seguidor de línea simple con 3 sensores IR
*/
int IR_L = 7, IR_C = 12, IR_R = 2;
int motorPWM1 = 3;
int motorPWM2 = 6;
int motorA1 = 4, motorA2 = 5;
int motorB1 = 8, motorB2 = 9;



void setup() {
  Serial.begin(9600);
  pinMode(motorPWM1,OUTPUT); pinMode(motorPWM2,OUTPUT);
  pinMode(motorA1,OUTPUT); pinMode(motorA2,OUTPUT);
  pinMode(motorB1,OUTPUT); pinMode(motorB2,OUTPUT);
  pinMode(IR_L,INPUT); pinMode(IR_C,INPUT); pinMode(IR_R,INPUT);
}
void adelante() {
  analogWrite(motorPWM1, 200); analogWrite(motorPWM2, 200);
  digitalWrite(motorA1,HIGH); digitalWrite(motorA2,LOW);
  digitalWrite(motorB1,HIGH); digitalWrite(motorB2,LOW);
}
void izquierda() {
  analogWrite(motorPWM1, 200); analogWrite(motorPWM2, 200);
  digitalWrite(motorA1,LOW); digitalWrite(motorA2,HIGH);
  digitalWrite(motorB1,HIGH); digitalWrite(motorB2,LOW);
}
void derecha() {
  analogWrite(motorPWM1, 200); analogWrite(motorPWM2, 200);
  digitalWrite(motorA1,HIGH); digitalWrite(motorA2,LOW);
  digitalWrite(motorB1,LOW); digitalWrite(motorB2,HIGH);
}
void parar() {
  analogWrite(motorPWM1, 0); analogWrite(motorPWM2, 0);
  digitalWrite(motorA1,LOW); digitalWrite(motorA2,LOW);
  digitalWrite(motorB1,LOW); digitalWrite(motorB2,LOW);
}

void loop() {
  int L = digitalRead(IR_L);
  int C = digitalRead(IR_C);
  int R = digitalRead(IR_R);

  // Mostrar lecturas de sensores
  Serial.print("L: "); Serial.print(L);
  Serial.print("  C: "); Serial.print(C);
  Serial.print("  R: "); Serial.print(R);
  Serial.print("  ->  ");

  // Línea negra = 1 / Fondo blanco = 0
  if (C == 1 && L == 0 && R == 0) {
    adelante();
    Serial.println("Adelante");
  } 
  else if (L == 1 && C == 0 && R == 0) {
    izquierda();
    Serial.println("Izquierda");
  } 
  else if (R == 1 && C == 0 && L == 0) {
    derecha();
    Serial.println("Derecha");
  } 
  else if (L == 1 && C == 1 && R == 0) {
    izquierda();
    Serial.println("Izquierda (centro-izq)");
  } 
  else if (R == 1 && C == 1 && L == 0) {
    derecha();
    Serial.println("Derecha (centro-der)");
  } 
  else if (L == 0 && C == 0 && R == 0) {
    parar();
    Serial.println("Parar (todo blanco)");
  } 
  else {
    adelante();
    Serial.println("Adelante (indefinido)");
  }

  delay(150); // Pequeño retardo para leer cómodamente en el monitor serial
}
