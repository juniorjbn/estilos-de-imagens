# Gamer (interface de jogo, neon e HUD)

![Exemplo do estilo gamer](../exemplos/gamer.png)

**Quando usar:** agentes de IA, automação, competição, velocidade, métricas em tempo real.

**Paleta:** fundo escuro com neon ciano, magenta e verde-limão.

**Textura:** brilho de neon, linhas de varredura discretas, efeitos de luz.

**Tipografia:** futurista, em caixa alta, com contorno luminoso.

**Composição:** cena central com personagens ou robôs em ação, cercada por elementos de HUD: barras de status, minimapa, medidores, cards de personagem e alertas.

**Evitar:** interfaces copiadas de jogos reais, personagens conhecidos, logotipos de consoles.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estética de interface de jogo moderno, com neon e HUD. Tema: {TEMA}. Cena central com: {ELEMENTOS}, cercada por elementos de HUD (barras de status, minimapa, medidores, cards de personagem e um alerta piscando). Fundo escuro com neon ciano, magenta e verde-limão, brilho e linhas de varredura discretas. Título grande em tipografia futurista, caixa alta e contorno luminoso: "{FRASE_DA_CAPA}". Proporção 16:9. O único texto da arte é o título, legível e em português com a acentuação correta, mais no máximo uma etiqueta curta. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível: {LOGOTIPOS}. Sem interfaces de jogos reais, personagens conhecidos ou pessoas reais. Sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: três a cinco personagens ou objetos em ação ligados ao tema.
- `{FRASE_DA_CAPA}`: a frase curta da capa, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
