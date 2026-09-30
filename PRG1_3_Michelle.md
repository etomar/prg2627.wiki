```` java
import java.util.Scanner;

public class PRG1_3_Michelle
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        double nota1, nota2, nota3;

        System.out.print("Introduce la primera nota: ");
        nota1 = Double.parseDouble(sc.nextLine());

        System.out.print("Introduce la segunda nota: ");
        nota2 = Double.parseDouble(sc.nextLine());

        System.out.print("Introduce la tercera nota: ");
        nota3 = Double.parseDouble(sc.nextLine());

       double media = (nota1 + nota2 + nota3)/3;
        
        System.out.println("La media de las notas " + nota1 + " + " + nota2 + " + " + nota3 + " es igual a=  " + media);
    }
}

````