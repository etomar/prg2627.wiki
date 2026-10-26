´´´java

import java.util.Scanner;

public class PRG2_28_David
{
    public static void main(String[] args)
    {

        // Variables

        double nota = 0;
        int contador= 0;
        double suma = 0;
        double media;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce una nota (número negativo pata finalizar)");
        nota = tec.nextDouble();
        
        while(nota >= 0)
        {
            contador++;
            suma = suma + nota;

            System.out.println("Introduce otra nota (número negativo pata finalizar)");
            nota = tec.nextDouble();
        }

        media = suma/contador;

        if(contador > 0)
            System.out.println("La media de las notas introducidas es: " + media);
        else
            System.out.println("No hay media que calcular");

        tec.close();

    }
    
}