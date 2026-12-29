# Cores vibrantes (blocos saturados em contraste pop)

![Exemplo do estilo cores vibrantes](../exemplos/cores-vibrantes.png)

**Quando usar:** posts que precisam parar o dedo no feed — alerta, polêmica, número forte, comparativo, opinião direta; quando a energia importa mais que a elegância. Diferente do maximalismo, que empilha muitos elementos, padrões e referências até o excesso: aqui são poucas formas chapadas grandes e cor pura, sem acúmulo. Diferente do supergrafismo, que é grafismo ambiental em escala arquitetônica, faixas e letras pintadas no espaço: aqui o bloco de cor é fundo e forma gráfica plana de pôster. Diferente do flat-geometrico, que é geometria calma, paleta contida e equilíbrio editorial: aqui a saturação e o contraste são elétricos e propositalmente desconfortáveis. Diferente do neo-brutalismo, que usa bordas pretas grossas, sombra dura deslocada e cara de interface crua: aqui não há contorno preto nem sombra — só cor contra cor.

**Paleta:** duotone ou tríade elétrica de cores saturadas contrastantes — magenta com amarelo, azul royal com laranja, verde-limão com violeta, vermelho com turquesa; branco ou preto só para o título respirar.

**Textura:** chapada e lisa, vetor puro, sem grão, sem degradê suave e sem sombra realista; no máximo um degradê curto e saturado dentro de uma forma.

**Tipografia:** sem serifa pesada e condensada ou expandida, caixa alta, enorme, ocupando boa parte da arte; o título é parte do bloco de cor, vazado ou em cor oposta. No máximo um rótulo curto secundário.

**Composição:** dois ou três blocos de cor grandes dividindo a arte em diagonal, faixa ou recorte orgânico simples; formas chapadas grandes (círculo, arco, estrela de pontas, seta) como acento; elemento do tema simplificado em silhueta ou ícone chapado; título gigante encostado na borda.

**Evitar:** paleta pastel ou dessaturada, degradê suave, fotografia, sombra realista, contorno preto grosso, muitos elementos pequenos, padrões acumulados, texto miúdo.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo cores vibrantes, pôster pop de blocos saturados. Tema: {TEMA}. Arte vetorial chapada e lisa, sem grão e sem sombra realista, dividida em dois ou três blocos grandes de cor saturada e contrastante em duotone ou tríade elétrica, com formas chapadas grandes como acento. Elemento do tema simplificado em silhueta ou ícone chapado, grande: {ELEMENTOS}. Título enorme em sem serifa pesada, caixa alta, em cor oposta ao fundo ou vazado no bloco de cor: "{FRASE_DA_CAPA}". No máximo um rótulo curto secundário. Proporção 16:9. O único texto legível da arte é o título, em português com a acentuação correta, mais no máximo um rótulo curto. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível, pequeno em um canto: {LOGOTIPOS}. Sem personagens conhecidos ou pessoas reais, sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: um elemento principal simplificável em silhueta chapada (um sino de alerta, um relógio, um servidor), mais no máximo duas formas grandes de acento.
- `{FRASE_DA_CAPA}`: título curto e direto, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
