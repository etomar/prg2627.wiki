````java
import java.util.Scanner;

public class PRG1_6 
{
    private static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) 
    {
        double radio;

        System.out.print("Ingrese el radio de la esfera: ");
        radio = sc.nextDouble();
        
        double volumen = (4.0 /3.0) * Math.PI * Math.pow(radio, 3);
        double area = 4.0 * Math.PI * Math.pow(radio, 2);

        System.out.printf("El volumen de la esfera es: " + volumen + "\nEl área de la esfera es: " + area);
    }
}