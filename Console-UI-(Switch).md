Простой интерфейс который спрашивает от пользователя комманду, повторяется пока не получена команда на выход
```Java
        while (true) {
            System.out.print("Statement: ");
            String input = reader.nextLine();
            if (input.equals("quit")) {
                System.out.println("Cheers!");
                break;
            }

            switch (input) {
                case "add":
                    add();
                    break;
                case "translate":
                    translate();
                    break;
                default:
                    System.out.println("Unknown statement");
            }

        }
```