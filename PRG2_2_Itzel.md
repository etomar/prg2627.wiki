```java
/*
Autora:Itzel
Fecha:14/10/26
2. Algoritmo que lee tres números distintos y
nos dice cuál de ellos es el mayor.
*/
 private static void Ejercicio2() {
        
        System.out.println("Introduzca un numero: ");
        int num1 = tec.nextInt();
        System.out.println("Introduzca un numero: ");
        int num2 = tec.nextInt();
         System.out.println("Introduzca un numero: ");
        int num3 = tec.nextInt();
       if (num1 >= num2 && num1 >= num3) {
        System.out.println("El mayor es: " + num1);
    }else if (num2 >= num1 && num2 >= num3) {
        System.out.println("El mayor es: " + num2);
    }else{
        System.out.println("El mayor es: " + num3);
    }

    }