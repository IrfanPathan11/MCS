CS-604-MJP PRACTICAL PROGRAMS

============================================================
SLIP 3 and SLIP 18 (Q.1) - JAVA 1: Weather Station using java.util.Observable
File: WeatherStationDemo.java
============================================================
import java.util.Observable;
import java.util.Observer;
import java.util.Scanner;

class WeatherData extends Observable {
    private float temperature, humidity, pressure;

    public void mesurmentsChanged() {
        setChanged();
        notifyObservers();
    }

    public void setMesurment(float t, float h, float p) {
        temperature = t;
        humidity = h;
        pressure = p;
        mesurmentsChanged();
    }

    public float getTemperature() { return temperature; }
    public float getHumidity() { return humidity; }
    public float getPressure() { return pressure; }
}

class CurrentDisplay implements Observer {
    CurrentDisplay(Observable o) { o.addObserver(this); }

    public void update(Observable o, Object arg) {
        WeatherData w = (WeatherData) o;
        System.out.println("Temperature: " + w.getTemperature() + " C");
        System.out.println("Humidity: " + w.getHumidity() + " %");
        System.out.println("Pressure: " + w.getPressure() + " hPa");
    }
}

public class WeatherStationDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        WeatherData data = new WeatherData();
        new CurrentDisplay(data);
        char ch;
        do {
            System.out.print("Enter temperature, humidity, pressure: ");
            data.setMesurment(sc.nextFloat(), sc.nextFloat(), sc.nextFloat());
            System.out.print("Continue? (y/n): ");
            ch = sc.next().charAt(0);
        } while (ch == 'y' || ch == 'Y');
        sc.close();
    }
}

============================================================
SLIP 12 (Q.1) - JAVA 2: Decorator Pattern (Car)
File: DecoratorDemo.java
============================================================
interface Car {
    void assemble();
}

class BasicCar implements Car {
    public void assemble() {
        System.out.print("Basic Car");
    }
}

class CarDecorator implements Car {
    protected Car car;
    CarDecorator(Car car) { this.car = car; }
    public void assemble() { car.assemble(); }
}

class SportsCar extends CarDecorator {
    SportsCar(Car car) { super(car); }
    public void assemble() {
        super.assemble();
        System.out.print(" + Sports Car features");
    }
}

class LuxuryCar extends CarDecorator {
    LuxuryCar(Car car) { super(car); }
    public void assemble() {
        super.assemble();
        System.out.print(" + Luxury Car features");
    }
}

public class DecoratorDemo {
    public static void main(String[] args) {
        Car sports = new SportsCar(new BasicCar());
        sports.assemble();
        System.out.println();

        Car luxury = new LuxuryCar(new BasicCar());
        luxury.assemble();
        System.out.println();

        Car both = new SportsCar(new LuxuryCar(new BasicCar()));
        both.assemble();
        System.out.println();
    }
}

============================================================
SLIP 16 (Q.1) - JAVA 3: Observer Pattern (Number Conversion)
File: NumberConversionDemo.java
============================================================
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

interface NumberObserver {
    void update(int number);
}

class NumberSubject {
    private List<NumberObserver> observers = new ArrayList<>();

    void attach(NumberObserver o) { observers.add(o); }

    void setNumber(int number) {
        for (NumberObserver o : observers)
            o.update(number);
    }
}

class HexObserver implements NumberObserver {
    public void update(int n) {
        System.out.println("Hexadecimal: " + Integer.toHexString(n).toUpperCase());
    }
}

class OctalObserver implements NumberObserver {
    public void update(int n) {
        System.out.println("Octal: " + Integer.toOctalString(n));
    }
}

class BinaryObserver implements NumberObserver {
    public void update(int n) {
        System.out.println("Binary: " + Integer.toBinaryString(n));
    }
}

public class NumberConversionDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        NumberSubject subject = new NumberSubject();
        subject.attach(new HexObserver());
        subject.attach(new OctalObserver());
        subject.attach(new BinaryObserver());

        while (true) {
            System.out.print("Enter decimal number (-1 to exit): ");
            int n = sc.nextInt();
            if (n == -1) break;
            subject.setNumber(n);
        }
        sc.close();
    }
}

============================================================
SLIP 3 (Q.2) - ARDUINO 1: Vibration Detection (SW-420 sensor)
Wiring: VCC->5V, GND->GND, DO->pin 2, LED->pin 13
============================================================
const int sensorPin = 2;
const int ledPin = 13;

void setup() {
  pinMode(sensorPin, INPUT);
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // SW-420 modules usually give HIGH on vibration
  if (digitalRead(sensorPin) == HIGH) {
    digitalWrite(ledPin, HIGH);
    Serial.println("Vibration detected!");
    delay(500);
  } else {
    digitalWrite(ledPin, LOW);
  }
}

============================================================
SLIP 12 (Q.2) - ARDUINO 2: Sense Available Networks (ESP8266 NodeMCU)
For ESP32, replace ESP8266WiFi.h with WiFi.h
============================================================
#include <ESP8266WiFi.h>

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  WiFi.disconnect();
  delay(100);
}

void loop() {
  Serial.println("Scanning...");
  int n = WiFi.scanNetworks();

  if (n == 0) {
    Serial.println("No networks found");
  } else {
    for (int i = 0; i < n; i++) {
      Serial.print(i + 1);
      Serial.print(". ");
      Serial.print(WiFi.SSID(i));
      Serial.print("  (");
      Serial.print(WiFi.RSSI(i));
      Serial.println(" dBm)");
    }
  }
  delay(5000);
}

============================================================
SLIP 18 (Q.2) - ARDUINO 3: LDR to Vary LED Intensity (Arduino Uno)
Wiring: 5V->LDR->A0, A0->10k resistor->GND,
        pin 9->220 ohm resistor->LED->GND
============================================================
const int ldrPin = A0;
const int ledPin = 9;   // PWM pin

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int value = analogRead(ldrPin);                    // 0-1023
  int brightness = map(value, 0, 1023, 255, 0);      // darker = brighter
  analogWrite(ledPin, brightness);
  Serial.print("LDR: ");
  Serial.print(value);
  Serial.print("  LED: ");
  Serial.println(brightness);
  delay(200);
}

============================================================
SLIP 16 (Q.2) - ARDUINO 4: Connect to Wi-Fi (ESP8266 NodeMCU)
For ESP32, replace ESP8266WiFi.h with WiFi.h
============================================================
#include <ESP8266WiFi.h>

const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  Serial.print("Connecting");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWi-Fi Connected");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());
}

void loop() {
}

