# Dithering (imagem em pontos, bitonal)

![Exemplo do estilo dithering](../exemplos/dithering.png)

**Quando usar:** temas de dados, compressão, baixo nível, privacidade, vigilância, imagem "processada pela máquina". Funciona muito bem com retratos, esculturas e objetos isolados.

**Paleta:** só duas cores: uma tinta forte (azul cobalto, vermelho vivo ou preto) sobre um fundo chapado claro (creme, rosa claro ou cinza claro). Variação: branco sobre fundo azul cobalto.

**Textura:** a imagem inteira é formada por pontos e quadradinhos de dithering (padrão ordenado ou difusão de erro), sem tons contínuos. Áreas claras viram pontos espaçados e áreas escuras viram pontos densos.

**Tipografia:** sem serifa simples e limpa, ou fonte monoespaçada pequena de interface, na cor da tinta.

**Composição:** um único elemento grande e recortado (rosto, busto, objeto) ocupando boa parte da arte, com bastante fundo chapado em volta. Alguns pixels soltos podem "escapar" da figura.

**Evitar:** mais de duas cores, gradientes suaves, cenários cheios, interface de jogo (isso é pixel art, outro estilo).

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo dithering bitonal: uma fotografia convertida para 1 bit e ampliada, em que a imagem inteira é formada por pontos e quadradinhos grandes e bem visíveis de dithering (padrão ordenado ou difusão de erro). Nada de linhas de contorno, traço de desenho ou tons contínuos: sombras viram pontos densos e luzes viram pontos espaçados. Tema: {TEMA}. Um único elemento fotográfico grande e recortado, inspirado em: {ELEMENTOS}, ocupando boa parte da arte, com bastante fundo chapado ao redor e alguns pixels soltos escapando da figura. Paleta de apenas duas cores: tinta azul cobalto sobre fundo creme claro. Título em sem serifa simples e limpa, na cor da tinta: "{FRASE_DA_CAPA}". Proporção 16:9. O único texto da arte é o título, legível e em português com a acentuação correta, mais no máximo uma etiqueta curta em fonte monoespaçada. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível: {LOGOTIPOS}. Sem personagens conhecidos ou pessoas reais. Sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: um ou dois objetos fortes; o estilo funciona melhor com um elemento só.
- `{FRASE_DA_CAPA}`: a frase curta da capa, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
- Para variar a paleta, troque "tinta azul cobalto sobre fundo creme claro" por "tinta vermelha sobre fundo cinza claro" ou "tinta preta sobre fundo rosa claro".
