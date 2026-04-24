## Leitura Complementar Obrigatória: Performance e Acessibilidade Visual

**1. O Gargalo das Requisições HTTP e os Mosaicos (CSS Sprites)**
No design web, cada imagem inserida em uma página através da tag `<img>` ou via CSS exige uma requisição HTTP separada ao servidor. Se você tem 20 ícones diferentes no seu layout, são 20 viagens ao servidor, o que torna o carregamento da página lento. 
Para resolver isso, a indústria adotou a técnica de **Mosaico de Imagens (CSS Sprites)**. Consiste em agrupar todos os ícones em um único arquivo de imagem. No CSS, aplicamos essa mesma imagem como `background-image` em vários elementos, e utilizamos a propriedade `background-position` (eixos X e Y) para exibir apenas o pedaço do mosaico correspondente àquele ícone. Resultado: 1 única requisição HTTP para 20 ícones.

**2. Substituição de Imagens (Image Replacement) e Acessibilidade**
Muitas vezes, a equipe de design cria uma logomarca cheia de efeitos e tipografias complexas que não podem ser reproduzidas com texto comum em HTML. A reação instintiva do desenvolvedor amador é apagar a tag `<h1>` e colocar um `<img>` no lugar. **Isso destrói o SEO (Otimização para Buscadores) e a acessibilidade da página.**
A técnica profissional é o **Image Replacement**: mantemos o texto dentro do `<h1>` (para que o Google e os leitores de tela leiam a informação perfeitamente) e usamos o CSS para "esconder" esse texto da visão humana, enquanto exibimos a imagem da logomarca como plano de fundo (`background`).

**3. O CSS e as Sombras por Mosaico**
Antes de propriedades modernas como `box-shadow` terem amplo suporte, as sombras projetadas e os efeitos de profundidade em contêineres também eram feitos através de mosaicos. Uma fina fatia de imagem contendo o degradê da sombra era repetida no eixo Y (`background-repeat: repeat-y`) ao longo de uma "falsa coluna" para simular profundidade, unindo design sofisticado com baixo consumo de banda.

---

## Lista de Exercícios: Otimização de Assets

Neste laboratório, vocês trabalharão com um layout que contém uma Logomarca e um Menu de Redes Sociais. Vocês não podem adicionar nenhuma tag `<img>` ao HTML. Tudo deve ser resolvido via CSS.

**Atividades Práticas:**

1.  **A Preparação:** Abra o arquivo `index.html`. Note que o cabeçalho possui um `<h1>` com o texto "TechCorp" e o menu possui links com textos "Facebook", "Twitter" e "LinkedIn".
2.  **Image Replacement (Substituição de Imagem):** No seu CSS, estilize o `<h1>`. Defina uma largura e altura fixas (ex: 200px por 80px) e coloque a imagem na variavel --logo como imagem de fundo. 
3.  **Escondendo o Texto (O Hack Acessível):** Ainda no `<h1>`, aplique técnica `color: transparent`). O texto deve desaparecer visualmente, mas permanecer no HTML.
4.  **O Mosaico de Redes Sociais (CSS Sprite):** Vocês receberam um arquivo chamado `logos-redes-sociais.webp`. Configure os links `<a>` do menu para terem o tamanho exato de um ícone (ex: 64x64px).
5.  **A Matemática do Sprite:** Aplique a mesma imagem de fundo em todos os links. Em seguida, crie classes específicas (ex: `.icon-facebook`, `.icon-twitter`) e altere apenas o `background-position` (ex: `0 0`, `-64px 0`, `calc(var(--largura-logo) * -2) calc(var(--altura-logo) * -1)`) para revelar o ícone correto em cada link, escondendo o texto da mesma forma que fizemos na logomarca.

## Exemplo
![Exemplo de como deve ficar](exemplo.png)


---

## Fontes de Consulta e Bibliografia Recomendada
* MEYER, E. *Smashing CSS - técnicas profissionais para um layout moderno*. Porto Alegre: Bookman, 2011. (Capítulo focado em Backgrounds e CSS Sprites).
* Diretrizes WCAG 2.0 (Nível de Prioridade 1): Fornecimento de equivalentes em texto para elementos não-textuais.
* MDN Web Docs: Técnicas de Substituição de Imagem (Image Replacement).
