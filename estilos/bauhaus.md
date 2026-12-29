# Bauhaus (geometria primária e grade funcional)

![Exemplo do estilo Bauhaus](../exemplos/bauhaus.png)

**Quando usar:** posts de fundamentos, arquitetura, princípios e "menos, mas melhor" — quando a ideia é mostrar que o sistema se reduz a poucas peças bem combinadas. É a escola Bauhaus (1919–1933): círculo, triângulo e quadrado como vocabulário, cores primárias, grade funcional e tipografia geométrica, forma seguindo a função. Diferente do construtivismo soviético, que é fotomontagem, diagonal agressiva, vermelho de propaganda e figura humana recortada, aqui não há foto nem retórica política: só geometria abstrata e equilíbrio. Diferente do swiss-design, que é grade neutra, muito branco, fotografia e tipografia invisível a serviço da informação, aqui a grade é visível como composição e as formas primárias são as protagonistas, não o texto. Diferente do supergrafismo, que é gesto grande e expressivo, aqui cada forma é elementar e medida, nada gestual. E diferente do flat-geométrico contemporâneo, que é ilustração corporativa macia com gradientes e personagens, aqui é cartaz de época: chapado, primário, sem gradiente e sem personagem.

**Paleta:** vermelho, azul e amarelo primários com preto, sobre fundo creme ou papel envelhecido; no máximo um tom de apoio (cinza ou bege). Nada de pastel, neon ou gradiente.

**Textura:** chapado de serigrafia/cartaz impresso, com leve textura de papel e tinta; sem sombra, sem volume, sem brilho.

**Tipografia:** sem serifa geométrica (espírito Futura/Josef Albers), caixa alta ou baixa bem espaçada, alinhada à grade, às vezes acompanhando uma diagonal ou a borda de uma forma. Título curto, tratado como mais um bloco da composição.

**Composição:** grade funcional visível: círculo, triângulo e quadrado grandes combinados como peças — um pode virar o elemento do tema (a lua é o círculo, o alerta é o triângulo, o servidor é o quadrado); uma diagonal ocasional corta a composição e cria tensão; título alinhado a uma das formas ou à grade, com muito papel creme respirando ao redor.

**Evitar:** fotografia e fotomontagem (isso vira construtivismo), grade invisível com texto dominando (isso vira swiss-design), gradientes, sombras, volume 3D, personagens, cores pastel ou neon, ornamento, texto miúdo.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo Bauhaus, cartaz da escola Bauhaus (1919-1933) em serigrafia chapada sobre papel creme levemente texturizado. Tema: {TEMA}. Composição de grade funcional visível feita só de geometria primária grande — círculo, triângulo e quadrado — em vermelho, azul e amarelo primários com preto, sem gradiente, sem sombra e sem volume, com uma diagonal ocasional cortando a composição. As formas primárias representam o tema: {ELEMENTOS}. Muito papel creme respirando ao redor das formas. Título curto em sem serifa geométrica, caixa alta, bem espaçado e alinhado à grade ou à borda de uma forma, grande e legível: "{FRASE_DA_CAPA}". No máximo um rótulo curto secundário. Proporção 16:9. O único texto legível da arte é o título, em português com a acentuação correta, mais no máximo um rótulo curto. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível, pequeno em um canto: {LOGOTIPOS}. Sem fotografia ou fotomontagem, sem gradientes, sem sombras, sem personagens conhecidos ou pessoas reais, sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: traduza o tema para as três formas primárias (por exemplo: a lua como círculo vermelho, o alerta como triângulo amarelo, o servidor como quadrado azul), mais no máximo um elemento secundário simples.
- `{FRASE_DA_CAPA}`: título curto e direto, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
