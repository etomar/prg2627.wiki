```java

/* cabe recalcar que los dolares que se tratarán son los canadienses */

public class Ejercicio_2
{
    // Atributos
    
    private double cambio;


    // Constructores

    public Ejercicio_2()
    {
        cambio = 1.36;
    }

    public Ejercicio_2(double c)
    {
        cambio = c;
    }


    // Métodos

    public double dolaresToEuros(double dolares)
    {
        return dolares / cambio;
    }

    public double eurosToDolares(double euros)
    {
        return euros * cambio;
    }
}

```

```java

import java.util.Scanner;

public class TestEjercicio_2
{

    public static void main(String[] args)
    {

        // Variables

        int opcion = -1;


        // Programa

        Scanner tec = new Scanner(System.in);

        do
        {
            System.out.println("--- MENÚ DE OPCIONES ---");
            System.out.println("1: Pasar de euros a dólares");
            System.out.println("2: Pasar de dólares a euros");
            System.out.println("0: Finalizar programa");
            System.out.println("---------------");
            System.out.print("Elige una opción: ");
            opcion = tec.nextInt();

            switch (opcion)
            {
                case 1:
                    System.out.print("Dime los euros: ");
                    double euros = tec.nextDouble();

                    Ejercicio_2 d1 = new Ejercicio_2();

                    System.out.println(euros + " euros = " + d1.eurosToDolares(euros) + " dólares.");
                    break;

                case 2:
                    System.out.print("Dime los dólares: ");
                    double dolares = tec.nextDouble();

                    Ejercicio_2 d2 = new Ejercicio_2();

                    System.out.println(dolares + " dólares = " + d2.dolaresToEuros(dolares) + " euros.");
                    break;

                case 0:
                    System.out.println("Finalizando el programa...");
                    break;
            
                default:
                    System.out.println("Opción no valida");
                    break;
            }

        }

        while (opcion != 0);

        tec.close();
            
    }
}

```