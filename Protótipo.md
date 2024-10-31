# Protótipo
## Home
![Cabeçalho](https://github.com/user-attachments/assets/8398b7ec-8348-48d5-be26-8151914f44ad)
<br>
A página home é a página inicial do usuário. Nessa página o usuário sabe um pouco sobre o nosso aplicativo através de uma breve descrição. Os botões abaixo são para a navegação interna do usuário para os tipos de receitas. Em todas as páginas terá um drawer para fazer outras navegações internas para voltar a página inicial e para a página de restaurantes.
### Navegação Interna Home
![Cabeçalho (1)](https://github.com/user-attachments/assets/c178fb52-4891-4006-83bf-c4ea0070c163)
<br>
### Navegação Interna Drawer
![Cabeçalho (2)](https://github.com/user-attachments/assets/7c04a56f-7048-4033-a752-3eb3040c3753)
<br>
O drawer mostrará o nome do usuário e sua foto a partir de um método construtor do objeto. Por enquanto não há formas de alterar o usuário.
<br>
![Cabeçalho (3)](https://github.com/user-attachments/assets/8851fcd7-2482-4267-bb68-c61322cadfda)
## Página das Receitas
![Cabeçalho (4)](https://github.com/user-attachments/assets/96d19edb-905e-4885-8561-3a014111a1f8)
<br>
![Páginas das receitasB](https://github.com/user-attachments/assets/8736e01f-4247-4c56-bbcd-6e2f726fa262)
<br>
![Páginas das receitasP](https://github.com/user-attachments/assets/81bce568-79c9-445b-8fa4-158538761548)
<br>
Cada página terá uma list view com os objetos das receitas daquela categoria. A listview.builder irá gerar container para cada objeto da lista, e nesse container mostrará a avaliação da receita, o nome dela e sua imagem que ao clicar levará para a página da receita da qual você clicou a partir de um construtor.
### Navegação Interna Receitas
![Cabeçalho (8)](https://github.com/user-attachments/assets/77766cce-aaa3-4d5e-8361-9585e2936359)
<br>
![Cabeçalho (9)](https://github.com/user-attachments/assets/44b2a369-491a-4fd1-aad4-9708e9d3a4ae)
<br>
![Cabeçalho (11)](https://github.com/user-attachments/assets/3140584c-46b8-43c1-9fb0-5111adde17a5)
<br>

## Página da Receitas
![Cabeçalho (13)](https://github.com/user-attachments/assets/06319a08-e82a-4b94-ae7d-055a9ef879fe)
<br>
Ao clicar em uma das receitas, abrirá uma página que irá montar a receita com todas a informações como porção, instruções, ingredientes, nome, imagem, dica, avaliação e favorita. O widget Star Rating  ao clicar em seu valor, ele vai chamar o método avaliar que mudará o atributo Avaliacao da classe Receita. O textbutton.icon estará marcado ou desmarcado dependendo do valor favorito, se for false, o textbutton estará desmarcado, se for true o textbutton.icon estará marcado. Além disso, ao ser clicado, ele chamará o método Favoritar que inverterá o seu valor bool, deixando o restaurante favoritado ou desfavoritado. 
A construção dos ingrediente é feito a partir de uma listview.builder da lista de ingredientes da receita. A listview criará um container para colocar a imagem do ingrediente, o nome e a quantidade, sendo essa última medida em diversos tipos (gramas, unidades, mililitros, xícara, colher e etc.)
A construção das instruções da receita será uma listview.builder do atributo instrucoes do objeto receita. Cada container será montado onde cada container terá um item indexado dessas instruções. O número que vem antes das instruções será o index da instrução somada a 1, para dar a ordem na realização de instruções da receita.
E por último tem a dica que vem do atributo receita.dica.
<br>
### Pratos
![Página de ReceitaPB](https://github.com/user-attachments/assets/6f949bd5-883c-42e5-bfc0-6dc7b51e2873)
<br>
![Página de ReceitaPV](https://github.com/user-attachments/assets/14619fe8-9db1-48ce-8bb2-d6525dda801c)
<br>
![Página de ReceitaPC](https://github.com/user-attachments/assets/e86ce9f3-7d39-452a-9a85-e822c74de419)
<br>
### Sobremesas
![Página de ReceitaSD](https://github.com/user-attachments/assets/f970d57a-0a30-49c2-838b-b35c3fe335bd)
<br>
![Página de ReceitaSB](https://github.com/user-attachments/assets/679c3c57-a4d1-469d-ac97-ba4336e9260f)
<br>
![Página de ReceitaSC](https://github.com/user-attachments/assets/0a6a9cb4-153f-44e3-b3b1-0b1e7d896338)
<br>
### Bebidas
![Página de ReceitaBA](https://github.com/user-attachments/assets/4c339da0-0ec2-4096-8dd1-aeeaa3609093)
<br>
![Página de ReceitaBC](https://github.com/user-attachments/assets/a01eceec-589a-49db-a4d2-5d72b013ee62)
<br>
![Página de ReceitaBG](https://github.com/user-attachments/assets/d3f25bf8-15d1-40e2-acc3-11dfbafa40ec)
<br>
## Página dos Restaurantes
![Restaurantes](https://github.com/user-attachments/assets/7325b78b-14d1-44ba-b5bb-e9bb91363c1e)
<br>
A página dos restaurantes mostrará restaurantes nordestinos da cidade de São Paulo a partir da nossa listview.builder. Indicando sua avaliação, sua imagem e seu nome dentro de um container. E quando clicar em um dos container, ele construirá uma página com todas as informações do restaurante no qual clicou.
### Navegação Interna Restaurantes
![Cabeçalho (7)](https://github.com/user-attachments/assets/6893494d-6e40-4700-b21e-818ba78fc913)
## Página do Restaurante
![Cabeçalho (12)](https://github.com/user-attachments/assets/ab6944ed-6062-4f31-8476-125bad287d46)
<br>
![Páginas do restauranteN](https://github.com/user-attachments/assets/7beb246e-1734-47c7-99ec-d7258cf2d4ec)
![Páginas do restauranteJ](https://github.com/user-attachments/assets/e38e67f2-59f9-4735-9033-384e68febfa9)
<br>
Na página do restaurante, ela será construída inserindo através do index da lista dos objetos. Terá o nome do restaurante, a imagem do restaurante e terá o widget Star Rating que ao clicar em seu valor, ele vai chamar o método avaliar que mudará o atributo Avaliacao do restaurante. O textbutton.icon estará marcado ou desmarcado dependendo do valor favorito, se for false, o textbutton estará desmarcado, se for true o textbutton.icon estará marcado. Além disso, ao ser clicado, ele chamará o método Favoritar que inverterá o seu valor bool, deixando o restaurante favoritado ou desfavoritado. Logo abaixo terá a descrição do restaurante e o bairro de São Paulo que ele está localizado. E no final possui um textbutton.icon que chamará o método favoritar que é um método de LaunchUrlString para realizar a navegação externa do aplicativo, que levará o usuário para a localização do maps.
### Página Favoritada
![Páginas do restauranteCFav](https://github.com/user-attachments/assets/4b188515-29c7-4a97-b01e-5a99f29aa85f)

