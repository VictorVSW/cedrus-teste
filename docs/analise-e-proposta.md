# Análise do site cedrus.com.br e proposta de redesenho

## O que o site atual faz mal
O site roda em WordPress com WPBakery e Slider Revolution 6.3.3, versão de 2020. A home abre com um slider de quatro fotos de Nova York em preto e branco escurecidas; na captura feita em 19/12/2026 o primeiro slide aparece como uma faixa branca até a animação carregar, então o visitante vê o vazio antes da marca.

A tipografia mistura Raleway em cinza #777 (contraste baixo para texto corrido) com Roboto Slab nos títulos, e nenhuma das duas conversa com o logo, que é serifado clássico. As cores também brigam: o logo usa marinho #16163A e cobre #BE8A62, mas o tema acrescenta azul #1B2E42, laranja #FFA926 nos indicadores e azul de link padrão do Bootstrap #337AB7. São cinco tons de destaque para uma marca de dois.

A estrutura repete informação sem hierarquia. Os cinco endereços aparecem na home e no contato com o mesmo peso de um parágrafo. As quatro áreas de atuação são caixas com ícone e nome, sem link para os serviços. A página de Produtos e Serviços é uma lista de 53 itens com traço na frente, sem divisão visual.

O viewport bloqueia zoom (user-scalable=no, maximum-scale=1), o que prejudica acessibilidade no celular. Nenhuma imagem tem texto alternativo. As imagens são PNG de 0,5 a 3,4 MB cada.

## Inconsistências de conteúdo (mantidas no site teste, para a Cedrus decidir)
- "20 anos de experiência" na home contra "26+ Anos de Atividade" nos indicadores.
- Indicador "5000+" com legenda "R$ 1,2 bilhão em Operações Financeiras Estruturadas".
- Erros de digitação: "reunem pareiros", "Menssagem", "Aracajú" e "Aracaju" na mesma ficha.
- Os números "01 310 910" etc. são CEPs. O site não tem telefone nem WhatsApp.
- Operações Especiais repete 9 dos 10 itens de Finanças Corporativas.
- O link "Seed" abre a tela de login do Runrun.it, ferramenta interna, no menu público.

## O que o site teste muda
Só a apresentação. Todo texto foi copiado literalmente (lista completa em inventario-conteudo-original.md); a única mudança de escrita é tipográfica, com títulos em caixa normal em vez de caixa alta.

**Paleta.** Duas cores tiradas do próprio logo: marinho #16163A como cor dominante (cabeçalhos de página, indicadores, rodapé) e cobre #BE8A62 como acento (botões, números, marcações). Fundo branco com faixas alternadas em #F4F1EC. Texto em #1D1E2C, secundário em #5B5D6E, os dois acima de 4,5:1 de contraste. Há tema escuro automático.

**Tipografia.** Cormorant Garamond nos títulos, que acompanha a serifa do logo; Inter no texto, legível em 16–17 px.

**Estrutura.** Home: carrossel com os quatro slides originais e botões, faixa de indicadores logo abaixo, bloco de 20 anos com as quatro áreas clicáveis (cada uma mostra quantos serviços tem e leva à seção), destaques de Parcerias e Investimento, endereços em grade. Quem Somos: texto em duas colunas, faixa de foto, missão em destaque. Produtos e Serviços: menu fixo das quatro áreas, cada área com contagem e lista em duas colunas. Contato: e-mail grande, formulário com os mesmos quatro campos, endereços. Faixa de chamada para contato antes do rodapé em todas as páginas.

**Técnica.** Imagens convertidas para WebP, texto alternativo, zoom liberado, menu móvel, navegação por teclado no carrossel. O formulário do teste não envia; no site final ele seria ligado ao contato@cedrus.com.br.

## Imagens (versão 3)
As fotos de banco do site original (aperto de mãos, moedas com gráfico, horizonte de Nova York em preto e branco) foram trocadas por fotos do Unsplash, que permite uso comercial gratuito sem atribuição obrigatória. A seleção prioriza as cidades onde a Cedrus tem escritório: a Ponte Estaiada e o rio Pinheiros em São Paulo abrem o site, e a Ponte 25 de Abril em Lisboa ilustra o slide de alcance global. Uma versão anterior com ilustrações em linha e mapa dos escritórios foi descartada.

| Onde | Foto |
|---|---|
| Slide 1 | photo-1645918899630-85e2f3132a84 (Ponte Estaiada, São Paulo) |
| Slide 2 | photo-1779700210487-a01758a3c55a (sala de reunião com vista da cidade) |
| Slide 3 | photo-1758519289074-9de36003622b (dois executivos analisando gráficos) |
| Slide 4 | photo-1558102400-72da9fdbecae (Ponte 25 de Abril, Lisboa) |
| Parcerias | photo-1758518731706-be5d5230e5a5 (equipe em reunião) |
| Investimento | photo-1486406146926-c627a92ad1ab (torres de vidro) |
| Quem Somos | photo-1554168848-228452c09d60 (São Paulo e rio Pinheiros) |
| Indicadores | photo-1764444218619-3dc7232b6192 (São Paulo ao entardecer) |

Os códigos são os identificadores das fotos em images.unsplash.com.
