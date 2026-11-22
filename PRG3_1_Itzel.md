```java
package Itzel;

// Clase que convierte grados Celsius a Fahrenheit y viceversa.
public class Temperatura {

    public double celsiusToFarenheit(double c) {
        return c * 9 / 5 + 32;
    }

    public double farenheitToCelsius(double f) {
        return (f - 32) * 5 / 9;
    }
}

// Clase de prueba
class TestTemperatura {
    public static void main(String[] args) {
        Temperatura t = new Temperatura();

        System.out.println("0 ºC   = " + t.celsiusToFarenheit(0) + " ºF");
        System.out.println("100 ºC = " + t.celsiusToFarenheit(100) + " ºF");
        System.out.println("32 ºF  = " + t.farenheitToCelsius(32) + " ºC");
        System.out.println("212 ºF = " + t.farenheitToCelsius(212) + " ºC");
    }
}