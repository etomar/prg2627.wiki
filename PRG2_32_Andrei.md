```java
        // [ IF ]
        System.out.println("Introduce el primer número: ");
        int num1 = tec.nextInt();

        System.out.println("Introduce el segundo número: ");
        int num2 = tec.nextInt();

        System.out.println("Introduce el tercer número: ");
        int num3 = tec.nextInt();

        
        if (num1 < num2 && num1 < num3){
            System.out.println("El menor es: " + num1);
        }else if(num2 < num1 && num2 < num3){
            System.out.println("El menor es: " + num2);
        }else{
            System.out.println("El menor es: " + num3);
        }

        /*
        // [ FOR ]
        int menor = 0;

        for (int i = 1; i <= 3; i++) {
            System.out.println("Introduce el número " + i + ": ");
            int num = tec.nextInt();
            if (i == 1) {
                menor = num;
            } else if (num < menor) {
                menor = num;
            }

        }
        System.out.println("El menor es: " + menor);

        tec.close();*/
```