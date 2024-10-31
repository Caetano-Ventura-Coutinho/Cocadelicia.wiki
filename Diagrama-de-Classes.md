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
A classe restaurante um id para identificá-la, um nome, um link para fazer navegação externa, o atributo favorito indica se aquela receita é a favorita do usuário através de um valor bool que é indicado pelo icon na Página do Restaurante, avaliação definida pela quantidade de estrelas no aplicativo, uma descrição sobre o restaurante, uma imagem e o bairro de onde é esse restaurante. O método favoritar altera o icon na página e inverte o valor bool. O método avaliar dá uma nova nota de avaliação para os restaurantes. E o método redirecionar_Maps é uma navegação externa que joga o usuário para a página do maps do restaurante

# Protótipo
## Home
![Cabeçalho](https://github.com/user-attachments/assets/8398b7ec-8348-48d5-be26-8151914f44ad)
<br>
A página home é a página inicial do usuário. Nessa página o usuário sabe um pouco sobre o nosso aplicativo através de uma breve descrição. Os botões abaixo são para a navegação interna do usuário para os tipos de receitas. Em todas as páginas terá um drawer para fazer outras navegações internas para voltar a página inicial e para a página de restaurantes.
### Navegação Interna Home
![Cabeçalho (1)](https://github.com/user-attachments/assets/c178fb52-4891-4006-83bf-c4ea0070c163)
### Navegação Interna Drawer
![Cabeçalho (2)](https://github.com/user-attachments/assets/7c04a56f-7048-4033-a752-3eb3040c3753)
<br>
![Cabeçalho (3)](https://github.com/user-attachments/assets/8851fcd7-2482-4267-bb68-c61322cadfda)
## Página das Receitas
![Cabeçalho (4)](https://github.com/user-attachments/assets/96d19edb-905e-4885-8561-3a014111a1f8)
<br>
![Páginas das receitasB](https://github.com/user-attachments/assets/8736e01f-4247-4c56-bbcd-6e2f726fa262)
![Páginas das receitasP](https://github.com/user-attachments/assets/81bce568-79c9-445b-8fa4-158538761548)
<br>
Cada página terá uma list view com os objetos das receitas daquela categoria. A listview.builder irá gerar container para cada objeto da lista, e nesse container mostrará a avaliação da receita, o nome dela e sua imagem que ao clicar levará para a página da receita


## Página da Receita
## Página dos Restaurantes
## Página do Restaurante
 
