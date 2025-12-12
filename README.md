o # Arduino_Project
Trabajo de Jose y Javi
Nuestro proyecto se basa en represntar el funcionamiento de una barrera de parking y la luz led que indica si se puede entrar o no al parking dependiendo de la disponibilidad de plazas que haya.
Nuestro proyecto se compone de:
2 leds.
2 motores Servo.
2 pulsador.
2 resistencias de 220 Ohmnios.
El funcionamiento:
Nuestro proyecto consiste en que al darle al pulsador de entrada se activa el motor servo, el cual permanece en 90 grados durante 6 segundos, luego se cierra al repetir este proceso 5 veces, funciona pero a la sexta que le intentas dar no se abre porque en teoria el parking esta lleno, y por tanto se encienda la led roja. No se podra volver a abrir ese motor servo, hasta que el otro motor servo se active y se abra simulando que sale un coche del parking y la led roja se apagara iluminandose la verde, y ya podras accionar el motor Servo pero sabiendo que si le das otra vez no funcionara porque has superado el numero de plazas imganarias de 5 que esta configuarado nuestro Arduino.
