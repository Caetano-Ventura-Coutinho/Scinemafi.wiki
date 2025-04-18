Descrição e principais parametros dos widgets apresentados nas paginas do prototipo

***

## Text:

 * Função: Exibe um texto formatado

* Parametros:

  - `Data`: string a ser exibida

  - `Style`: estilo do texto

  - `Textalign`: alinhamento do texto

  - `Maxlines`: número maximo de linhas

* Exemplo:

```Text(
  'App GIT!',
  style: TextStyle(
    color: Colors.blue,
    fontSize: 20.0
  ),
)
```

## Image:

 * Função: Exibe uma imagem

* Parametros:

  - `Image`: objeto do tipo imageprovider
  - `Fit`: como a imagem se ajusta ao espaço disponivel

* Exemplo:

```Image(
image:networkimage('https://image.tmdb.org/t/p/original/a9RjXOIIB56k2rGoL3Fk3nRHHHQ.jpg'),
fit: boxfit.cover,
)
```

## Appbar:

 * Função: Um container que carrega conteudo no topo da tela

* Parametros:

  - `Title`: primeiro widget apresentado na appbar


* Exemplo:

```appbar(
Title: text('Appbar'),
)
```
## Container:

 * Função: Contém outros widgets

* Parametros:

  - `Child`: widget a ser contindo

  - `Color`: cor de fundo

  - `Padding`: Espaço interno

  - `Margin`: Espaço externo

  - `Decoration`: Bordas, sombras e outros efeitos

* Exemplo:

```Container(
  child: Text('Exemplo de Container'),
  color: Colors.amber,
  padding: Const EdgeInsets.all(10),
  margin: Const EdgeInsets.only(top: 15),
  decoration: BoxDecoration(
    borderRadius: BorderRadius.circular(10),
  ),
)
```

## Scaffold:

 * Função: Estrutura basica para a tela do aplicativo

* Parametros:

  - `body`: Conteúdo da tela.

* Exemplo:

```scaffold(
appbar: appbar(title: text('appbar')),
body: center(
             child: const Text('conteudos da tela'),
),
)
```

## ElevatedButton 

* Função: Exibe um botão clicável para ações do usuário. 

* Parâmetros: 
  - `onPressed`: Função chamada ao clicar no botão.
  - `child`: Widget exibido dentro do botão (como um texto ou ícone).
  - `style`: Estilo do botão (cor, elevação, etc).

* Exemplo: 

```ElevatedButton(
onPressed: () {
},
child: Text('Clique aqui'),
)
```
## Scrollbar

* Função: Exibe uma barra de rolagem visual ao redor de um widget rolável, ajudando na navegação do conteúdo.

* Parâmetros:
  - `child`: O widget rolável que será envolvido pela Scrollbar.
  - `thumbVisibility`: Define se a barra de rolagem ficará visível o tempo todo.
  - `controller`: Controlador de rolagem compartilhado com o widget rolável.

* Exemplo:

```dart
Scrollbar(
  thumbVisibility: true,
  child: ListView(
    children: [Text('Item 1'), Text('Item 2')],
  ),
)
```

## ListView.builder

* Função: Cria uma lista rolável de widgets de forma dinâmica, conforme os itens são necessários (ideal para listas grandes).

* Parâmetros:
  - `itemCount`: Número total de itens na lista.
  - `itemBuilder`: Função que define como cada item da lista será construído.
  - `controller`: Controlador de rolagem (opcional).

* Exemplo:

```dart
ListView.builder(
  itemCount: 10,
  itemBuilder: (context, index) {
    return ListTile(title: Text('Item $index'));
  },
)
```

## NavigationBar

* Função: Exibe uma barra de navegação inferior com ícones ou rótulos para navegar entre páginas.

* Parâmetros:
  - `selectedIndex`: Índice do item atualmente selecionado.
  - `onDestinationSelected`: Função chamada ao selecionar um item.
  - `destinations`: Lista de itens da barra de navegação (ícones/textos).

* Exemplo:

```dart
NavigationBar(
  selectedIndex: 0,
  onDestinationSelected: (int index) {},
  destinations: [
    NavigationDestination(icon: Icon(Icons.home), label: 'Início'),
    NavigationDestination(icon: Icon(Icons.settings), label: 'Configurações'),
  ],
)
```

## Center

* Função: Centraliza seu widget filho no centro do espaço disponível.

* Parâmetros:
  - `child`: O widget que será centralizado.

* Exemplo:

```dart
Center(
  child: Text('Centralizado'),
)
```

## Column

* Função: Organiza widgets filhos em uma coluna vertical.

* Parâmetros:
  - `children`: Lista de widgets que serão empilhados verticalmente.
  - `mainAxisAlignment`: Alinhamento no eixo principal (vertical).
  - `crossAxisAlignment`: Alinhamento no eixo cruzado (horizontal).

* Exemplo:

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    Text('Linha 1'),
    Text('Linha 2'),
  ],
)
```

## IconButton

* Função: Exibe um botão com um ícone que pode ser clicado para executar uma ação.

* Parâmetros:
  - `onPressed`: Função chamada ao clicar no botão.
  - `icon`: Ícone exibido no botão.
  - `tooltip`: Texto exibido ao passar o mouse
  - `color`: Cor do ícone.
  - `iconSize`: Tamanho do ícone.

* Exemplo:

```dart
IconButton(
  onPressed: () {
  },
  icon: Icon(Icons.favorite),
  color: Colors.red,
  tooltip: 'Favoritar',
)
```

## Icon

* Função: Exibe um ícone gráfico na tela.

* Parâmetros:
  - `Icons.<nome_do_ícone>`: Define o ícone a ser exibido (ícones prontos do Flutter).
  - `size`: Tamanho do ícone.
  - `color`: Cor do ícone.

* Exemplo*:

```dart
Icon(
  Icons.home,
  size: 30.0,
  color: Colors.blue,
)
```
