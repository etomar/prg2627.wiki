```Java
import java.util.Scanner;

public class PRG2_12_Javi 
{
    public static void main(String[] args)
    {
    
    int dia, mes, año;

    Scanner input = new Scanner(System.in);

    System.out.println("Escribe el día en formato numérico: ");
    dia = input.nextInt();

    System.out.println("Escribe el mes en formato numérico: ");
    mes = input.nextInt();

    System.out.println("Escribe el año en formato numérico: ");
    año = input.nextInt();

/*
    if (mes < 1 || mes > 12 || dia < 1 || dia > 31)
        System.out.println("La fecha introducida no es válida");
    else
    { 
        if (mes == 2)
        {   
            if ((año % 4 == 0 && año % 100 != 0) || (año % 400 == 0))
                if (dia > 29)
                    System.out.println("La fecha introducida no es válida");
                else
                    System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);
            else
                if (dia > 28)
                    System.out.println("La fecha introducida no es válida");
                else
                    System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);
        }
        else
            System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);   
    }
        */
     //  validaFecha(dia,mes, año);
     String message =  validaFecha(dia,mes, año); 
     System.out.println(message);

    }  //fin main

  /*  public static void validaFecha(int dia, int mes, int año){
            if (mes < 1 || mes > 12 || dia < 1 || dia > 31)
            System.out.println("La fecha introducida no es válida");
        else
        { 
            if (mes == 2)
            {   
                if ((año % 4 == 0 && año % 100 != 0) || (año % 400 == 0))
                    if (dia > 29)
                        System.out.println("La fecha introducida no es válida");
                    else
                        System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);
                else
                    if (dia > 28)
                        System.out.println("La fecha introducida no es válida");
                    else
                        System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);
            }
            else
                System.out.println("La fecha introducida es: " + dia + "/" + mes + "/" + año);   
        }
    }*/
    public static String validaFecha(int dia, int mes, int año){
        String message = "hola";
            if (mes < 1 || mes > 12 || dia < 1 || dia > 31)
            message="La fecha introducida no es válida";
        else
        { 
            if (mes == 2)
            {   
                if ((año % 4 == 0 && año % 100 != 0) || (año % 400 == 0))
                    if (dia > 29)
                        message="La fecha introducida no es válida";
                    else
                        message="La fecha introducida es: " + dia + "/" + mes + "/" + año;
                else
                    if (dia > 28)
                        message="La fecha introducida no es válida";
                    else
                        message="La fecha introducida es: " + dia + "/" + mes + "/" + año;
            }
            else
                message="La fecha introducida es: " + dia + "/" + mes + "/" + año;   
        }
        return message;
    }
}

   

