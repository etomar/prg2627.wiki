```java

import java.util.Scanner;

public class PRG2_12_David 
{
    public static void main(String[] args)
    {

    // Variables

    int dia, mes, año;

    // Programa

    Scanner input = new Scanner(System.in);

    System.out.println("Ingrese el día: ");
    dia = input.nextInt();

    System.out.println("Ingrese el mes en formato numérico: ");
    mes = input.nextInt();

    System.out.println("Ingrese el año: ");
    año = input.nextInt();


    if (mes < 1 || mes > 12 || dia < 1 || dia > 31)
        System.out.println("La fecha introducida no es válida");
    else
    {
        if (mes == 2)
        {
            if ((año % 4 == 0 && año % 100 != 0) || (año % 400 == 0))
            {
                if (dia > 29)
                    System.out.println("La fecha introducida no es válida");
                else
                    System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);
            }
            
            else
            {
                if (dia > 28)
                    System.out.println("La fecha introducida no es válida");
                else
                    System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);
            }
        }

        else if (mes == 4 || mes == 6 || mes == 9 || mes == 11)
        {
            if (dia > 30)
                System.out.println("La fecha introducida no es válida");
            else
                System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);
        }

        else
            System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);

        input.close();
    }

    }

}