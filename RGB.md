Si nos acercamos mucho a nuestra pantalla, veremos que realmente todos los colores está compuestos por píxeles rojos, verdes, y azules. E un led RGB estos tres componentes se unen en uno solo, para que podamos componer cualquier color. Al ser 3 leds, necesitaremos 3 resistencias para protegerlos, siendo la patilla más larga la que irá conectada a tierra (o, si es de ánodo común, al positivo). 

![](https://github.com/JaledMC/Learning-with-Python/blob/master/arduino/wiki_images/rgb.png)

En este programa, iremos cambiando los colores del led de forma aleatoria (con la función random). Hasta ahora, solo podíamos encender o apagar los pines, mandando energía máxima o nula. Nosotros necesitamos un mayor grado de ajuste, pues el color dependerá de la cantidad de energía que demos a cada patilla, y queremos una gran variedad de ellos. Volvemos a necesitar, pues, valores analógicos. Utilizaremos la función analogWrite en cualquiera de los pines 3, 5, 6, 9, 10 u 11, y seleccionamos la cantidad de tensión, un valor entre 0 y 255.

int red = 9;
int blue = 10;
int green = 11;

// the setup routine runs once when you press reset:
void setup() {           	 
  // initialize the digital pin as an output.
  pinMode(red, OUTPUT);	 
  pinMode(green, OUTPUT);
  pinMode(blue, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  //random color
  analogWrite(red, random(255));  
  analogWrite(green, random(255));   
  analogWrite(blue, random(255));   
  delay(1000);           	// wait for a second
}