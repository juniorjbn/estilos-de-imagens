# Mistura de fontes (font mixing, pôster tipográfico)

![Exemplo do estilo mistura de fontes](../exemplos/mistura-de-fontes.png)

**Quando usar:** capas em que a própria tipografia é a piada, o contraste ou a ideia — perguntas, listas, comparações, temas com várias vozes ou camadas (stacks, ferramentas, papéis num time). Cada palavra (ou até cada letra) do título entra numa fonte diferente: serifada clássica, manuscrita, condensada, display pesada, monoespaçada. Diferente da tipografia-luxo, que busca refinamento com uma serifada elegante e respiro: aqui o efeito é o choque deliberado entre fontes. Diferente do brutalismo, que é cru, pesado e de impacto com uma sans dominante e grade quebrada: aqui o fundo é simples e o contraste é tipográfico, não de layout agressivo. Diferente do maximalismo, que empilha cor, padrão e elemento em tudo: aqui quase só há texto sobre fundo limpo. E diferente do editorial, que organiza título, subtítulo e texto corrido como página de revista: aqui não há texto de apoio, só o título-pôster.

**Paleta:** fundo simples e claro (creme, branco quente, papel) ou um tom sólido escuro, com as palavras em preto e uma ou duas cores de acento (vermelho, azul, mostarda) distribuídas entre as fontes — a cor reforça a troca de voz, não vira arco-íris.

**Textura:** papel liso de pôster impresso, com leve grão; sem fotografia de fundo competindo com as letras. Um ou dois elementos gráficos pequenos (seta, sublinhado à mão, asterisco) no máximo.

**Tipografia:** é a protagonista. Misture de três a cinco famílias contrastantes no mesmo título: serifada clássica, manuscrita ou caligráfica, condensada alta, display pesada, monoespaçada de terminal. Hierarquia pelo contraste de fonte, peso, tamanho e caixa (alta/baixa), com as palavras-chave maiores. Legibilidade acima de tudo: cada fonte precisa ser lida de imediato, inclusive os acentos do português.

**Composição:** pôster tipográfico — o título ocupa quase todo o quadro, em linhas empilhadas com alinhamentos variados (esquerda, centro, uma palavra deslocada), tamanhos bem diferentes entre linhas. Elementos do tema entram pequenos, como coadjuvantes nos espaços livres, nunca atrás do texto.

**Evitar:** fontes parecidas demais entre si (o contraste some), mais de cinco famílias, fundo fotográfico ou padrão carregado, texto corrido ou miúdo, letras decorativas ilegíveis, acentos omitidos ou trocados ao trocar de fonte.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo mistura de fontes (font mixing), pôster tipográfico em que a tipografia é a protagonista. Tema: {TEMA}. Fundo simples e liso de papel creme, com leve grão de impressão, sem cenário fotográfico. Título gigante ocupando quase todo o quadro, em linhas empilhadas com alinhamentos e tamanhos variados, cada palavra numa fonte claramente diferente — serifada clássica, manuscrita, condensada alta, display pesada e monoespaçada — com hierarquia pelo contraste de fonte, peso e cor (preto com um ou dois acentos): "{FRASE_DA_CAPA}". Todas as fontes perfeitamente legíveis, com a acentuação do português correta em cada palavra. Elementos pequenos do tema nos espaços livres, como coadjuvantes, sem ficar atrás do texto: {ELEMENTOS}. Proporção 16:9. O único texto legível da arte é o título, em português com a acentuação correta, mais no máximo um rótulo curto. Sem blocos de texto pequeno. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível, pequeno num canto: {LOGOTIPOS}. Sem personagens conhecidos ou pessoas reais.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: dois ou três objetos pequenos ligados ao tema, para ocupar os espaços livres sem competir com o título.
- `{FRASE_DA_CAPA}`: título curto, de preferência com 3 a 5 palavras, para cada palavra poder ganhar uma fonte própria sem perder legibilidade.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
