```java

import java.util.Scanner;

public class PRG2_15_David
{
    public static void main(String[] args)
    {
        // Variables

        double nota_1, nota_2, nota_3, nota_recup, nota_suf, nota_final, media;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce la nota del primer trimestre: ");
        nota_1 = tec.nextDouble();

        System.out.println("Introduce la nota del segundo trimestre: ");
        nota_2 = tec.nextDouble();

        System.out.println("Introduce la nota del tercer trimestre: ");
        nota_3 = tec.nextDouble();

        if (nota_1 < 0 || nota_1 > 10 || nota_2 < 0 || nota_2 > 10 || nota_3 < 0 || nota_3 > 10)
        {
            System.out.println("Error: Las notas deben estar entre 0 y 10.");
        }

        else
        {
            if ((nota_1 < 5 && nota_2 < 5) || (nota_1 < 5 && nota_3 < 5) || (nota_2 < 5 && nota_3 < 5))
            {
                System.out.println("Has suspendido más de una evaluación. Introduce la nota de suficiencia: ");
                nota_suf = tec.nextDouble();

                if (nota_suf < 0 || nota_suf > 10)
                {
                    System.out.println("Error: La nota de suficiencia debe estar entre 0 y 10.");
                }

                else
                {
                    System.out.println("Tu nota final de suficiencia es: " + nota_suf);
                }
            }

            else if (nota_1 < 5 || nota_2 < 5 || nota_3 < 5)
            {
                System.out.println("Has suspendido una de las 3 evaluaciones. Introduce la nota de recuperación: ");
                nota_recup = tec.nextDouble();

                if (nota_recup < 0 || nota_recup > 10)
                {
                    System.out.println("Error: La nota de recuperación debe estar entre 0 y 10.");
                }

                else
                {
                    if (nota_recup >= 5 && nota_recup < 8)
                    {
                        nota_final = 5;
                    }
                    else if (nota_recup >= 8 && nota_recup <= 10)
                    {
                        nota_final = 6;
                    }
                    else
                    {
                        nota_final = 4;
                    }

                    System.out.println("Tu nota final es: " + nota_final);
                }
            }

            else
            {
                media = (nota_1 + nota_2 + nota_3) / 3;
                System.out.println("Has aprobado el curso. Tu nota final es: " + media);
            }
        }

            tec.close();
    }
}