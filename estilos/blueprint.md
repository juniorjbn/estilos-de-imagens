# Blueprint (planta técnica em cianotipia)

![Exemplo do estilo blueprint](../exemplos/blueprint.png)

**Quando usar:** arquitetura, desenho de plataforma, como funciona por dentro, migração, planejamento, pós-incidente.

**Paleta:** azul-cobalto profundo com linhas brancas. No máximo uma cor de alerta, vermelho ou laranja, no ponto que importa.

**Textura:** papel de cianotipia com grade fina, dobras, manchas leves do processo e bordas irregulares.

**Tipografia:** letras técnicas de desenho à régua, em caixa alta, brancas, grossas e com contorno duplo, de ponta a ponta da capa.

**Composição:** um objeto só, muito grande, desenhado como máquina em vista explodida: as peças internas flutuam em fila no mesmo eixo diagonal, ligadas por linhas tracejadas. Linhas de cota, setas e marcas de corte completam a prancha.

**Evitar:** vários objetos pequenos soltos pela prancha, título fino, sombreado, degradê e 3D realista, números e siglas inventados nas cotas, carimbo com texto falso.

## Prompt

```
Capa horizontal 16:9 para post em redes sociais em estilo blueprint, planta técnica em cianotipia. Tema: {TEMA}. Um único objeto principal, muito grande, ocupa dois terços da capa: uma máquina em vista explodida isométrica, com placas, engrenagens, parafusos e módulos internos separados e flutuando em fila ao longo do mesmo eixo diagonal, ligados por linhas tracejadas. Essa máquina é montada a partir de: {ELEMENTOS}. Muito detalhe mecânico nas peças. Só traço: linhas brancas precisas, com contornos principais bem grossos e detalhes finos, sobre papel azul-cobalto profundo com grade fina. Linhas de cota, setas, círculos de detalhe e marcas de corte, todas sem números e sem palavras. Uma única peça, a que está com problema, em vermelho-alaranjado e puxada para fora da fila. Dobras de papel e manchas leves de cianotipia. Título gigante em letras técnicas de desenho à régua, brancas, grossas e em contorno duplo, ocupando toda a largura da capa no topo, com um quarto da altura: "{FRASE_DA_CAPA}". Proporção 16:9. O único texto da arte é o título, legível e em português com a acentuação correta, mais no máximo uma etiqueta curta. Inclua o logotipo das tecnologias ou empresas citadas no tema, fiel e reconhecível: {LOGOTIPOS}. Sem números inventados, siglas falsas, personagens conhecidos ou pessoas reais. Sem blocos de texto pequeno.
```

## Como preencher

- `{TEMA}`: uma frase dizendo o assunto do post.
- `{ELEMENTOS}`: a máquina principal e duas ou três peças que saem de dentro dela. Escreva como uma máquina só, não como lista de objetos soltos.
- `{FRASE_DA_CAPA}`: a frase curta da capa, em caixa alta, de preferência com até 25 caracteres.
- `{LOGOTIPOS}`: os logotipos das tecnologias ou empresas do post (por exemplo, Kubernetes, Vault, AWS). Se o post não falar de nenhuma, apague a frase do logotipo do prompt.
- Para variar, troque "vista explodida" por "corte transversal" ou por "planta baixa vista de cima".
