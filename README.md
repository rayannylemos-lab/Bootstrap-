# Projeto Bootstrap

## 1. Sobre o projeto

Este projeto foi desenvolvido como atividade prática do curso de Bootstrap 5, com o objetivo de aplicar os conhecimentos de HTML5, CSS3 e Bootstrap na criação de um site responsivo.

O projeto reúne diferentes componentes, recursos de estilização e adaptações para celulares, tablets e computadores.

## 2. Explicação das páginas e seções

O projeto possui uma página principal (`index.html`), organizada em diferentes seções:

### Cabeçalho e Navbar
Apresenta o nome do projeto e um menu de navegação com links para as seções Sobre, Serviços e Contato. O menu utiliza classes responsivas do Bootstrap e permanece visível sem depender de JavaScript.

### Seção Hero
É a área inicial do site, com um título de destaque, texto descritivo, botões e uma imagem ilustrativa. Também apresenta mensagens diferentes conforme o tamanho da tela.

### Seção de Serviços
Apresenta 12 cards com informações sobre serviços relacionados ao desenvolvimento web, utilizando badges, textos e botões.

### Tabela de Informações
Organiza os serviços em uma tabela com suas categorias, descrições e status. Possui rolagem horizontal em telas menores.

### Formulários
Contém um formulário de cadastro e outro de contato, com campos de texto, e-mail, senha, telefone, seleção de opções, botões e validações visuais.

### Modal
Apresenta uma janela com uma mensagem de boas-vindas. Foi desenvolvido sem JavaScript, utilizando um checkbox e CSS para controlar sua exibição.

### Dashboard
Apresenta um painel administrativo com menu lateral, cards de indicadores, tabela de atividades recentes e notificações. O menu fica fixo em telas maiores e oculto em dispositivos menores.

## 3. Classes Bootstrap utilizadas

Durante o desenvolvimento, foram utilizadas diversas classes do Bootstrap 5.3.3.

### Layout e organização
- `container` e `container-fluid`: organizam e limitam a largura do conteúdo.
- `row` e `col-*`: organizam os elementos em linhas e colunas.
- `g-4`: define o espaçamento entre colunas e linhas.
- `d-flex`: ativa o Flexbox.
- `flex-column` e `flex-lg-row`: organizam os elementos na vertical ou horizontal.
- `align-items-center`: alinha os elementos verticalmente.
- `justify-content-between`: distribui os elementos com espaço entre eles.

### Responsividade
- `col-12`, `col-md-6` e `col-lg-3`: adaptam as colunas conforme o tamanho da tela.
- `d-block` e `d-none`: controlam a exibição dos elementos.
- `d-sm-none`, `d-md-none` e `d-lg-block`: controlam a visibilidade em diferentes tamanhos de tela.
- `order-2` e `order-lg-1`: alteram a ordem dos elementos conforme a largura da tela.
- `img-fluid`: adapta as imagens ao espaço disponível.

### Componentes e estilização
- `navbar`, `navbar-brand`, `navbar-nav` e `nav-link`: constroem a barra de navegação.
- `card`, `card-body`, `card-title` e `card-text`: estruturam os cards.
- `table`, `table-striped`, `table-hover` e `table-responsive`: estilizam e adaptam as tabelas.
- `form-control`, `form-select`, `form-check` e `form-label`: estilizam os formulários.
- `btn`, `btn-primary`, `btn-secondary`, `btn-info` e `btn-outline-primary`: definem os botões.
- `badge`: apresenta etiquetas informativas.
- `alert`: apresenta notificações.
- `position-fixed`: mantém elementos posicionados de forma fixa.
- `shadow`, `rounded-4` e `bg-white`: aplicam sombra, bordas arredondadas e cores de fundo.
- `py-5`, `mt-5`, `mb-4` e `p-4`: controlam espaçamentos internos e externos.

## 4. Onde foi necessário utilizar CSS próprio e por quê

O CSS próprio foi utilizado para complementar os recursos do Bootstrap e personalizar a aparência do projeto.

- **Cabeçalho:** aplicação de posição fixa, espaçamento e controle da sobreposição dos elementos.
- **Seção Hero:** criação do fundo em gradiente, definição dos tamanhos dos textos e personalização dos botões e da imagem.
- **Cards:** aplicação de sombras, bordas arredondadas, transições e efeitos ao passar o mouse.
- **Tabela:** personalização das cores, espaçamentos e aparência das linhas.
- **Formulários:** ajustes de cores, bordas, espaçamentos e efeitos de foco nos campos.
- **Modal:** controle de exibição por meio do checkbox, posicionamento fixo e personalização do conteúdo.
- **Dashboard:** criação do menu lateral fixo com Grid e Flexbox, estilização dos indicadores e adaptação do painel para diferentes tamanhos de tela.

Também foram utilizadas media queries para ajustar o layout em dispositivos menores.

## 5. Principais dificuldades

Durante o desenvolvimento, algumas partes exigiram mais atenção e prática:

- Compreender o funcionamento das classes responsivas do Bootstrap e aplicá-las corretamente.
- Criar um menu lateral fixo no Dashboard e adaptá-lo para dispositivos menores.
- Entender como aplicar corretamente as classes do Bootstrap para organizar, alinhar e estilizar os elementos da página.


A realização das atividades práticas e os testes em diferentes tamanhos de tela foram importantes para compreender melhor os recursos do Bootstrap e aprimorar a organização do código.

## 6. Tecnologias utilizadas

- HTML5
- CSS3
- Bootstrap 5.3.3

## 7. Como executar o projeto

1. Baixe ou clone o repositório.
2. Abra a pasta `ProjetoBootstrap`.
3. Execute o arquivo `index.html` em um navegador.

O Bootstrap é carregado por meio de CDN e o projeto não utiliza JavaScript.