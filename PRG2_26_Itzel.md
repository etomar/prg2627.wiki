```java
//Itzel
//29/10/26
private static void Ejercicio26() {
        /*
         * Acepta texto(que termina con un punto) y muestra los siguientes datos: número
         * de caracteres, número
         * de palabras y de frases(separadas por punto y coma), número de palabras por
         * frase.
         */
        char c;
        int caracter = 0;
        int frase = 1;
        int palabra = 0;
        int palabraFrase = 0;
        boolean esPalabra = false;
        try {
            System.out.print("Ingresa un texto: ");
            c = (char) System.in.read();
            while (c != '.') {
                caracter++;
                if (c == ';') {
                    System.out.println("  Frase " + frase + ": " + palabraFrase
                            + (palabraFrase == 1 ? " palabra" : " palabras"));
                    palabraFrase = 0;
                    frase++;
                }
                if (!esPalabra && c != ';' && c != ' ') {
                    esPalabra = true;
                    palabraFrase++;
                    palabra++;
                } else if (c == ' ' || c == ';') {
                    esPalabra = false;
                }

                c = (char) System.in.read();

            }

            System.out.println("  Frase " + frase + ": " + palabraFrase
                    + (palabraFrase == 1 ? " palabra" : " palabras"));

            System.out.println("--------------------------");
            System.out.println("Caracteres: " + caracter);
            System.out.println("--------------------------");
            System.out.println("Palabras:   " + palabra);
            System.out.println("--------------------------");
            System.out.println("Frases:     " + frase);

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }

    }