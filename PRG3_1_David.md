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

```

```java

import java.util.Scanner;

public class TestEjercicio_1
{
    public static void main(String[] args)
    {
        int opcion;
        double temperatura;

        Scanner tec = new Scanner(System.in);

        do
        {
            System.out.println("\n----- Conversión de temperatura -----");
            System.out.println("1: Pasar a Farenheit.");
            System.out.println("2: Pasar a Celsius.");
            System.out.println("0: Finalizar");

            opcion = tec.nextInt();

            switch (opcion)
            {
                case 1:
                    System.out.print("Introduce la temperatura Celsius: ");
                    temperatura = tec.nextDouble();

                    Ejercicio_1 c = new Ejercicio_1(temperatura);

                    System.out.println("Celsius a Farenheit: " + c.celsiusToFarenheit());
                    break;

                case 2:
                    System.out.print("Introduce la temperatura Farenheit: ");
                    temperatura = tec.nextDouble();

                    Ejercicio_1 f = new Ejercicio_1(temperatura);

                    System.out.println("Farenheit a Celsius: " + f.farenheitToCelsius());
                    break;

                case 0:
                    System.out.println("Finalizando programa...");
                    break;

                default:
                    System.out.println("Valor no válido.");
            }
        }
        while (opcion != 0);

        tec.close();
    }
}

```