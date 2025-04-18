# Protótipo Scinema-fi
## Home
A página "Home" é a página inicial do projeto com AppBar e a NavigationBar que será uma padrão em todas as páginas do projeto. O primeiro ícone da Navigation Bar representa a página home, o segundo a página nacional, o terceiro a página de pesquisa e por último a página de favoritos. Essa página terá a logo do projeto, um texo sobre um aplicativo e três ElevatedButton, cada uma leva para uma página que terá uma listview dos objetos de acordo com o botão.
<br>
<br>
![image](https://github.com/user-attachments/assets/82ba37cf-6b25-49fa-9a31-7629d3094fe8)
<br>
<br>
## Filmes, Diretores e Atores
Cada página terá uma ListView.Builder dos objetos, podendo ser uma lista de filmes, diretores ou atores. Os dados serão carregados da API e do arquivo json. No caso de filmes terá informações como nome do filme, ano de lançamento e sua nota, já diretores e atores contendo apenas o seu nome nessa página. Além disso terá um IconButton servindo como um botão de favoritar, atribuindo um valor booleano se aquele objeto é favorito ou não. Ao clicar em um dos itens dessa lista você será levado à página específica dele;
<br>
<br>
![image](https://github.com/user-attachments/assets/35ae8cca-5e9b-42e5-9956-498e2dccab68)
<br>
<br>
![image](https://github.com/user-attachments/assets/5100ea77-5b1c-4c73-8154-5f069d0f784a)
<br>
<br>
## Pesquisar
Essa é a página de pesquisa utilizando um widget de SearchBar. Ele pesquisará através dos caracteres enviados, filmes, diretores e atores correspondentes à entrada enviada.
<br>
<br>
![image](https://github.com/user-attachments/assets/2e9462c6-cc48-4c83-831f-d0c89649d4f5)
<br>
## Favoritos
A página de favoritos será feita através de uma ListView de objetos que possuem o valor "favorito" como true. Para evitar complicações teremos três ListViews, uma para cada classe, para evitar coloca o tipo da lista com dynamic e ser uma lista mais organizada.
<br>
<br>
![image](https://github.com/user-attachments/assets/c686181d-c836-4306-884e-e07cd4a24559)
<br>
<br>
## Nacional
Nessa parte do aplicativo, teremos uma cronologia dos filmes de gênero ficção científica no Brasil. Esses textos serão carregados de uma ListView, indicando seu título e o próprio texto. Mais embaixo teremos filmes nacionais que ao clicá-los, levam à página específica do filme. Essa parte tem as mesmas propriedades da página FIlmes. E mais embaixo tem um ElevatedButton que levará para um site utilizado como fonte para a pesquisa da cronologia desse gênero no Brasil
<br>
<br>
![image](https://github.com/user-attachments/assets/56dbc587-1d29-4097-b6ed-d7ea2ac8c11e)
<br>
<br>
## Página do Filme, Página do Diretor e Página do Ator
Nessa página conterá uma descrição/biografia do seu filme, diretor e ator. Além disso terá um ElevatedButton que servirá como navegação externa para a página desse objeto na web com mais informações.
<br>
<br>
![image](https://github.com/user-attachments/assets/426be23d-2e30-4832-bc0d-07e80ebcbf3d)
<br>
<br>
![image](https://github.com/user-attachments/assets/c24586b1-ac9b-4d57-b761-7c61eac74692)
<br>
<br>
![image](https://github.com/user-attachments/assets/27b81896-8371-4e1e-9ea9-46dcb501da1d)
<br>
<br>
# Mapa de Navegação
## Mapa de Navegação Home
![image](https://github.com/user-attachments/assets/6d36aabc-67dc-44f9-995f-17c19bee00cc)
## Mapa de Navegação Filmes, Diretores e Atores
![image](https://github.com/user-attachments/assets/719c7e3f-6bcf-4d90-97ea-9f51073bbc5a)


