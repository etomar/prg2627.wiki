```java
public class Temperatura {
    public double celsiusToFarenheit(double c) {
        return (c * 9 / 5) + 32;
    }

    public double farenheitToCelsius(double f) {
        return (f - 32) * 5 / 9;
    }
}
 
public class test_Temperatura {
    public static void main(String[] args) {
        Temperatura temp = new Temperatura();
        System.out.println("25 ºC a Fahrenheit: " + temp.celsiusToFarenheit(25));
        System.out.println("77 ºF a Celsius: " + temp.farenheitToCelsius(77));
    }
}

```