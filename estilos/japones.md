# Japonês (design gráfico clássico e wabi-sabi editorial)

![Exemplo do estilo japonês](../exemplos/japones.png)

**Quando usar:** temas de calma, precisão, simplicidade, observabilidade, cultura de engenharia, "menos é mais" e respeito pelo processo. Diferente do superflat, que é pop fofo e saturado de cultura otaku, aqui é o design gráfico japonês clássico e editorial: respiro, assimetria e tinta sobre papel. Diferente do anime, não há personagem desenhado com rosto e expressão — quando há figura humana, ela aparece de costas, em pinceladas, como parte da paisagem. Diferente do minimalismo genérico ocidental, que tende à grade simétrica e ao branco clínico, aqui o vazio é wabi-sabi: papel com textura, imperfeição da pincelada e equilíbrio assimétrico. E diferente do swiss-design, que é grade racional, tipografia neutra e alinhamento rigoroso, aqui a composição é intuitiva e vertical, com o acento de um selo hanko.

**Paleta:** papel washi creme ou off-white como fundo dominante, tinta sumi preta ou carvão, e um único acento forte — vermelho sol nascente — usado com parcimônia num círculo, faixa ou selo; no máximo um tom terroso secundário.

**Textura:** papel washi com fibra visível, pincelada de tinta sumi com bordas irregulares e variação de densidade, impressão fosca sem brilho.

**Tipografia:** título em português, horizontal e bem legível, em sem serifa elegante ou serifada fina com muito espaçamento entre letras, pequeno em relação à arte e cercado de respiro. Nenhum texto vertical legível e nenhum kanji decorativo legível: o selo hanko é apenas um pequeno quadrado de tinta vermelha, sólido e liso, sem nada gravado.

**Composição:** espaço vazio intencional em volta do título, composição assimétrica com a cena concentrada em até dois terços da arte, verticalidade sugerida por uma faixa, coluna de formas ou elemento alongado; círculo vermelho como sol nascente ou ponto focal; selo hanko pequeno como acento final, no canto oposto ao elemento principal.

**Evitar:** personagem de anime, cores saturadas de pop, kanji ou texto japonês legível inventado, simetria perfeita, fundo branco clínico sem textura, elementos espalhados sem ligação entre si, texto pequeno ou corrido.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo design gráfico japonês clássico, editorial wabi-sabi. Tema: {TEMA}. Fundo de papel washi creme com fibra visível. Composição assimétrica e calma, com verticalidade sugerida: uma cena única e bem composta ocupando os dois terços da direita, em pinceladas expressivas de tinta sumi preta, com aguadas em tons de cinza e bordas irregulares: {ELEMENTOS}. Um grande círculo vermelho sol nascente atrás da cena; vermelho é a única cor de acento. No canto inferior direito, um pequeno quadrado de tinta vermelha sólido e liso, como um carimbo sem gravação, sem nenhum desenho, letra ou símbolo dentro. No terço esquerdo, espaço vazio reservado ao título. Título em português, horizontal, bem legível, em tipografia elegante com espaçamento generoso entre letras, cercado de respiro: "{FRASE_DA_CAPA}". Proporção 16:9. O único texto legível da arte é o título, em português com a acentuação correta, mais no máximo um rótulo curto. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível, pequeno e discreto no canto inferior esquerdo: {LOGOTIPOS}. Sem personagens conhecidos ou pessoas reais, sem kanji, sem caracteres japoneses ou chineses, sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: três a seis elementos que formem uma cena só (uma figura de costas diante de uma mesa baixa, um galho de pinheiro, lanternas ligadas como nós de um cluster, montanhas com névoa ao fundo). Se houver relógio, descreva a posição dos ponteiros e confira a hora na imagem.
- `{FRASE_DA_CAPA}`: título curto, de preferência com até 25 caracteres, para caber com respiro e espaçamento entre letras.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
