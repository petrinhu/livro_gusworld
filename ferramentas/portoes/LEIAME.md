# Portões

Verificações que julgam cada commit local, cada envio e o CI público do repositório.

Este diretório é público e não contém conteúdo da obra. As regras são de forma: cifra, travessão, autor, formato da mensagem, tags e arquivos de confiança do CI. Nenhuma regra usa lista de termos.

## Instalar

Depois de clonar o repositório, rode na raiz dele:

    sh ferramentas/portoes/instalar.sh

A saída traz linhas `[instalar]`: a pasta onde os ganchos ficaram e a confirmação de `core.hooksPath` e de `filter.git-crypt.required=true`.

O instalador copia os sete ganchos e o `confiavel.sh` do commit atual (HEAD) para uma pasta fora da árvore de trabalho, dentro da pasta comum do Git (`portoes-ganchos`). Depois aponta `core.hooksPath` para essa pasta e exige a cifra. Por isso, editar um gancho na árvore de trabalho não muda o que roda.

Reinstale sempre que um destes arquivos mudar: `pre-commit`, `commit-msg`, `pre-push`, `post-commit`, `post-checkout`, `post-merge`, `prepare-commit-msg` ou `confiavel.sh`. O passo é fazer o commit da mudança e rodar `instalar.sh` logo depois. Se você esquecer, o próximo commit reprova com `ganchos instalados divergem do HEAD`. Esse vermelho é o comportamento certo.

## Quem julga cada commit

O portão que julga um commit é o do commit anterior, nunca o do próprio commit. Assim, um commit não aprova a própria mudança de regra. Quando um commit muda o portão, a regra nova vale a partir do commit seguinte.

- **Commit local** (`pre-commit` e `commit-msg`): o portão é extraído do HEAD para uma pasta temporária e roda com `python3 -I`, que não importa módulos da pasta do projeto.
- **Envio** (`pre-push`): o portão vem do `main` que o próprio remoto informa (`git ls-remote` no endereço do envio), nunca de `refs/remotes` local. Remoto com qualquer ref e sem `main`, ou com `main` publicado que não existe aqui: o envio fecha (rode `git fetch` antes). Remoto sem nenhuma ref: o envio só passa com `PORTOES_PRIMEIRO_ENVIO` igual ao commit enviado ao `main`, e o portão vem desse commit. Envio que apaga o `main` fecha; no `--mirror` o git não mostra a remoção ao gancho, e o envio seguinte fecha. Fecha também o envio com endereço igual a nome de remoto, com reescrita de endereço na config (`url.*.insteadOf` ou `pushInsteadOf`) ou com sha remoto, entregue pelo git, diferente da lista do remoto.
- **CI público** (`ci-bootstrap.sh`): a base é o pull request ou, na falta dele, o envio anterior. Base zero ou vazia vira a ponta publicada do ramo padrão (`refs/remotes/origin/<ramo padrão>`). Se essa ponta não existir, o CI falha fechado: no CI, a base zero nunca vira o próprio HEAD. No envio (`pre-push`), o primeiro envio, com o remoto sem nenhuma ref e a autorização explícita, é julgado pelo commit autorizado (ver "primeiro envio" nos resíduos abaixo).

Arquivos de confiança são o workflow `.github/workflows/sigilo.yml`, todo arquivo de `.github/workflows/` e o `ferramentas/portoes/ci-bootstrap.sh`. Cada um precisa estar na lista de hashes aprovados (`APROVADOS`, em `portao_regras.py`). O workflow fixa o hash do bootstrap (`BOOTSTRAP_BLOB`) e confere esse hash antes de qualquer coisa do checkout: mudar o bootstrap pede mudar o workflow no mesmo commit.

Mudar um arquivo de confiança pede dois passos:

1. Um commit que só acrescenta o hash novo à lista de aprovados. Depois de publicado, esse commit vai ao remoto antes do passo seguinte.
2. O commit com o arquivo novo.

Mudar o código do portão pede um commit só. Esse commit é julgado pelo portão anterior, e a regra nova vale a partir do commit seguinte.

## O que fica em claro e o que é cifrado

A lista de caminhos em claro está no código do portão (`portao_regras.py`, constante `EXCECOES`). Essa lista é a única autoridade: o portão não consulta atributos do Git. Um commit não cria exceção sozinho, porque mudar a lista muda o código que julga.

Ficam em claro:

- arquivos de configuração da raiz (atributos, ignorados, README e licença);
- workflows do CI, em `.github/workflows/`;
- `LEIAME.md`, scripts e módulos de `ferramentas/`, e o documento de diagramação;
- o livro de amostra de `ferramentas/montagem/amostra/`, que não tem obra.

Fica cifrado todo o resto do repositório, em especial os textos e as notas de trabalho da obra. Um caminho cifrado não pode ter conteúdo em claro. Um caminho em claro não pode ter cabeçalho cifrado.

Também são recusados:

- arquivo novo de forma não aprovada dentro de `ferramentas/` (por exemplo, um `.md` de documentação que não está na lista);
- arquivo de atributos fora da raiz;
- submódulo e link simbólico;
- nome de caminho com quebra de linha ou caractere de controle;
- arquivo que não é UTF-8, salvo binário de tipo conhecido;
- binário (imagem, fonte ou PDF) fora de caminho cifrado, ou acima de 50 MiB;
- arquivo que não é `.md` dentro de pasta de texto (`livro-*/texto/` e `ferramentas/montagem/amostra/texto/`);
- arquivo da amostra em claro acima de 8192 bytes (`ferramentas/montagem/amostra/texto/cNN.md`).

Sem chave, o CI só vê o cabeçalho e o corpo cifrado. Um corpo cifrado é suspeito se começa com assinatura de formato (gzip, zip, bzip2, xz, zstd, 7z ou BOM); ou, de 12 a 23 bytes, se todo byte é imprimível; ou, de 24 bytes ou mais, se 80% ou mais dos bytes são imprimíveis; ou, de 64 bytes ou mais, se alguma janela de 4096 bytes do corpo (a última menor que 64 bytes se junta à anterior, sem pular nenhuma janela) sai da banda de 7 desvios-padrão para bytes aleatórios na fração de imprimíveis ou na de bytes de 0x80 para cima, ou sai da faixa de 0,20 a 0,80 nos bytes altos, ou tem menos da metade dos valores distintos esperados para bytes aleatórios. Os limiares foram fixados antes de medir, e o histórico real não dispara nenhuma regra. Essas regras estreitam a classe K3 (abaixo), não a fecham: texto diluído a cerca de 5% por janela passa sem chave.

## Tetos de volume, de mensagem e de objeto

- Texto em claro fora da amostra: até 16384 bytes por arquivo (`falha_claro`, em `portao_cifra.py`).
- Soma do texto em claro de uma árvore: até 262144 bytes. Soma da amostra de uma árvore: até 16384 bytes. Medidos por `falhas_volume` na árvore do índice (pre-commit), no HEAD (CI) e em cada ponta enviada (envio).
- Mensagem de commit ou de tag: até 2048 bytes. No commit local, a conta deixa de fora as linhas de comentário que o git apaga (`portao_mensagem.py`).
- Objeto commit ou tag inteiro (autor, cabeçalhos e mensagem): até 4096 bytes, medido com `cat-file --batch-check` (`portao_historico.py`).
- Tag anotada é julgada pelo objeto, não pela ref: o objeto tag tem que apontar direto para um commit. Tag aninhada (tag de tag) reprova no CI e no envio, que são os modos que veem tags. O tagger segue NOREPLY.
- Mudar um teto é um commit visível em `portao_regras.py`, julgado pelo portão do commit anterior, como qualquer mudança de código de portão.

## Soma do que sai em claro

- Envio: o `pre-push` soma o que o envio ainda não publicou, fora dos ramos e tags que o próprio remoto informa (`git ls-remote` no endereço do envio, nunca `refs/remotes` local) e do histórico até a `LINHA_DE_BASE` (`portao_regras.py`): blobs em claro únicos até 393216 bytes, amostra até 16384 e objetos commit e tag até 32768. A linha `[envio-orcamento]` mostra a conta.
- CI: o portão da base soma tudo desde a `LINHA_DE_BASE` (sem ela no repositório, o histórico inteiro): blobs em claro únicos até 524288 bytes, amostra até 32768 e objetos commit e tag até 65536. A linha `[ci-orcamento]` mostra a conta e a base.
- O que um envio fatiado dentro do teto, ou um envio pulando os ganchos, põe no remoto só o CI pega, e só depois de publicado.
- Renovação: commit próprio que muda só a linha `LINHA_DE_BASE` para um commit já publicado e revisado, com aceite do líder, quando a linha `[ci-orcamento]` passar de 393216 bytes em claro. A base nova só vale a partir do envio seguinte ao da renovação. Renovar depois do estouro deixa vermelho o CI do próprio envio da renovação; o envio seguinte volta ao verde.
- A renovação zera a conta. O acúmulo entre renovações só é limitado por ela ser um commit visível, julgado pelo portão anterior, com aceite do líder.
- Leitura do CI na renovação: o verde do CI do envio seguinte à renovação não prova que o acúmulo acabou. O estouro fica registrado no vermelho do CI do envio que estourou e no do envio da renovação; o pedido de aceite da renovação cita os dois.

## Regras de travessão

- O travessão é o U+2014, e só abre fala. Nos textos, ele aparece no início do parágrafo, depois de linha em branco ou de título.
- Em todo texto decifrado são barrados: U+2013, U+2015, U+2012, U+2E3A, U+2E3B, U+FE58, U+FE31 e U+FE32, com as entidades HTML de cada um deles. O U+2014 fora de abertura de fala também é barrado.
- O sinal de menos (U+2212) é permitido.
- Fora dos textos (código, documentação, canon, mensagem de commit e de tag), travessão é proibido em qualquer posição.
- No fonte dos textos, hífen duplo e triplo viram travessão na saída, porque o Pandoc usa a extensão `smart`. Por isso eles contam. Uma régua de tabela (linha só com traços e barras verticais) não conta.
- Na mensagem de commit, o gancho local olha só o texto acima da linha-tesoura do `git commit -v`. O envio e o CI conferem a mensagem inteira.

## Regras de mensagem e autor

- Autor e committer são o endereço de NOREPLY do GitHub configurado neste repositório, com `git config --local`.
- O assunto segue `tipo(escopo): descrição (ID)`. Os tipos são `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `style` e `revert`. O ID vem de uma lista fechada de prefixos: de 1 a 6 IDs, separados por vírgula e espaço. O assunto tem até 72 caracteres.
- A mensagem não começa com linha de comentário e não tem rodapé de sessão em nenhuma linha. Tags anotadas também têm tagger de NOREPLY.
- Commits anteriores ao marco de adoção do formato ficam isentos só do formato do assunto. Autor e rodapé de sessão valem para todo o histórico.

## Autotestes

Os portões têm um autoteste com repositórios descartáveis:

    bash ferramentas/portoes/testes/rodar.sh <pasta-temporária>

- A pasta temporária fica fora do repositório, por exemplo dentro de `$TMPDIR`. Cada caso cria os próprios repositórios dentro dela.
- Cada caso imprime uma linha com `esperado`, `obtido`, `rc`, `trecho` e `ok` ou `FALHOU`. Um caso só é `ok` quando o resultado bate e o trecho esperado aparece na saída.
- A última linha é `RESUMO casos=N falharam=K`. O comando sai com 0 só quando `K` é zero.
- Requisitos: `git`, `git-crypt`, `sh` e `python3` (com a opção `-I`).
- O autoteste não toca no repositório real nem na chave dele.

A montagem tem o próprio autoteste, sem argumentos: `bash ferramentas/montagem/testes/rodar.sh`.

## CI sem chave

O workflow `.github/workflows/sigilo.yml` roda em `push` e em `pull_request`, com permissão só de leitura. Antes de qualquer coisa do checkout, o passo confere o hash do bootstrap fixado no próprio workflow e roda o bootstrap a partir do banco de objetos. Ele faz dois passos:

1. `sh ferramentas/portoes/ci-bootstrap.sh`: julga o histórico pelo portão da base. Confere cada blob fora da lista de caminhos em claro usando só o cabeçalho cifrado e uma heurística de texto legível. Reprova se a saída não trouxer as linhas de contagem exigidas.
2. gitleaks 8.30.1, com SHA-256 fixo e sem artefato público. Ele varre o histórico inteiro, todo ramo e toda tag, também o que muda dentro de um commit de mescla, e reprova com contagem de commits zero ou ilegível ou quando o git falha no meio.

O veredito é lido duas vezes: a segunda leitura é a função `confere_saida`, em shell, no bootstrap fixado (CI) e no `confiavel.sh` (local). Ela reprova com linha `FALHOU` ou `ERRO`, contagem diferente de zero, linha repetida ou linha de contagem ausente. O portão é extraído só da subárvore `ferramentas/portoes`, sem atributos da raiz.

O CI não tem chave. A conferência completa do conteúdo cifrado acontece no envio (`pre-push`), na máquina de quem tem a chave.

## Resíduos aceitos

O líder aceitou os riscos K1, K2 e K3 em 20/11/2026, às 03:42 (registro em `canon/decisoes/2026-11.md`). Cada um traz o controle que o projeto adotou.

- **K1: arquivo de CI trocado no próprio envio.** O GitHub lê o workflow do commit enviado. Controles: envio feito da máquina com a chave, ganchos instalados, `--no-verify` proibido (L-25) e auditoria antes do envio.
- **K2: portão trocado em envio anterior aceito.** Um envio troca o código do portão, e os seguintes são julgados pelo portão trocado. Controle: a sequência de dois passos descrita acima.
- **K3: conteúdo codificado de propósito parece cifra.** Sem chave, um corpo de bytes aleatórios com cabeçalho falso pode passar pela heurística. Controle: a conferência completa com chave, no envio.
- **Primeiro envio sem base de comparação (à parte das classes K1 a K3).** Com o remoto sem nenhuma ref, o `pre-push` só passa com `PORTOES_PRIMEIRO_ENVIO` igual ao commit enviado ao `main`, e julga por esse commit. A autorização é ato explícito de quem envia, não prova: quem envia pode defini-la. Controle: a verificação do SG-04, fora do repositório, sobre clone novo. O primeiro envio público só sai depois do SG-04 e de novo sim do líder (registro de 20/11/2026, 03:07, no mesmo arquivo).
- **R5: texto em claro em caminho permitido.** Controle: a lista de caminhos em claro é fechada e só muda por commit visível no código do portão.
- **R6: nomes e tamanhos de caminho visíveis.** Controle: nomes neutros, e a decisão de aceitar o tamanho tomada no SG-01.
- **K4: texto curto que cabe na forma, em lugar público, dentro dos tetos.** Um trecho curto em arquivo de ferramenta, na amostra, em mensagem de commit ou de tag, inclusive enredo no assunto, passa pela forma e pelos tetos. Risco residual aceito pelo líder em 20/11/2026 (registro de decisões do projeto). Controles: os tetos acima, a conferência completa com chave no envio, a proibição de pular os ganchos (`--no-verify`, L-25) e a auditoria antes do primeiro envio.

Diretório pai: [ferramentas](../LEIAME.md).
