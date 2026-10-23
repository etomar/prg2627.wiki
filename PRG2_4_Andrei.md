```java

//Autora : Andrei Anton Veres
//Fecha: 14/10/26
//Descripción: Algoritmo que lee una calificación numérica entre 0 y 10 y la transforma en calificación alfabética, escribiendo el resultado.

private static void Ejercicio4() {
        
        System.out.println("Ingresa una nota: ");
        int nota = tec.nextInt();

        if (nota < 0 || nota > 10) {
            System.out.println("Error: La nota debe estar entre 0 y 10.");

        } else if (nota < 5) {
            System.out.println("Insuficiente.");
        } else if (nota < 7) {
            System.out.println("Aprobado.");
        } else if (nota < 9) {
            System.out.println("Notable.");
        } else {
            System.out.println("Sobresaliente.");
        }
}
```