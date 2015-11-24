Por último vamos a aprender como llevara cabo unas adaptaciones básicas en la aplicación que hemos creado.

El objetivo de esta etapa es adaptar nuestra aplicación para que nos salude.

Manos a la obra.

- Primero debemos ir al código fuente y seleccionar el fichero activity_main.xml:

![Paso 1](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_017.png)

- Este fichero es el que contiene toda la información sobre la pantalla inicial de nuestra aplicación. En esta pantalla vamos a agregar; un campo EditText en el que vamos a poner nuestro nombre y un botón para ejecutar la acción de saludar.

![Paso 2](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_018.png)

![Paso 3](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_019.png)

![Paso 4](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_020.png)

![Paso 5](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_021.png)

![Paso 6](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_022.png)

- A continuación, debemos ir al fichero MainActivity.java que y hacer doble click:

![Paso 7](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_023.png)

- Y ahora tendremos que añadir el siguiente código:

``a``

``
        Button button = (Button) findViewById(R.id.button);

        button.setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View v) {

                EditText name = (EditText) findViewById(R.id.editText);

                if (name.length() > 0) {

                    String message = "Hello " + name.getText().toString();
                    Toast.makeText(MainActivity.this, message, Toast.LENGTH_SHORT).show();

                } else {
                    Toast.makeText(MainActivity.this, "Please introduce your name", Toast.LENGTH_SHORT).show();
                }

            }
        });

``
- Una vez copiado este fragmento de código, debería tener el siguiente aspecto:

![Paso 8](https://dl.dropboxusercontent.com/u/945696/curso-voluntariado-ricoh/Selecci%C3%B3n_024.png)