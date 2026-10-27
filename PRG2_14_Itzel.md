```java
//Itzel
//Fecha:26/10/26
//Acepta 5 caracteres que forman una palabra y comprueba si es palíndroma. (Ej.: SACAS)
 private static void Ejercicio14() {
        System.out.println("Introduce una palabra de 5 caracteres: ");
        String palabra = tec.next().toLowerCase();

        if (palabra.length() != 5) {
            System.out.println("La palabra debe tener 5 caracteres.");

        } else {
            boolean palindromo = true;
            if (palabra.charAt(0) != palabra.charAt(4)) {
                palindromo = false;
                
            }
            if (palabra.charAt(1) != palabra.charAt(3)) {
                palindromo = false;
              
            }

            if (palindromo) {
                System.out.println(palabra + " es palíndroma.");
            } else {
                System.out.println(palabra + " no es palíndroma.");
            }
        }

    }