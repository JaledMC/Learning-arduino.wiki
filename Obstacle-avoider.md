Cuando la distancia del objeto al robot sea mayor que 30 centímetros, girará. En caso contrario, seguirá hacia adelante.

int distancia=0;		//declaramos la variable donde se guardara la distancia
//Variables necesarias para emdir distancia
long TP_init(int trigger_pin, int echo_pin);
long Distance(int trigger_pin, int echo_pin);

void setup()
{
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
  delay(2000);
  pinMode( 11 , INPUT );    	//pines ECHO y TRIGGER
  pinMode( 12 , OUTPUT );
}

void loop()
{
	distancia=Distance(12,11);
	if (distancia > 30) {
  	 	adelante();
 	}
else{
  		derecha();
 	}
}

/***   Funcion   ***/
long TP_init(int trigger_pin, int echo_pin)
{
  digitalWrite(trigger_pin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigger_pin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigger_pin, LOW);
  long microseconds = pulseIn(echo_pin ,HIGH);
  return microseconds;
}
long Distance(int trigger_pin, int echo_pin)
{
  long microseconds = TP_init(trigger_pin, echo_pin);
  long distance;
  distance = microseconds/29/2;
  if (distance == 0){
	distance = 999;
  }
  return distance;
}

void derecha() {
   digitalWrite(4, HIGH);
   digitalWrite(5, LOW);
   digitalWrite(6, LOW);
   digitalWrite(7, HIGH);
}

void adelante() {
   digitalWrite(4, HIGH);
   digitalWrite(5, LOW);
   digitalWrite(6, HIGH);
   digitalWrite(7, LOW);
}
