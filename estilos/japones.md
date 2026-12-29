# Japonês (design gráfico clássico e wabi-sabi editorial)

![Exemplo do estilo japonês](../exemplos/japones.png)

**Quando usar:** temas de calma, precisão, simplicidade, observabilidade, cultura de engenharia, "menos é mais" e respeito pelo processo. Diferente do superflat, que é pop fofo e saturado de cultura otaku, aqui é o design gráfico japonês clássico e editorial: respiro, assimetria e tinta sobre papel. Diferente do anime, não há personagem nem narrativa ilustrada — há símbolo, espaço e gesto. Diferente do minimalismo genérico ocidental, que tende à grade simétrica e ao branco clínico, aqui o vazio é wabi-sabi: papel com textura, imperfeição da pincelada e equilíbrio assimétrico. E diferente do swiss-design, que é grade racional, tipografia neutra e alinhamento rigoroso, aqui a composição é intuitiva e vertical, com o acento de um selo hanko.

**Paleta:** papel washi creme ou off-white como fundo dominante, tinta sumi preta ou carvão, e um único acento forte — vermelho sol nascente — usado com parcimônia num círculo, faixa ou selo; no máximo um tom terroso secundário.

**Textura:** papel washi com fibra visível, pincelada de tinta sumi com bordas irregulares e variação de densidade, impressão fosca sem brilho.

**Tipografia:** título em português, horizontal e bem legível, em sem serifa elegante ou serifada fina com muito espaçamento entre letras, pequeno em relação à arte e cercado de respiro. Nenhum texto vertical legível e nenhum kanji decorativo legível: o selo hanko é apenas uma mancha vermelha abstrata, sem caracteres.

**Composição:** muito espaço vazio intencional, composição assimétrica com o elemento principal deslocado para um canto ou terço, verticalidade sugerida por uma faixa, coluna de formas ou elemento alongado; círculo vermelho como sol nascente ou ponto focal; selo hanko pequeno como acento final, no canto oposto ao elemento principal.

**Evitar:** personagem de anime, cores saturadas de pop, kanji ou texto japonês legível inventado, simetria perfeita, fundo branco clínico sem textura, muitos elementos, texto pequeno ou corrido.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo design gráfico japonês clássico, editorial wabi-sabi. Tema: {TEMA}. Fundo de papel washi creme com fibra visível e muito espaço vazio intencional. Composição assimétrica e calma, com verticalidade sugerida: {ELEMENTOS}, desenhado com pincelada de tinta sumi preta de bordas irregulares, deslocado para um terço da arte, acompanhado de um círculo vermelho sol nascente como único acento forte de cor e de um pequeno selo hanko vermelho abstrato, sem nenhum caractere legível, no canto oposto. Título em português, horizontal, bem legível, em tipografia elegante com espaçamento generoso entre letras, cercado de respiro: "{FRASE_DA_CAPA}". Proporção 16:9. O único texto legível da arte é o título, em português com a acentuação correta, mais no máximo um rótulo curto. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível, pequeno e discreto num canto: {LOGOTIPOS}. Sem personagens conhecidos ou pessoas reais, sem kanji ou texto japonês legível, sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: um único elemento simbólico e simples (uma montanha-servidor, uma onda, um círculo de nós ligados) que funcione como pincelada; quanto menos objetos, melhor.
- `{FRASE_DA_CAPA}`: título curto, de preferência com até 25 caracteres, para caber com respiro e espaçamento entre letras.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
