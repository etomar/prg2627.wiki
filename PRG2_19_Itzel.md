```java
//Fecha:26/10/26
//Itzel
//Ejercicio 19
public static void Ejercicio19() {
        int a, b;
        int resultado = 0;

        System.out.print("Introduce el primer número: ");
        a = tec.nextInt();
        System.out.print("Introduce el segundo número: ");
        b = tec.nextInt();

        // siempre suma el número menor, más veces
        if (b < a) {
            int temp = a;
            a = b;
            b = temp;
        }
        for (int i = 0; i < a; i++) {
            resultado += b;
        }

        System.out.println("El resultado de " + (a == tec.nextInt() ? a : b) + " × " + (a == tec.nextInt() ? b : a)
                + " es: " + resultado);
    }

  