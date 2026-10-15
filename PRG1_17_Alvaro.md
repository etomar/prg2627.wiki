```java
import java.util.Scanner;
public class SumaMedia4Enteros {
    public static void main (String args[]){
        Scanner tec = new Scanner(System.in);

    System.out.println("Pon la primera nota");
    int nota1 = tec.nextInt();

    System.out.println("Pon la segunda nota");
    int nota2 = tec.nextInt();

    System.out.println("Pon la tercera nota");
    int nota3 = tec.nextInt();

    System.out.println("Pon la cuarta nota");
    int nota4 = tec.nextInt();

    int suma = nota1 + nota2 + nota3 + nota4;
    int media = suma / 4;

    System.out.println("La suma de las notas da " + suma + " y la nota media es " + media);
    }
}
```