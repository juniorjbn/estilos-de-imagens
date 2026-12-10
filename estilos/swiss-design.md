# Swiss design (estilo tipográfico internacional)

![Exemplo do estilo swiss design](../exemplos/swiss-design.png)

**Quando usar:** conceitos de arquitetura, políticas, segmentação, padrões, governança. Assuntos que ficam melhor como diagrama abstrato do que como cena.

**Paleta:** fundo branco ou off-white, vermelho puro e preto. Um azul é opcional.

**Textura:** nenhuma; superfícies chapadas e limpas.

**Tipografia:** sem serifa neo-grotesca, grande, alinhada à esquerda, com pesos contrastantes.

**Composição:** assimétrica, sobre grade rígida e visível. Um único elemento gráfico abstrato representa o conceito (por exemplo, uma grade de quadrados para namespaces). Muito espaço em branco organizado pela grade.

**Evitar:** ilustração figurativa detalhada, sombras, gradientes, texturas.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo tipográfico internacional suíço, com grade rígida e composição assimétrica. Tema: {TEMA}. Representar o conceito de forma abstrata com formas geométricas simples (quadrados, círculos, linhas e setas) inspiradas em: {ELEMENTOS}. Fundo branco ou off-white, vermelho puro e preto, com um azul opcional. Superfícies chapadas, sem sombras nem gradientes. Título grande alinhado à esquerda, em sem serifa neo-grotesca com pesos contrastantes: "{FRASE_DA_CAPA}". Proporção 16:9. O único texto da arte é o título, legível e em português com a acentuação correta, mais no máximo uma etiqueta curta. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível: {LOGOTIPOS}. Sem personagens conhecidos ou pessoas reais. Sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: três a cinco objetos ou conceitos que viram formas geométricas.
- `{FRASE_DA_CAPA}`: a frase curta da capa, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
