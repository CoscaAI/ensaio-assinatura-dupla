> SIMULAÇÃO — nada aqui é aceite de ninguém, nem acordo, nem decisão.

# Ensaio público de assinatura dupla

Este diretório é um ensaio público do **mecanismo** de assinatura dupla. Duas chaves independentes, dois namespaces distintos (`ensaio-a` e `ensaio-b`), os mesmos bytes assinados por ambas, e um único compromisso composto que amarra os três resultados. O objetivo é mostrar que a conferência é repetível por qualquer pessoa, sem credencial e sem confiança prévia em quem assinou.

O que isto **não** é: não é aceite de ninguém, não é acordo, não é decisão, e não representa pessoa real alguma. As chaves foram geradas exclusivamente para este pacote, e as chaves privadas foram **destruídas** depois de assinar. Nada aqui pode ser reaproveitado para assinar outra coisa — nem por quem montou o pacote.

O que se pode verificar aqui: a repetibilidade dos bytes. Qualquer pessoa, em qualquer máquina, repete os cinco testes de `VERIFICAR.md` e obtém os mesmos códigos de saída. O compromisso composto de `COMPROMISSO.md` tem um valor único, e ele muda se um único byte mudar.

O que **não** se pode concluir: quem é o autor real. As chaves não estão ligadas a identidade verificada — `signatario-a` e `signatario-b` são rótulos deste ensaio. Também não se conclui anterioridade: um commit público não prova que o conteúdo existia antes, apenas que foi publicado naquele momento. Isso exigiria âncora externa, e este pacote não tem uma.

Por onde começar: `VERIFICAR.md` traz três regras de disciplina, o passo 0 do commit, e os cinco testes na ordem, com o resultado e o código de saída esperados de cada um. `COMPROMISSO.md` traz a receita exata do compromisso composto, por que os nomes dos arquivos fazem parte dela, e o que se detecta ao recalcular.

## Arquivos do pacote

São dez arquivos:

1. `SIMULACAO.md` — o documento assinado; são estes os bytes que importam.
2. `SIMULACAO.md.sig-a` — assinatura do assinante A, no namespace `ensaio-a`.
3. `SIMULACAO.md.sig-b` — assinatura do assinante B, no namespace `ensaio-b`.
4. `chaves/a.pub` — chave pública do assinante A.
5. `chaves/b.pub` — chave pública do assinante B.
6. `signatarios.txt` — lista de signatários no formato aceito pelo `ssh-keygen`.
7. `SHA256SUMS` — os sha256 dos outros arquivos.
8. `README.md` — este arquivo.
9. `COMPROMISSO.md` — a receita do compromisso composto.
10. `VERIFICAR.md` — as regras de disciplina e os cinco testes.

`SHA256SUMS` **não inclui a si próprio**. Ele cobre seis dos dez arquivos — os seis assinados ou usados para assinar. Ficam de fora, de propósito, ele mesmo e os três documentos de apoio (`README.md`, `COMPROMISSO.md`, `VERIFICAR.md`): mexer neles não altera o que foi assinado, e não deveria parecer que altera.
