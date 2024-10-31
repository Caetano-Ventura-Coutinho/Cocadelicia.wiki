# Diagrama de Classes 
![Diagrama de classe Receitas](https://github.com/user-attachments/assets/86d8f89a-a9f4-4e8a-97de-164b03ea6d0c)
Criamos quatro classes para o nosso diagrama;
<br>
## Ingredientes
A classe ingredientes terá um id para identificá-la, um nome, uma imagem e uma quantidade. A classe quantidade está em string pois pode ser medida em gramas, mililitros, xícara, colher e entre outros tipos de medidas para a culinária;
<br>
## Receita
A classe receita tem um id para identificá-la, um nome, uma categoria(que é dividida entre bebida, prato e sobremesa), uma imagem, uma avaliação definida pela quantidade de estrelas no aplicativo, as instruções que estarão em uma lista de strings e a posição delas é definida pelo index, os ingredientes são uma lista de objetos ingredientes com seus respectivos atributos, porção (por pessoa), o atributo favorito indica se aquela receita é a favorita do usuário através de um valor bool que é indicado pelo icon na Página da Receita e também tem o atributo dica. O método favoritar altera o icon na página e inverte o valor bool. O método avaliar dá uma nova nota de avaliação para as receitas;
<br>
## Usuário
A classe usuário serve como a interação no aplicativo, ele possui um id, nome e imagem. Por enquanto não são possíveis fazer alterações no usuário, mas é através dele eu possamos favoritar e desfavoritar restaurantes e receitas;
<br>
## Restaurante
A classe restaurante um id para identificá-la, um nome, um link para fazer navegação externa, o atributo favorito indica se aquela receita é a favorita do usuário através de um valor bool que é indicado pelo icon na Página do Restaurante, avaliação definida pela quantidade de estrelas no aplicativo, uma descrição sobre o restaurante, uma imagem e o bairro de onde é esse restaurante. O método favoritar altera o icon na página e inverte o valor bool. O método avaliar dá uma nova nota de avaliação para os restaurantes. E o método redirecionar_Maps é uma navegação externa que joga o usuário para a página do maps do restaurante.

