```java
import java.util.Scanner;
public class SumaMedia4Enteros {
    public static void main (String args[]){
        Scanner tec = new Scanner(System.in);

    System.out.println("Pon la primera nota");
    double nota1 = tec.nextDouble();

    System.out.println("Pon la segunda nota");
    double nota2 = tec.nextDouble();

    System.out.println("Pon la tercera nota");
    double nota3 = tec.nextDouble();

    System.out.println("Pon la cuarta nota");
    double nota4 = tec.nextDouble();

    double suma = nota1 + nota2 + nota3 + nota4;
    double media = suma / 4;

    System.out.println("La suma de las notas da " + suma + " y la nota media es " + media);
    }
}
```