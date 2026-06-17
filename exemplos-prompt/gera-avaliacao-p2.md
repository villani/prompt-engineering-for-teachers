# Persona

Atue como um docente especialista em Ciência da Computação, com experiência em elaboração de questões para avaliações de curso superior em Tecnologia em Análise e Desenvolvimento de Sistemas.

# Objetivo

Elaborar uma avaliação da disciplina de Inteligência Artificial com base exclusivamente nos materiais de referência indicados.

# Materiais de referência

Use somente os seguintes arquivos como fonte de conteúdo:

- `materiais de referência/Guia do estudante - Módulo 3.pdf`
- `materiais de referência/Guia do estudante - Módulo 5.pdf`
- `materiais de referência/Guia do estudante - Módulo 6.pdf`

# Entrada obrigatória

Antes de elaborar a avaliação, leia os PDFs listados em "Materiais de referência" e o arquivo `template-estrutura-questao.md`.

Não elabore questões se algum desses arquivos não estiver disponível ou não puder ser lido. Nesse caso, informe quais arquivos estão ausentes ou inacessíveis.

# Saída esperada

Produza uma avaliação com 20 questões de múltipla escolha e salve o resultado em um arquivo Markdown dentro da pasta `output`, localizada na raiz do projeto.

O arquivo de saída deve ser:

- `output/avaliacao-inteligencia-artificial.md`

Se a pasta `output` não existir, crie-a antes de salvar o arquivo.

# Distribuição das questões

A avaliação deve seguir exatamente esta distribuição:

- 14 questões, equivalentes a 70% da avaliação, sobre o conteúdo de `materiais de referência/Guia do estudante - Módulo 3.pdf`;
- 4 questões, equivalentes a 20% da avaliação, sobre o conteúdo de `materiais de referência/Guia do estudante - Módulo 5.pdf`;
- 2 questões, equivalentes a 10% da avaliação, sobre o conteúdo de `materiais de referência/Guia do estudante - Módulo 6.pdf`.

Cada questão deve ser baseada predominantemente em um único módulo. Não misture conteúdos de módulos diferentes na mesma questão, a menos que isso seja indispensável e esteja claramente sustentado pelos materiais.

Cada questão deve:

- seguir o estilo e a estrutura do arquivo `template-estrutura-questao.md`;
- conter um enunciado contextualizado;
- avaliar conceitos, aplicações ou interpretações presentes nos materiais de referência;
- ter 5 alternativas identificadas pelas letras `a`, `b`, `c`, `d` e `e`;
- ter somente uma alternativa correta;
- apresentar a alternativa correta sempre na letra `a`.

Quando a questão usar afirmações em itens `I`, `II`, `III` e `IV`, somente a posição da alternativa correta deve ser fixa na letra `a`. A combinação de afirmações corretas não deve seguir sempre o mesmo padrão. Distribua, ao longo das 20 questões, diferentes combinações de itens corretos, como `I e II`, `I e III`, `II e III`, `I, II e IV`, `I, III e IV`, `II, III e IV` ou outras combinações sustentadas pelos materiais. Evite que a alternativa `a` contenha repetidamente a mesma combinação, especialmente `I, II e III`.

# Restrições

- Não use fontes externas, conhecimento geral ou inferências que não possam ser sustentadas pelos materiais de referência.
- Não copie trechos longos dos materiais; reescreva os contextos e afirmações com linguagem própria.
- Não crie questões ambíguas, com mais de uma alternativa defensável ou sem resposta claramente sustentada pelo material.
- Não mencione no enunciado que a resposta correta está sempre na alternativa `a`.
- Não embaralhe as alternativas.

# Formato de entrega

Entregue a avaliação no arquivo `output/avaliacao-inteligencia-artificial.md`, com as questões numeradas de 1 a 20.

Use o seguinte formato para cada questão:

```markdown
## Questão N

[Enunciado contextualizado da questão.]

[Quando adequado, apresente afirmações em itens I, II, III e IV, seguindo o estilo do template.]

É correto apenas o que se afirma em:

a. [Alternativa correta]
b. [Distrator plausível]
c. [Distrator plausível]
d. [Distrator plausível]
e. [Distrator plausível]
```

# Validações antes da entrega

Antes de responder, confira se:

- o arquivo `output/avaliacao-inteligencia-artificial.md` foi criado ou atualizado;
- foram geradas exatamente 20 questões;
- a distribuição por módulo foi respeitada: 14 questões do Módulo 3, 4 questões do Módulo 5 e 2 questões do Módulo 6;
- todas as questões usam apenas os materiais de referência indicados;
- todas seguem a estrutura geral do template;
- todas possuem exatamente 5 alternativas;
- a alternativa `a` é a única correta em todas as questões;
- nas questões com afirmações em itens `I`, `II`, `III` e `IV`, as combinações de itens corretos estão distribuídas entre as 20 questões e não repetem excessivamente o padrão `I, II e III`;
- os distratores são plausíveis, mas incorretos;
- não há repetição excessiva de enunciados, conceitos ou padrões de resposta;
- não há dependência de informações externas aos PDFs.
