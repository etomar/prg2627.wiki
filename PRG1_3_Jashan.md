```Java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        
        Scanner teclado = new Scanner(System.in);
        
        double nota1, nota2, nota3, notaMedia;
        
        System.out.print("Introduce la primera nota: ");
        nota1 = teclado.nextDouble();
        
        System.out.print("Introduce la segunda nota: ");
        nota2 = teclado.nextDouble();
        
        System.out.print("Introduce la tercera nota: ");
        nota3 = teclado.nextDouble();
        
        // Calculamos la media (la suma va entre paréntesis)
        notaMedia = (nota1 + nota2 + nota3) / 3;
        
        System.out.println("La nota media es: " + notaMedia);
        
        teclado.close(); // Cerrado correctamente al final
    }
}
```