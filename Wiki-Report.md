# Taller: Diseño e Implementación de un Controlador de 2 Capas e Integración con el Ecosistema del Internet de las Cosas (IoT)
Felipe Alejandro Mendoza N, Diego Andres Avila C

## Introducción:
En este proyecto, diseñamos e implementamos un controlador de dos capas para la monitorización de la temperatura en tiempo real y la generación de alertas en un ThingSpeak. Una placa Arduino periférica muestrea la temperatura ambiente mediante un sensor LM35 y comunica las lecturas a través de I2C a un microcontrolador ESP32 que actúa como maestro. El ESP32 evalúa la temperatura, enciende un LED cuando se supera el umbral de 30 °C y publica los datos y las alertas en un panel de ThingSpeak para la supervisión remota y el análisis histórico. En este Wiki se describen los componentes de hardware, la arquitectura del sistema, explicaciones detalladas del código y sugerencias para futuras mejoras.

## Materiales y Componentes:
### Hardware:
* Arduino Uno configurado como esclavo I2C (dirección 0x08)
* Sensor de temperatura TMP36 
* Placa de desarrollo ESP32 configurada como maestro I2C
* LED estándar + resistencia de 220 Ω conectada al GPIO 5 de ESP32
* Jumpers
* Protoboard
### Software:
* Arduino IDE (version ≥1.8.x)
* ESP32 Arduino core
* ThingSpeak account (channel ID: 2944346)
* ThingSpeak Arduino library

## Diagrama de actividad:

![Screenshot 2025-05-01 at 5 55 46 PM](https://github.com/user-attachments/assets/25b851f6-64af-4bb3-9f37-369071b7efc0)

## Código del arduino:
```cpp
#include <Wire.h>

#define SLAVE_ADDRESS 0x08
#define SENSOR_PIN A0

void setup() {
  Wire.begin(SLAVE_ADDRESS);
  Wire.onRequest(enviarTemperatura);
  Serial.begin(9600);
}

void loop() {
  // Nada aquí; solo responde cuando el ESP32 lo solicita
  delay(100);
}

void enviarTemperatura() {
  int lectura = analogRead(SENSOR_PIN);

  // Detectar sensor desconectado o lectura errática
  if (lectura < 10 || lectura > 1010) {
    Serial.println("⚠️ Sensor desconectado o lectura fuera de rango.");
    float error = -999.0;  // Código de error (puedes usar cualquier valor especial)
    byte* ptrError = (byte*) &error;
    Wire.write(ptrError, sizeof(error));
    return;
  }

  float voltaje = lectura * (5.0 / 1023.0);
  float temperatura = (voltaje - 0.5) * 100.0; // TMP36
  // float temperatura = voltaje * 100.0; // LM35 (si usas LM35, descomenta esta línea en su lugar)

  Serial.print("🌡️ Temperatura enviada: ");
  Serial.println(temperatura);

  byte* ptr = (byte*) &temperatura;
  Wire.write(ptr, sizeof(temperatura));
}
```
En este código, el Arduino se configura como esclavo I2C en la dirección 0x08 mediante Wire.begin(), y se registra la función enviarTemperatura() como manejador de solicitudes del maestro. En el ciclo principal (loop), el Arduino espera pasivamente, respondiendo solo cuando el ESP32 solicita datos. La función enviarTemperatura() realiza una lectura analógica del sensor LM35 en el pin A0, valida que el valor esté dentro de un rango lógico para detectar desconexiones o lecturas erráticas, y convierte la lectura a voltaje y luego a temperatura en grados Celsius. Si la lectura es inválida, envía un código de error especial; de lo contrario, muestra el valor por serie para depuración y envía el valor de temperatura como un flotante de 4 bytes a través de I2C al maestro.
## Código del ESP32:
```cpp
#include <WiFi.h> 
#include "ThingSpeak.h"
#include <Wire.h>

// Configuración Wi-Fi
const char* ssid = "Daac23";
const char* password = "diegoac23";

// ThingSpeak
unsigned long channelID = 2944346;
const char* writeAPIKey = "ABR2SAAQ45KIKGGN";

// Pines I2C
#define I2C_SDA 21
#define I2C_SCL 22

// LED conectado al pin GPIO 5
#define LED_PIN 5

WiFiClient client;

void setup() {
  Serial.begin(115200);
  
  // Configurar I2C
  Wire.begin(I2C_SDA, I2C_SCL);

  // Configurar pin del LED
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW); // Apagar al inicio

  // Conectar al Wi-Fi
  WiFi.begin(ssid, password);
  Serial.print("Conectando a WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConectado a WiFi");

  // Iniciar ThingSpeak
  ThingSpeak.begin(client);
}

void loop() {
  float temperatura = leerTemperaturaDesdeArduino();

  Serial.print("🌡️ Temperatura recibida: ");
  Serial.println(temperatura);

  // Encender el LED si temperatura > 30 °C
  if (temperatura > 30.0) {
    digitalWrite(LED_PIN, HIGH);
    Serial.println("🚨 ALERTA: Temperatura alta. LED encendido.");
  } else {
    digitalWrite(LED_PIN, LOW);
  }

  // Enviar a ThingSpeak
  ThingSpeak.setField(1, temperatura);
  ThingSpeak.setField(2, (temperatura > 30.0) ? 1 : 0); // campo 2: alerta 1/0

  int x = ThingSpeak.writeFields(channelID, writeAPIKey);
  if (x == 200) {
    Serial.println("✅ Datos enviados a ThingSpeak con éxito.");
  } else {
    Serial.print("❌ Error al enviar: ");
    Serial.println(x);
  }

  delay(15000); // Esperar 15 segundos
}

float leerTemperaturaDesdeArduino() {
  Wire.beginTransmission(0x08); // Dirección del Arduino
  Wire.endTransmission();
  
  Wire.requestFrom(0x08, 4); // Recibir 4 bytes (float)
  byte data[4];
  int i = 0;
  while (Wire.available() && i < 4) {
    data[i++] = Wire.read();
  }

  float temperatura;
  memcpy(&temperatura, data, sizeof(float));
  return temperatura;
}
```
En este código el ESP32 se configura como maestro I2C en los pines 21 (SDA) y 22 (SCL), y establece una conexión Wi-Fi con las credenciales proporcionadas. Tras inicializar la biblioteca ThingSpeak, el bucle principal llama a leerTemperaturaDesdeArduino() para solicitar y recibir un flotante de temperatura desde el Arduino esclavo. Luego, evalúa si la temperatura supera 30°C para encender o apagar un LED , y envía tanto la lectura de temperatura como un indicador de alerta al canal de ThingSpeak. La función leerTemperaturaDesdeArduino() maneja la señalización I2C, lectura de bytes y reconstrucción del valor float, asegurando una transferencia de datos confiable antes de la publicación.

## Conexiones:
| **Componente**               | **Conexión**                  |
|------------------------------|-------------------------------|
| TMP36 VCC                    | Arduino 5V                    |
| TMP36 GND                    | Arduino GND                   |
| TMP36 OUT                    | Arduino A0                    |
| Arduino A4 (SDA)             | ESP32 GPIO 21 (SDA)           |
| Arduino A5 (SCL)             | ESP32 GPIO 22 (SCL)           |
| ESP32 GND                    | Arduino GND (común)           |
| LED ánodo (+, a través de 220Ω)| ESP32 GPIO 5                  |
| LED cátodo (–)               | ESP32 GND                     |

![Screenshot 2025-05-01 at 8 27 27 PM](https://github.com/user-attachments/assets/4ca6959e-bdf7-45ea-918d-8b3a761daacf)

## Pruebas al diseño:
En el estado normal (donde no hay alerta), podemos evidenciar unas temperaturas estables y se registras tanto en el IDE de arduino y que se estan enviando correctamente las mediciones a ThingSpeak. A continuación se muestra el montaje sin ninguna fuente de calor que pueda afectar su estado y las mediciones que se estan realizando y enviando.

![WhatsApp Image 2025-05-02 at 11 33 18 AM](https://github.com/user-attachments/assets/2060e95e-a1c7-473c-8ed1-687f956a7f9d)

![image](https://github.com/user-attachments/assets/d8273a7d-56dd-48fd-b56d-a3a4bd2492ea)

Posteriormente se hace la prueba con un cautin, al acercarcelo al sensor de temperatura, se evidencia el cambio de lectura en el sensor y en el computaror como se puede ver en la imagen. Al llegar a 30 grados centigrados prende el LED y se puede visualizar el ThingSpeak. 

![WhatsApp Image 2025-05-02 at 11 43 25 AM](https://github.com/user-attachments/assets/4d27b075-cf98-4f57-adb1-0234d11a457d)

![image](https://github.com/user-attachments/assets/7d9d63ee-b93b-47a7-965b-279926c01795)

Finalmente cuando se mueve el cautin la lectura de la temperatura dada por el sensor disminuye apagando el led y mostrando en ThingSpeak los resultados con su debido retraso de 15 segundos por medición (al recordar que es el intervalo en el cual ThingSpeak puede recibir los datos):

![image](https://github.com/user-attachments/assets/dfff82ef-be9d-40fa-99b5-d2bd9220a56d)

![image](https://github.com/user-attachments/assets/5ae53ee7-4037-4722-a2b2-f5450274c7d7)


## División del trabajo:
### Trabajo por miembro de equipo:
* Felipe M.: Desarrollo del código de arduino, conexión con el sensor y creación de la Wiki.
* Diego A.: Desarrollo del código del ESP32, conexión final del sistema, creacion del dashboard the ThingSpeak y realización de las pruebas.
### Acta de reuniones:
#### Acta de Reunión 1: Asignación de trabajos
* Fecha: 28 de abril de 2025
* Hora: 2:00 PM
* Ubicación: Salon de clase
* Miembros presentes: Felipe M., Diego A.
* Puntos destacados:
> * Se discutieron las tareas pendientes del proyecto y se acordó cómo distribuir el trabajo entre los miembros.
> * Felipe M.: Desarrollo del código de arduino, conexión con el sensor y creación de la Wiki.
> * Diego A.: Desarrollo del código del ESP32, conexión final del sistema, creacion del dashboard the ThingSpeak y realización de las pruebas.
> * Ambos miembros acordaron avanzar con sus tareas y reportar avances en la siguiente reunión.

#### Acta de Reunión 2: Codificación del Arduino y ESP32
* Fecha: 30 de abril de 2025
* Hora: 1:00 PM
* Ubicación: Salon de clase
* Miembros presentes: Felipe M., Diego A.
* Puntos destacados:
> * Felipe M. realizó el código del Arduino
> * Diego A. realizó el código del ESP32
> * Se realizaron varias pruebas de conectividad, verificando que el código funcionaba correctamente, pero con algunos detalles que aún necesitaban ajustes.

#### Acta de Reunión 3: Cableado y pruebas finales
* Fecha: 1 de mayo de 2025
* Hora: 10:00 AM
* Ubicación: Reunión virtual
* Miembros presentes: Felipe M., Diego A.
* Puntos destacados:
> * Finalización de la Wiki
> * Realización del video
> * Finalización del prototipo


## Conclusiones
Este prototipo demuestra con éxito un sistema de control IoT por capas en el que un esclavo Arduino muestrea y valida los datos de temperatura de forma fiable, y un maestro ESP32 procesa las lecturas para activar una alerta LED local y publicar los datos en un panel ThingSpeak para realizar análisis históricos y en tiempo real. Para mejoras rápidas, se puede implementar una simple suma de comprobación en la comunicación I2C para detectar errores de transmisión, integre notificaciones por SMS o correo electrónico a través de IFTTT para alertas inmediatas y optimice el consumo de energía añadiendo modos de suspensión en el Arduino y ciclos de suspensión profunda en el ESP32.
