```java

public class Ejercicio_3
{
    // Atributos

    private int numero;


    // Constructores

    public Ejercicio_3()
    {
        numero = 0;
    }

    public Ejercicio_3(int n)
    {
        numero = n;
    }


    // Metodos

    public int doble()
    {
        return numero * 2;
    }

    public int triple()
    {
        return numero * 3;
    }

    public int cuadruple()
    {
        return numero * 4;
    }
}

```

```java

import java.util.Scanner;

public class TestEjercicio_3
{
    public static void main(String[] args)
    {
        // Variable

        int numero;


        // Programa

        Scanner tec = new Scanner(System.in);
        
        do
        {
            System.out.print("Dame un valor: ");
            numero = tec.nextInt();

            Ejercicio_3 num = new Ejercicio_3(numero);

            if (numero > 0)
            {
                System.out.println("Doble del número: " + num.doble()); 
                System.out.println("Triple del número: " + num.triple());
                System.out.println("Cuádruple del número: " + num.cuadruple());
                System.out.println("-------------------------");
            }
        }

        while (numero > 0);

        System.out.println("--- Fin del programa ---");

        tec.close();
        
    }
    
}

```