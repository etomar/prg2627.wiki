```java

import java.util.Scanner;

public class PRG2_6_David 

{
    public static void main(String[] args) 

    {

    // Variables

    int horas, minutos, segundos, segundo1;


    // Programa

    Scanner input = new Scanner(System.in);

    System.out.println("Dame las horas: ");
    horas = input.nextInt();

    System.out.println("Dame los minutos: ");
    minutos = input.nextInt();

    System.out.println("Dame los segundos: ");
    segundos = input.nextInt();

    segundo1 = segundos + 1;

    if (horas < 0 || horas > 23 || minutos < 0 || minutos > 59 || segundos < 0 || segundos > 59)
        System.out.println("La hora introducida no es válida");

    else
        if (segundo1 == 60)
        {
            segundos = 0;
            minutos = minutos + 1;

            if (minutos == 60)
            {
                minutos = 0;
                horas = horas + 1;

                if (horas == 24)
                    horas = 0;
            }
        
            System.out.println("La hora con un segundo más es: " + horas + ":" + minutos + ":" + segundos);
        }
        
        else
            System.out.println("La hora con un segundo más es: " + horas + ":" + minutos + ":" + segundo1);
    

    input.close();

    }

}