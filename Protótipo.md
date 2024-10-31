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
Cada página terá uma list view com os objetos das receitas daquela categoria. A listview.builder irá gerar container para cada objeto da lista, e nesse container mostrará a avaliação da receita, o nome dela e sua imagem que ao clicar levará para a página da receita da qual você clicou a partir de um construtor.
## Página da Receita
## Página dos Restaurantes
![Restaurantes](https://github.com/user-attachments/assets/7325b78b-14d1-44ba-b5bb-e9bb91363c1e)
<br>
A página dos restaurantes mostrará restaurantes nordestinos da cidade de São Paulo a partir da nossa listview.builder. Indicando sua avaliação, sua imagem e seu nome dentro de um container. E quando clicar em um dos container, ele construirá uma página com todas as informações do restaurante no qual clicou.
### Navegação Interna Restaurantes
![Cabeçalho (7)](https://github.com/user-attachments/assets/6893494d-6e40-4700-b21e-818ba78fc913)
## Página do Restaurante
![Cabeçalho (5)](https://github.com/user-attachments/assets/78ea4e69-5c58-40e5-aea3-af4d1243006b)
<br>
![Páginas do restauranteN](https://github.com/user-attachments/assets/7beb246e-1734-47c7-99ec-d7258cf2d4ec)
![Páginas do restauranteJ](https://github.com/user-attachments/assets/e38e67f2-59f9-4735-9033-384e68febfa9)
<br>
Na página do restaurante, ela será construída inserindo através do index da lista dos objetos. Terá o nome do restaurante, a imagem do restaurante e terá o widget Star Rating que ao clicar em seu valor, ele vai chamar o método avaliar que mudará o atributo Avaliacao do restaurante. O textbutton.icon estará marcado ou desmarcado dependendo do valor favorito, se for false, o textbutton estará desmarcado, se for true o textbutton.icon estará marcado. Além disso, ao ser clicado, ele chamará o método Favoritar que inverterá o seu valor bool, deixando o restaurante favoritado ou desfavoritado. Logo abaixo terá a descrição do restaurante e o bairro de São Paulo que ele está localizado. E no final possui um textbutton.icon que chamará o método favoritar que é um método de LaunchUrlString para realizar a navegação externa do aplicativo, que levará o usuário para a localização do maps.
### Página Favoritada
![Páginas do restauranteCFav](https://github.com/user-attachments/assets/4b188515-29c7-4a97-b01e-5a99f29aa85f)

