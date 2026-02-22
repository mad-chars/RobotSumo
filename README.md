# RobotSumo
Proyecto de robot sumo autónomo con 4 motores DC controlados mediante 2 drivers L298N y sensores infrarrojos + ultrasónico.

Plataforma utilizada: Arduino Uno

🔋 Alimentación

Se utilizaron las siguientes baterías:

🔹 2 baterías de 3.7V (Li-ion)

Conectadas en serie → 7.4V para motores (L298N)

🔹 1 batería cuadrada de 9V

Para alimentación del Arduino

Distribución:

7.4V → Drivers L298N (motores)

9V → Arduino

GND común entre todos los sistemas

🔌 Configuración de Pines
🔹 Sensores
Componente	Pin
IR Izquierdo	A0
IR Derecho	A1
Ultrasónico TRIG	A2
Ultrasónico ECHO	A3
🔹 L298N #1 – Driver Frontal
Función	Pin Arduino
IN1	D7
IN2	D4
ENA	D5 (PWM)
IN3	D3
IN4	D2
ENB	D6 (PWM)
🔹 L298N #2 – Driver Trasero
Función	Pin Arduino
IN1	D12
IN2	D13
ENA	D9 (PWM)
IN3	D11
IN4	D8
ENB	D10 (PWM
