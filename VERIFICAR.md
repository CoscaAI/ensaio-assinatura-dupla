# Verificar

> SIMULAÇÃO — verificar este pacote prova o mecanismo, não um acordo.

Três regras de disciplina antes dos testes. Elas não são estilo: cada uma corresponde a um erro que aconteceu de verdade no ensaio privado.

## Regra (i) — leia o código de saída antes de qualquer filtro

`cmd | tail -1` devolve o código de saída do `tail`, não o do `cmd`. O `tail` teve sucesso, logo o código é `0` — mesmo quando a verificação falhou redondamente. Foi assim que, no ensaio privado, **quatro testes falsos passaram por verdadeiros**.

A armadilha, reproduzida neste próprio pacote com uma assinatura inválida:

`ssh-keygen -Y verify -f signatarios.txt -I signatario-a -n ensaio-a -s SIMULACAO.md.sig-a < /tmp/t2.md | tail -1; echo $?`

Isso imprime `0`. A verificação falhou e o código diz que passou. Duas formas de não cair nisso: ler o código antes de qualquer pipe (`cmd; echo $?`), ou ligar `set -o pipefail` na sessão — com `pipefail`, o mesmo comando devolve `255`. Todos os testes abaixo assumem que você leu o código **antes** de qualquer filtro.

## Regra (ii) — declare a versão da ferramenta

Os resultados abaixo foram medidos com `openssh-client 1:10.2p1-2ubuntu3.8`. Mensagens e códigos de saída do `ssh-keygen -Y` não são estáveis entre versões: uma versão antiga pode devolver `1` onde esta devolve `255`, e a redação das mensagens muda. Confira a sua antes de comparar:

`dpkg-query -W -f='${Version}\n' openssh-client` — em Debian/Ubuntu. Em outras plataformas, `ssh -V`.

Se a sua versão for outra, o que deve coincidir é o **sentido** de cada teste (passa / não passa) e o código **zero para o que passa**. Códigos de falha diferentes de `255` exigem que você anote a diferença, não que a ignore.

## Regra (iii) — verifique primeiro o commit que abriu

Antes de recalcular hash nenhum, confirme que está no commit certo:

`git rev-parse HEAD`

O valor tem de coincidir, caractere por caractere, com o commit indicado onde você obteve o pacote. Só então os hashes significam alguma coisa. Recalcular dentro de uma árvore de trabalho alterada produz hashes que não correspondem a nada, e a conclusão "o pacote foi adulterado" seria falsa — foi você quem alterou.

Se o `git rev-parse HEAD` não bater, pare. Não tente "mais ou menos": a comparação de hashes pressupõe bytes exatos.

## Passo 0 — o commit

**O que se faz.** Confirme o commit e o estado da árvore, no diretório do repositório: `git rev-parse HEAD`. Se quiser garantia extra de que nada foi mexido localmente, `git status --porcelain` deve sair vazio para os arquivos deste pacote.

**Resultado esperado.** O hash do commit bate com o commit indicado na publicação, e a árvore está limpa.

**Código de saída esperado.** `0`.

Este pacote não declara um commit dentro de si próprio, de propósito. Um hash escrito dentro do artefato que ele descreve não pode ser conferido antes de o artefato existir — e é exatamente esse problema de ordenação que deixa a anterioridade fora do nosso alcance. O commit de referência vem de fora, de onde você obteve o pacote.

## Teste 1 — integridade dos bytes

**O que se faz.** No diretório do pacote: `sha256sum -c SHA256SUMS`

**Resultado esperado.** Seis linhas, todas terminando em `OK`: `SIMULACAO.md`, `SIMULACAO.md.sig-a`, `SIMULACAO.md.sig-b`, `chaves/a.pub`, `chaves/b.pub`, `signatarios.txt`. Nenhuma linha `FAILED`, nenhum `WARNING`.

**Código de saída esperado.** `0`.

## Teste 2 — a assinatura de A

**O que se faz.** `ssh-keygen -Y verify -f signatarios.txt -I signatario-a -n ensaio-a -s SIMULACAO.md.sig-a < SIMULACAO.md`

**Resultado esperado.** Uma linha: `Good "ensaio-a" signature for signatario-a with ED25519 key SHA256:rMuO5vs1fXG/Ej7gIfnRh19fTpn78WXlqiArdZ2DSTE`. A impressão digital tem de ser essa, inteira — não só o começo.

**Código de saída esperado.** `0`.

## Teste 3 — a assinatura de B

**O que se faz.** `ssh-keygen -Y verify -f signatarios.txt -I signatario-b -n ensaio-b -s SIMULACAO.md.sig-b < SIMULACAO.md`

**Resultado esperado.** Uma linha: `Good "ensaio-b" signature for signatario-b with ED25519 key SHA256:yhre5grnhOgVEYwMme4+c377SsQydGfDVcVYsUM4cgc`.

**Código de saída esperado.** `0`.

Os testes 2 e 3 no mesmo documento, com chaves diferentes e namespaces diferentes, são o núcleo do mecanismo: duas assinaturas independentes sobre os mesmos bytes.

## Teste 4 — um byte trocado

**O que se faz.** Trabalhe numa cópia, nunca no original. Copie: `cp SIMULACAO.md /tmp/t2.md`. Troque o 100º byte por um byte nulo: `printf '\x00' | dd of=/tmp/t2.md bs=1 seek=99 count=1 conv=notrunc status=none`. Confirme que os bytes mudaram: `sha256sum SIMULACAO.md /tmp/t2.md` deve mostrar dois digests diferentes — o da cópia passa a ser `ab0a32b6…e7c7`. Depois verifique as duas assinaturas contra a cópia: `ssh-keygen -Y verify -f signatarios.txt -I signatario-a -n ensaio-a -s SIMULACAO.md.sig-a < /tmp/t2.md` e o mesmo com `signatario-b`, `ensaio-b`, `SIMULACAO.md.sig-b`.

**Resultado esperado.** Nas duas, `Signature verification failed: incorrect signature` seguido de `Could not verify signature.`. Um único byte, em qualquer posição, basta.

**Código de saída esperado.** `255` e `255`. Um teste que devolva `0` aqui é o teste quebrado, não o pacote.

## Teste 5 — chave errada e namespace errado

**O que se faz.** Duas conferências cruzadas, ambas contra `SIMULACAO.md` intacto. Primeiro, a chave de B contra a assinatura de A: `ssh-keygen -Y verify -f signatarios.txt -I signatario-b -n ensaio-a -s SIMULACAO.md.sig-a < SIMULACAO.md`. Depois, o namespace trocado: `ssh-keygen -Y verify -f signatarios.txt -I signatario-a -n ensaio-b -s SIMULACAO.md.sig-a < SIMULACAO.md`.

**Resultado esperado.** A primeira: `Could not verify signature.` A segunda: `Couldn't verify signature: namespace does not match`, seguido de `Could not verify signature.` — a mensagem é diferente porque a causa é diferente, e vale reparar nisso: chave errada e namespace errado falham por motivos distintos e são reportados de forma distinta.

**Código de saída esperado.** `255` e `255`.

## Fecho — o compromisso composto

Com os cinco testes passando, recalcule o compromisso: `sha256sum SIMULACAO.md SIMULACAO.md.sig-a SIMULACAO.md.sig-b | sha256sum`

**Resultado esperado.** `344b48ef899abd4516e479cf6599836ec3fad964ff5d98d7541aba56503b4360  -`

**Código de saída esperado.** `0`.

A receita, e por que os nomes dos arquivos fazem parte dela, está em `COMPROMISSO.md`. Se este número não bater mas os testes 1 a 5 passarem, o problema está na forma de recalcular — não no pacote. Confira o diretório, o `./` nos nomes, e os dois espaços.

## O que isto prova, e o que não prova

Isto prova o **mecanismo**: que os bytes são os mesmos para todo mundo, que as duas assinaturas se verificam de forma independente, que a troca de um byte é detectada, que chave trocada e namespace trocado são rejeitados, e que o conjunto inteiro está amarrado por um número que qualquer pessoa recalcula. Tudo isso é repetível e não depende de confiar em quem montou o pacote.

Não prova **autoria real**: as chaves não estão ligadas a identidade verificada, e `signatario-a` / `signatario-b` são rótulos deste ensaio. Não prova **anterioridade externa**: um commit público mostra quando algo foi publicado, não desde quando existia — para isso seria preciso uma âncora externa ao repositório, e este pacote não tem uma. As chaves privadas foram destruídas, então nem os próprios assinantes conseguem assinar de novo em nome destas chaves.

Um pacote que se verifica não é um pacote que vale. É um pacote em que os bytes são os que dizem ser.
