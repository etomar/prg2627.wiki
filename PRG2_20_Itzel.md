```java
//Fecha:26/10/26
//Itzel
   public static void Ejercicio20(){
        //Calcula la potencia de 2 números aceptados por teclado mediante productos
         int b, e;
        int resultado = 1;

        System.out.print("Introduce la base: ");
        b = tec.nextInt();
        System.out.print("Introduce el exponente: ");
        e = tec.nextInt();
         for (int i = 0; i < e; i++) {
            resultado *= b;
        }
        System.out.println(b + " elevado a " + e + " es: " + resultado);
    }