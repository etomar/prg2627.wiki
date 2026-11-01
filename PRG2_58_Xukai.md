```Java
import java.util.Scanner;
public class Ejercicio58 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int pass = 0 , fail = 0, total = 0;
        double perPass, perFail, average, grade, sum = 0;

        System.out.print("Introduce una nota: ");
        grade = sc.nextDouble();

        while (grade != -1) {

            if (grade >= 0 && grade <= 10) {
                if (grade >= 5) {
                    pass++;
                } else {
                    fail++;
                }

                sum += grade;
                total++;
                System.out.print("Introduce otra nota: ");
            } else {
                System.out.print("Introduce una nota válida: ");
            }

            grade = sc.nextDouble();
        }

        if (total > 0) {

            average = sum / total;
            perPass = (double) pass / total * 100;
            perFail = (double) fail / total * 100;
            
            System.out.println("La media de nota es: " + average);
            System.out.println("Exámenes aprobados: " + pass);
            System.out.println("Exámenes suspendidos: " + fail);
            System.out.println("Porcentaje de aprobados: " + perPass);
            System.out.println("Porcentaje de suspendidos: " + perFail);
        } else {
            System.out.println("No se ha introducido ninguna nota.");
        }

        sc.close();
    }
}
```