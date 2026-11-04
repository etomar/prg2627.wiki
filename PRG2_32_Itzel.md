```java
//Itzel
//04/11/26
 private static void Ejercicio32() {
        System.out.println("Introduce un numero: ");
        int n1 = tec.nextInt();
        System.out.println("Introduce un numero: ");
        int n2 = tec.nextInt();
        System.out.println("Introduce un numero: ");
        int n3 = tec.nextInt();
        int menor = n1;
        if (n2 < menor) {
            menor = n2;

        }
        if (n3 < menor) {
            menor = n3;
        }

        System.out.print("El numero menor es: " + menor);
    }