El sensor ultrasonidos es muy usado en muchas aplicaciones (los radares los utilizan), y permite medir la distancia a la que se encuentran los objetos en frente suyo (es un sensor bastante selectivo, su ángulo de visión son unos 30º).
Para conseguirlo, al igual que los murciélagos, emite un tono, inaudible para nosotros, y comienza a contar el tiempo que tarda en volver el eco. 
Cuándo regresa la onda de sonido, el cronómetro se detiene. Conociendo la velocidad del  sonido en el aire, y el tiempo que ha tardado, podemos obtener la distancia hasta el objeto.
Es importante saber:
	El sensor tiene una distancia máxima y mínima. Si le situamos un objeto de golpe más cerca del límite, las medidas serán confusas y sin sentido, ya que la onda vuelve al sensor antes de que se haya procesado bien todas las órdenes.
	Este sensor es muy selectivo. El objeto tiene que estar enfrente de él. Si está más arriba, abajo, o a los lados, es posible que en no lo detecte.
	Si la superficie contra la que choca la onda está inclinada o tiene muchos picos, es posible que no sea detectado el objeto, pues el ángulo de choque desvía el rebote de la onda en otra dirección que no es la de vuelta. Esta técnica era usada en la guerra, para darle forma a los aviones y hacerlos invisibles a los radares enemigos.

Para poder usar el sensor, basta con conectar el positivo y negativo a las alimentaciones Vcc y GND del arduino, y los pines ECHO (el que recibe el sonido), y TRIGGER (el que lo emite), a dos pines cualquiera del arduino. Con este código podemos ver la distancia en pantalla con el monitor serie.



![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/ultrasound.png)






//variables necesarias para la medida
long TP_init(int trigger_pin, int echo_pin);
long Distance(int trigger_pin, int echo_pin);
 int distancia=0; //Variable para guardar la distancia
void setup()
{
  pinMode( 11 , INPUT );		//Pines del ECHO y TRIGGER
  pinMode( 12 , OUTPUT );
  Serial.begin(9600);
}

void loop()
{
distancia=Distance(12,11); 	//medimos la distancia
Serial.println(distancia);	//la imprimimos en pantalla
delay(100);
}



/***   Funcion de distancia   ***/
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