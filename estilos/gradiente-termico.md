# Gradiente térmico (câmera infravermelha)

![Exemplo do estilo gradiente térmico](../exemplos/gradiente-termico.png)

**Quando usar:** incidentes, sobrecarga, "ponto quente", observabilidade, consumo de CPU e energia, pressão sobre pessoas. Mostra onde está o calor.

**Paleta:** mapa de cores de câmera térmica: azul profundo e roxo nas áreas frias, magenta e vermelho no meio, laranja, amarelo e quase branco nos pontos mais quentes.

**Textura:** brilho difuso, bordas suaves e borradas, granulação leve de sensor, como imagem infravermelha.

**Tipografia:** sem serifa branca e simples, ou fonte de interface de equipamento.

**Composição:** silhuetas de pessoas e objetos brilhando pelo calor sobre fundo frio. Elementos opcionais de interface de câmera térmica: mira no centro, escala de temperatura vertical na lateral e leituras curtas em graus.

**Evitar:** logotipos de fabricantes de câmeras, rostos realistas identificáveis.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo fotografia real de câmera térmica infravermelha, não ilustração. Tema: {TEMA}. Cena com: {ELEMENTOS}, mostrados como silhuetas e formas brilhando pelo calor sobre fundo frio, sem contornos nítidos nem traço de desenho: tudo é luz difusa, com bordas borradas e brilho que vaza para o fundo. Mapa de cores térmico contínuo: azul profundo e roxo nas áreas frias, magenta e vermelho no meio, laranja, amarelo e quase branco nos pontos mais quentes. Granulação leve de sensor. Interface discreta de câmera térmica: mira no ponto mais quente, escala de temperatura vertical na lateral e uma leitura curta em graus. Título em sem serifa branca e simples: "{FRASE_DA_CAPA}". Proporção 16:9. O único texto da arte é o título, legível e em português com a acentuação correta, mais no máximo uma leitura curta de temperatura. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível: {LOGOTIPOS}. Sem logotipos de fabricantes de câmeras, personagens conhecidos ou pessoas reais identificáveis. Sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: dois a quatro objetos ou pessoas; o ponto mais quente deve ser o centro da história (o servidor em pane, o engenheiro sobrecarregado).
- `{FRASE_DA_CAPA}`: a frase curta da capa, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.

## Variação: pôster de mapa de calor

![Exemplo da variação pôster de mapa de calor](../exemplos/gradiente-termico-poster.png)

Use quando um detalhe só conta a história (um olho, uma mão, um chip). Em vez da cena com silhuetas, é um close gigante, com verde e ciano no meio da escala e título em letras quadradas e pesadas sobre faixa preta.

```
Capa horizontal 16:9 para post em redes sociais em estilo pôster gráfico de mapa de calor. Tema: {TEMA}. Um único close muito ampliado, ocupando quase toda a capa, inspirado em: {ELEMENTOS}, renderizado como imagem de câmera térmica em alto contraste: vermelho e laranja no centro quente, depois amarelo, verde e ciano, até o azul e o preto nas bordas, com transições em faixas e granulação forte. Faixa preta no topo com o título em letras largas, quadradas e pesadas, em amarelo-esverdeado: "{FRASE_DA_CAPA}". Molduras finas e pequenos ícones geométricos nas margens, sem palavras. Proporção 16:9. O único texto da arte é o título, legível e em português com a acentuação correta, mais no máximo uma leitura curta de temperatura. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível: {LOGOTIPOS}. Sem logotipos de fabricantes de câmeras, personagens conhecidos ou pessoas reais identificáveis. Sem blocos de texto pequeno.
```

Nesta variação, `{ELEMENTOS}` leva um ou dois itens; os outros campos são preenchidos do mesmo jeito.
