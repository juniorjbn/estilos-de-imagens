# Pincel (lettering manuscrito que ocupa a capa inteira)

![Exemplo do estilo pincel](../exemplos/pincel.png)

**Quando usar:** opinião forte, provocação, frase de efeito. Use quando a frase da capa é mais importante que a imagem.

**Paleta:** duas ou três cores: vermelho, preto e branco de papel, ou azul com rosa sobre branco.

**Textura:** tinta grossa com marcas de cerda, falhas e respingos, papel amassado de cartaz colado na rua.

**Tipografia:** letras de pincel enormes e irregulares, que preenchem quase toda a capa. A letra é a imagem.

**Composição:** título em duas ou três linhas ocupando cerca de 80% da área, com um único objeto do tema no espaço que sobra ao lado da linha mais curta e rabiscos curtos em volta: sublinhados, setas e raios.

**Evitar:** desenho no lugar de letra ou por cima dela, fonte digital que imita pincel, vários objetos, papel quadriculado e post-its (esses são do escrito à mão).

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo cartaz de rua pintado à mão com pincel. Tema: {TEMA}. O título é a própria imagem: letras enormes e irregulares, pintadas com pincel largo e tinta grossa, com marcas de cerda e falhas, em duas ou três linhas que ocupam cerca de 80% da capa: "{FRASE_DA_CAPA}". Todas as letras ficam inteiras e à vista: nenhum desenho cobre nem substitui letra. No espaço que sobra ao lado da linha mais curta, um único objeto pequeno, desenhado em preto com pincel, inspirado em: {ELEMENTOS}. Rabiscos curtos em volta, como sublinhados, setas e raios, sem palavras. Fundo de papel branco amassado, de cartaz colado na rua, com respingos de tinta. Paleta: vermelho, preto e branco de papel. Proporção 16:9. O único texto da arte é o título, legível e em português com a acentuação correta, mais no máximo uma anotação curta. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível: {LOGOTIPOS}. Sem personagens conhecidos ou pessoas reais. Sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: um objeto só. Com mais de um, o gerador tende a cobrir letras do título.
- `{FRASE_DA_CAPA}`: a frase curta da capa, em caixa alta, de preferência com até 20 caracteres. Quanto mais curta, maior a letra.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
- Para variar, troque a paleta por azul e rosa sobre branco, ou preto sobre amarelo.
