# Compromisso composto

> SIMULAÇÃO — este número amarra um ensaio. Não é aceite, nem acordo, nem decisão.

## O valor

`344b48ef899abd4516e479cf6599836ec3fad964ff5d98d7541aba56503b4360`

## A receita, literal

O compromisso é o sha256 de **três linhas** de texto, no formato que o `sha256sum` produz: o digest, **dois** espaços, e o nome do arquivo. Nesta ordem, e sem mais nada:

    2459afe66a6bf1da8bbf92b59b297c9f818a4b5b4102eebe749c5e49227fe6a9  SIMULACAO.md
    ac2261fb7113a40f54db25642712201a41e82256b7cd8f1878924d4d41df3d2b  SIMULACAO.md.sig-a
    a4b9bb772e45fb09051aba313c6be723687d9ce41151a44098be1deb95384d5f  SIMULACAO.md.sig-b

Essas três linhas são exatamente as três primeiras linhas de `SHA256SUMS`. A ordem é a do documento, depois a assinatura de A, depois a de B — nunca alfabética, nunca por tamanho.

Não se copiam à mão. Geram-se, e é isso que garante que são as linhas certas:

`sha256sum SIMULACAO.md SIMULACAO.md.sig-a SIMULACAO.md.sig-b | sha256sum`

A saída tem de ser `344b48ef…4360`, e o código de saída `0`. O `-` ao fim da linha é o nome que o `sha256sum` dá à entrada padrão; faz parte da exibição e não entra em cálculo nenhum.

## Por que os nomes fazem parte da entrada

O digest sozinho diz *o que* foi medido, mas não diz *de qual arquivo* nem *em qual papel*. Incluindo o nome, o número passa a descrever a própria entrada: quem recebe o valor consegue reconstruir exatamente o que foi hasheado — três digests, três nomes, nesta ordem. Sem os nomes o número muda, e deixa de ser auto-descritivo.

Isso não é teoria. No ensaio privado, a primeira versão da receita hasheava apenas os digests, e produzia outro número:

| Variante | Entrada | Valor |
|---|---|---|
| correta | digest + dois espaços + nome, três linhas | `344b48ef…4360` |
| só digests | três digests, sem nomes | `55ad1f99…50ed` |
| nomes com `./` | `./SIMULACAO.md` e os demais | `0351dbaf…8d96` |
| um espaço só | digest + um espaço + nome | `a89bc5c9…ab5` |

O erro apanhado foi exatamente esse: **a receita publicada não era a receita executada**. Quem seguisse o texto à risca obteria `55ad1f99…50ed` e concluiria, com razão, que o pacote estava alterado — quando o alterado era o texto. É a mesma classe de falha que um compromisso existe para apanhar, só que aplicada à documentação que descreve o compromisso.

Repare também na terceira linha da tabela: rodar o comando a partir de outro diretório, ou com `./` nos nomes, muda o resultado. Por isso a receita começa com `cd` no diretório do pacote e usa os nomes nus.

## O que se detecta ao recalcular

Recalcular o compromisso e comparar com `344b48ef…4360` responde a uma pergunta só: **este conjunto de bytes, com estes nomes, nesta ordem, é o conjunto que foi assinado?** Detecta:

- **um byte novo no documento** — o digest de `SIMULACAO.md` muda, logo o compromisso muda;
- **uma assinatura trocada** — o digest daquela linha muda, logo o compromisso muda;
- **peças de dias diferentes** — uma assinatura antiga com um documento novo, ou o contrário, produz um compromisso diferente.

Nos três casos o resultado é o mesmo: o número não bate. E um número que não bate não diz *por quê* — diz apenas que aquele conjunto não é o conjunto comprometido. A investigação começa aí, comparando `SHA256SUMS` linha a linha com `sha256sum -c`.

O que o compromisso **não** faz: não prova quem assinou, nem quando. Ele amarra bytes. Autoria e anterioridade são outro problema, e estão fora do alcance deste pacote.
