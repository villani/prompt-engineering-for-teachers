Você receberá um arquivo Markdown com questões de múltipla escolha e deve gerar um arquivo XML de importação Moodle compatível com a mesma estrutura do XML de referência.

XML de referência:
- `questões-IA-Avaliação P2 - 2026.02-20260609-2306.xml`

Objetivo:
- Converter o Markdown em XML Moodle.
- Criar o arquivo de saída usando o mesmo padrão de nomenclatura do XML de referência.
- Manter a estrutura, os campos, a ordem interna dos elementos e a formatação HTML/CDATA compatíveis com o XML de referência.

Entradas obrigatórias:
1. Conteúdo do Markdown das questões.
2. Parâmetros Moodle e de nomenclatura:
   - `contexto_moodle`: exemplo `Fatec`
   - `categoria_base`: exemplo `Padrão para Fatec`
   - `info_categoria_base`: exemplo `A categoria padrão para as questões compartilhadas no contexto 'Fatec'.`
   - `disciplina_categoria`: exemplo `Inteligência Artificial`
   - `disciplina_sigla_arquivo`: exemplo `IA`
   - `avaliacao_nome`: exemplo `Avaliação P2`
   - `periodo`: exemplo `2026.02`
   - `timestamp_arquivo`: exemplo `20260609-2306`
3. Mapeamento do nome interno das questões:
   - Forneça uma lista ou regra que associe cada questão a um `<name><text>...</text></name>`.
   - Exemplos de nomes possíveis: `ml`, `pln`, `cv`, `vc`.
   - Se o mapeamento for por número da questão, respeite o número original do Markdown mesmo que a saída seja reordenada.
   - Se houver uma ordem desejada para as questões no XML, ela deve ser fornecida explicitamente. Caso contrário, preserve a ordem do Markdown.

Parâmetros derivados:
- `categoria_raiz`: `$cat1$/top/{categoria_base}`
- `avaliacao_titulo`: `{avaliacao_nome} - {periodo}`
- `categoria_avaliacao`: `$cat1$/top/{categoria_base}/{disciplina_categoria}/{avaliacao_titulo}`
- `arquivo_saida`: `questões-{disciplina_sigla_arquivo}-{avaliacao_titulo}-{timestamp_arquivo}.xml`

Exemplo com os parâmetros do XML de referência:
- `categoria_raiz`: `$cat1$/top/Padrão para Fatec`
- `categoria_avaliacao`: `$cat1$/top/Padrão para Fatec/Inteligência Artificial/Avaliação P2 - 2026.02`
- `arquivo_saida`: `questões-IA-Avaliação P2 - 2026.02-20260609-2306.xml`

Configuração fixa das questões Moodle:
- `type`: `multichoice`
- `defaultgrade`: `1.0000000`
- `penalty`: `0.3333333`
- `hidden`: `0`
- `idnumber`: vazio
- `single`: `true`
- `shuffleanswers`: `true`
- `answernumbering`: `abc`
- `showstandardinstruction`: `0`
- `generalfeedback`: vazio
- `correctfeedback`: `<p>Sua resposta está correta.</p>`
- `partiallycorrectfeedback`: `<p>Sua resposta está parcialmente correta.</p>`
- `incorrectfeedback`: `<p>Sua resposta está incorreta.</p>`
- `shownumcorrect`: tag vazia, no formato `<shownumcorrect/>`

Regras para interpretar o Markdown:
- Cada questão começa com `## Questão N`.
- O texto entre o título da questão e as alternativas compõe o enunciado.
- As alternativas são identificadas por `a.`, `b.`, `c.`, `d.`, `e.`.
- A alternativa `a` é sempre a correta.
- Remova os prefixos `a.`, `b.`, `c.`, `d.`, `e.` do texto das alternativas no XML.
- Gere exatamente 5 alternativas para cada questão.
- A alternativa correspondente a `a` deve ter `fraction="100"`.
- As demais alternativas devem ter `fraction="0"`.

Estrutura obrigatória do XML:
- O arquivo deve começar exatamente com:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<quiz>
```

- Inclua primeiro a categoria base:

```xml
<!-- question: 0  -->
  <question type="category">
    <category>
      <text>{categoria_raiz}</text>
    </category>
    <info format="moodle_auto_format">
      <text>{info_categoria_base}</text>
    </info>
    <idnumber></idnumber>
  </question>
```

- Inclua depois a categoria da avaliação:

```xml
<!-- question: 0  -->
  <question type="category">
    <category>
      <text>{categoria_avaliacao}</text>
    </category>
    <info format="html">
      <text></text>
    </info>
    <idnumber></idnumber>
  </question>
```

- Para cada questão, gere exatamente esta estrutura e esta ordem de elementos:

```xml
<!-- question: 0  -->
  <question type="multichoice">
    <name>
      <text>{nome_interno}</text>
    </name>
    <questiontext format="html">
      <text><![CDATA[{html_do_enunciado}]]></text>
    </questiontext>
    <generalfeedback format="html">
      <text></text>
    </generalfeedback>
    <defaultgrade>1.0000000</defaultgrade>
    <penalty>0.3333333</penalty>
    <hidden>0</hidden>
    <idnumber></idnumber>
    <single>true</single>
    <shuffleanswers>true</shuffleanswers>
    <answernumbering>abc</answernumbering>
    <showstandardinstruction>0</showstandardinstruction>
    <correctfeedback format="html">
      <text><![CDATA[<p>Sua resposta está correta.</p>]]></text>
    </correctfeedback>
    <partiallycorrectfeedback format="html">
      <text><![CDATA[<p>Sua resposta está parcialmente correta.</p>]]></text>
    </partiallycorrectfeedback>
    <incorrectfeedback format="html">
      <text><![CDATA[<p>Sua resposta está incorreta.</p>]]></text>
    </incorrectfeedback>
    <shownumcorrect/>
    {answers}
  </question>
```

Formatação do enunciado em HTML:
- Dentro de `questiontext`, use CDATA.
- O conteúdo de CDATA deve ser um único bloco externo `<div>...</div>`.
- Cada linha lógica do enunciado deve ficar em `<div>...</div>`.
- Use `<br>` para separar:
  - o texto inicial das afirmativas;
  - as afirmativas da frase final, por exemplo `É correto apenas o que se afirma em:`.
- Preserve acentos, pontuação, maiúsculas/minúsculas, algarismos romanos e conteúdo técnico.
- Não inclua o título `## Questão N` no enunciado.
- Não inclua Markdown no XML.

Exemplo do formato esperado para `questiontext`:

```xml
<text><![CDATA[<div>
<div>Texto inicial da questão.</div>
<br>
<div>I. Primeira afirmativa.</div>
<div>II. Segunda afirmativa.</div>
<div>III. Terceira afirmativa.</div>
<div>IV. Quarta afirmativa.</div>
<br>
<div>É correto apenas o que se afirma em:</div>
</div>]]></text>
```

Formatação das alternativas:
- Cada alternativa deve usar CDATA.
- O conteúdo de cada alternativa deve seguir o padrão:

```xml
<answer fraction="{100_ou_0}" format="html">
  <text><![CDATA[<div>
<div>{texto_da_alternativa_sem_prefixo}</div>
</div>]]></text>
  <feedback format="html">
    <text></text>
  </feedback>
</answer>
```

Compatibilidade com o XML de referência:
- Preserve a indentação geral de dois espaços usada no XML de referência.
- Preserve comentários antes de cada `<question>`.
- Para categorias, use sempre `<!-- question: 0  -->`.
- Para questões `multichoice`, use `<!-- question: 0  -->`, a menos que IDs Moodle reais sejam fornecidos explicitamente.
- Não invente IDs Moodle reais, como `2431`, `2432` etc.
- Não acrescente tags que não aparecem no XML de referência.
- Não remova tags que aparecem no XML de referência.

Validações antes de finalizar:
- O XML deve ser bem formado.
- A raiz deve ser `<quiz>`.
- O arquivo deve conter 2 questões `category` antes das questões `multichoice`.
- O número de questões `multichoice` deve ser igual ao número de questões do Markdown.
- Cada questão `multichoice` deve ter exatamente 5 alternativas.
- Cada questão `multichoice` deve ter exatamente uma alternativa com `fraction="100"`.
- Todas as questões `multichoice` devem ter `single=true`, `shuffleanswers=true` e `answernumbering=abc`.
- O nome do arquivo de saída deve seguir exatamente o padrão `questões-{disciplina_sigla_arquivo}-{avaliacao_nome} - {periodo}-{timestamp_arquivo}.xml`.

Entrega:
- Crie o arquivo XML com o nome definido em `arquivo_saida`.
- Ao responder, informe apenas:
  - o nome do arquivo gerado;
  - a quantidade de questões importáveis geradas;
  - se as validações foram concluídas com sucesso.
