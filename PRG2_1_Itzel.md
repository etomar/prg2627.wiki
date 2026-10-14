```java
/*
Autor:Itzel
fecha14/10/26
 * Algoritmo que lee dos números y nos dice cuál es el mayor 
 o si son iguales. */
 private static void Ejercicio1() {
        
        System.out.println("Introduzca un numero: ");
        int num1 = tec.nextInt();
          System.out.println("Introduzca un numero: ");
        int num2 = tec.nextInt();
        if (num1 > num2) {
            System.out.println("El " + num1 + " es mayor.");
        } else if (num1 < num2) {
            System.out.println("El " + num1 + " es menor.");
        } else {
            System.out.println("Son iguales.");
        }