```Java
import java.util.Scanner;
public class Ejercicio28 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        double grade, totalGrades = 0, average;
        int gradeCount = 0;

        System.out.print("Introduce una nota (negativo = fin): ");
        grade = sc.nextDouble();

        while (grade >= 0) {
            totalGrades += grade;
            gradeCount++;

            System.out.print("Introduce una nota (negativo = fin): ");
            grade = sc.nextDouble();
        }

        if (gradeCount > 0) {
            average = totalGrades / gradeCount;
            System.out.println("La media es: " + average);
        } else {
            System.out.println("No se ha introducido ninguna nota.");
        }

        sc.close();
    }
}
```