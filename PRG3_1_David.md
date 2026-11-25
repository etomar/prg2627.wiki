```java

public class Ejercicio_1
{
    // Atributos

    private double temperatura;


    // Constructores

    public Ejercicio_1()
    {
        temperatura = 0;
    }

    public Ejercicio_1(double t)
    {
        temperatura = t;
    }


    // Métodos

    public double celsiusToFarenheit()
    {
        return temperatura * 9.0 / 5.0 + 32;
    }

    public double farenheitToCelsius()
    {
        return (temperatura - 32) * 5.0 / 9.0;
    }
}