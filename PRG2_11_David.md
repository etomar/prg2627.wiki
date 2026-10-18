```java

import java.util.Scanner;

public class PRG2_11_David
{
    public static void main(String[] args)
    {
        // Variables

        int mes;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Ingrese el mes en formato numérico: ");
        mes = tec.nextInt();
        
        switch (mes)
        {
            case 1:
                System.out.println("Enero");
                break;
            case 2:
                System.out.println("Febrero");
                break;
            case 3:
                System.out.println("Marzo");
                break;
            case 4:
                System.out.println("Abril");
                break;
            case 5:
                System.out.println("Mayo");
                break;
            case 6:
                System.out.println("Junio");
                break;
            case 7:
                System.out.println("Julio");
                break;
            case 8:
                System.out.println("Agosto");
                break;
            case 9:
                System.out.println("Septiembre");
                break;
            case 10:
                System.out.println("Octubre");
                break;
            case 11:
                System.out.println("Noviembre");
                break;
            case 12:
                System.out.println("Diciembre");
                break;
            default:
                System.out.println("El numero introducido no se corresponde a ningún mes del año.");
        }

        tec.close();

    }
}