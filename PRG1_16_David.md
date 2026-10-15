```java

import java.util.Scanner;

public class PRG1_16_David
{
    public static void main (String args[]) 
    
    {

    // Variables

    int duracionLlamada;
    double costeLlamada;


    // Programa

    Scanner tec = new Scanner(System.in);

    System.out.println("Dame la duración de la llamada en minutos: ");
    duracionLlamada = tec.nextInt();

    costeLlamada = (duracionLlamada < 3) ? 0.12 : 0.12 + (duracionLlamada - 3) * 0.09;
    
    System.out.printf("El coste de la llamada es: %.2f %s%n", costeLlamada, "euros");

    tec.close();
    
    }
    
}