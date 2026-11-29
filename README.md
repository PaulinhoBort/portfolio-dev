# Meu Portfólio Simples

Esta é a versão simples do meu portfólio. Ela foi feita só com HTML e CSS, sem JavaScript e sem bibliotecas, para eu entender cada linha. Ela mostra três dos meus sites, cada um dentro de um cartão com uma prévia do próprio site, e traz os meus contatos.

Link do site: COLE AQUI O LINK DO SEU GITHUB PAGES

## Os sites que aparecem

Cyber-Split, uma landing page com calculadora para dividir a conta de churrasco, restaurante, viagem e festa.
Jogo da Memória do Paulinho, o meu primeiro jogo, feito com HTML, CSS e JavaScript.
Cards Expansíveis de Viagem, uma página responsiva com cards de destinos que se expandem.

## Estrutura de arquivos

index.html: a estrutura da página, com todas as anotações.
style.css: a aparência e as animações do pôr do sol.
fonts.css: as fontes, separadas para eu trocar o estilo das letras em um lugar só.
fontes/LEIA-ME-FONTES.txt: de onde vêm as fontes e como usar os arquivos delas dentro do projeto.
README.md: este arquivo.

## Como funciona a prévia

A prévia é o próprio site aberto dentro de um iframe, que é uma janela de uma página dentro de outra. Eu abro o site com 1280 por 800 pixels, como se fosse a tela de um computador, e depois encolho tudo com transform scale até caber no cartão. Por cima do iframe fica um link transparente, então clicar na prévia abre o site de verdade em outra aba.

Duas coisas para lembrar. Primeiro, a prévia só aparece com internet, porque o site é carregado do GitHub Pages. Segundo, se um site proibir ser exibido dentro de outra página, o cartão mostra só o degradê colorido no lugar da prévia, e o resto do cartão continua funcionando.

## Como adicionar um site novo

No index.html existe uma caixa de comentário escrita COPIE ESTE BLOCO. Eu copio um cartão inteiro, colo logo abaixo do último, e troco o endereço do iframe, o endereço do link da prévia, o título, a descrição, as tags e os links dos botões. Salvo e atualizo a página.

## Como mudar contatos e textos

Os contatos ficam na seção de contato do index.html, com LinkedIn, GitHub e e-mail. O título e o texto do topo ficam na seção do herói, no começo do mesmo arquivo.

## Paleta de cores

As cores ficam no começo do style.css, em variáveis. Não existe uma paleta oficial do GTA 6, então os códigos são aproximações minhas: fundo preto arroxeado, violeta e magenta, rosa choque, laranja queimado, amarelo do sol e um turquesa neon em pequenos detalhes.

## Fontes

Uso Bowlby One nos títulos, Outfit nos textos e Space Mono nas etiquetas, todas gratuitas com licença SIL Open Font License. Elas são carregadas do Google Fonts pelo fonts.css. O passo a passo para usá-las dentro do projeto está em fontes/LEIA-ME-FONTES.txt.

## Como executar

Online: abro o link do site no topo deste arquivo.
No meu computador: deixo todos os arquivos na mesma pasta, com a pasta fontes, e abro o index.html no navegador.
Para publicar: envio os arquivos para um repositório no GitHub e ativo o GitHub Pages nas configurações.

## O que aprendi

Montar uma página inteira só com HTML e CSS.
Usar variáveis CSS para controlar as cores em um lugar só.
Desenhar um cenário com degradês, máscara e perspectiva, sem imagens.
Criar animações com @keyframes.
Mostrar outro site dentro do meu com iframe e encolher com transform scale.
Fazer layout com grid e flexbox, e adaptar para celular com media queries.
Respeitar quem ativa reduzir movimento no sistema.

## Ideias para o futuro

Trocar as prévias por capturas de tela, para funcionar mesmo sem internet.
Adicionar mais projetos.
Criar uma versão com JavaScript e filtros.

## Autor

Feito por Paulo Bortkevicz, estudante de Análise e Desenvolvimento de Sistemas.

GitHub: https://github.com/paulinhobort
LinkedIn: https://www.linkedin.com/in/paulo-bort
E-mail: paulobortkevicz@hotmail.com
