# Memphis (padrão lúdico pós-moderno dos anos 80)

![Exemplo do estilo Memphis](../exemplos/memphis.png)

**Quando usar:** posts leves, irônicos ou de bastidores, anúncios de evento e comunidade, temas em que o caos pode virar brincadeira visual — plantão, fila de alerta, bagunça de dependências. É o estilo do Grupo Memphis (Milão, anos 80): formas geométricas espalhadas como confete sobre fundo claro, sem hierarquia rígida. Diferente do supergrafismo, que é gesto gráfico grande e expressivo ocupando a capa inteira, aqui o padrão é miúdo, repetido e decorativo, como papel de parede. Diferente do flat-geométrico, que é limpo, corporativo e com poucas formas alinhadas, aqui as formas brigam de propósito: zigue-zagues, squiggles (linhas onduladas), semicírculos, triângulos e pontos em cores que não combinam "direito". Diferente do neo-brutalismo, que usa bordas pretas grossas, sombras duras e blocos de interface, aqui não há contorno pesado nem sombra deslocada — é confete solto sobre fundo claro. E diferente do polka-dots, que repete um único motivo (a bolinha) em grade regular, aqui cada forma é diferente e a distribuição é aleatória, como confete jogado.

**Paleta:** fundo claro (branco quente, creme ou rosa bem pálido) com formas em cores primárias e pastel misturadas sem cerimônia: vermelho, azul elétrico, amarelo, rosa chiclete, verde-água, lilás e preto em detalhes pequenos.

**Textura:** chapado e limpo, como serigrafia ou laminado plástico dos anos 80; sem grão, sem sombra realista, no máximo uma sombra chapada discreta sob o elemento principal.

**Tipografia:** sem serifa pesada e divertida, caixa alta, letras grandes e espaçadas, às vezes com uma palavra em cor diferente ou levemente inclinada. Nada de serifada nem de fonte corporativa fina.

**Composição:** padrão de confete geométrico espalhado por toda a capa, com um elemento central simples e reconhecível (um objeto, um ícone grande) flutuando no meio das formas; título grande no topo ou na base, integrado ao padrão, sem caixa atrás. Sensação de festa desorganizada, mas com o título sempre legível — deixe uma faixa do fundo mais limpa atrás do texto.

**Evitar:** fundo escuro, gradientes, fotografia realista, bordas pretas grossas e sombras duras (isso vira neo-brutalismo), grade alinhada e poucas formas (isso vira flat-geométrico), um único motivo repetido em fileiras (isso vira polka-dots), texto miúdo espalhado entre as formas.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo Memphis, design pós-moderno do Grupo Memphis dos anos 80. Tema: {TEMA}. Fundo claro liso (branco quente, creme ou rosa bem pálido) coberto por padrão lúdico de confete geométrico espalhado aleatoriamente: triângulos, semicírculos, zigue-zagues, linhas onduladas (squiggles), pontos, cruzes e arcos em vermelho, azul elétrico, amarelo, rosa chiclete, verde-água, lilás e pequenos detalhes pretos, tudo chapado, sem gradiente e sem sombra realista. No centro, flutuando entre as formas, um elemento principal simples e grande, desenhado em formas chapadas: {ELEMENTOS}. Título grande em sem serifa pesada e divertida, caixa alta, sobre uma faixa do fundo mais limpa para continuar legível: "{FRASE_DA_CAPA}". No máximo um rótulo curto secundário. Proporção 16:9. O único texto legível da arte é o título, em português com a acentuação correta, mais no máximo um rótulo curto. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível, pequeno em um canto: {LOGOTIPOS}. Sem fundo escuro, sem fotografia realista, sem bordas pretas grossas, sem personagens conhecidos ou pessoas reais, sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: um objeto principal simples, desenhável em formas chapadas (um pager, um sino de alerta, um servidor, uma xícara), mais dois ou três elementos pequenos ligados ao tema que possam virar parte do confete.
- `{FRASE_DA_CAPA}`: título curto e bem-humorado, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
