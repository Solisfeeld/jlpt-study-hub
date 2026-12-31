# Histórico de versões

## v2.1.2 — 2026-12-30

- Correção do tempo verbal na tradução da frase de exemplo do cartão `クリーニング` (*dry cleaner's, dry cleaning*, N4 Tango, semana 03) em `JLPT-Vocabulary.apkg`: o campo `SentenceMeaning` passa de `I took my suit to the dry cleaner's.` para `I will take my suit to the dry cleaner's.`, acompanhando `出します`. Os demais pacotes permanecem iguais aos da v2.1.1.

## v2.1.1 — 2026-12-24

- Correção da leitura do cartão `引き出し` (*drawer*, N4 Tango, semana 02) em `JLPT-Vocabulary.apkg`: o campo `Kana` passa de `引きひきだし` para `ひきだし`. Os demais pacotes permanecem iguais aos da v2.1.0.
- Atualização do cronograma JLPT N4 (`cronogramas/JLPT-N4-2027.md`, `README.md` e `anki/README.md`) para manter no máximo dois baralhos Anki ativos por dia útil: `JLPT-Listening.apkg` (Kaishi 1.5k) passa a ser opcional/complementar (com reavaliação sugerida em agosto de 2027), preservando os links e o pacote na Release `v2.1.0`.
- Inversão da ordem após Kanji Hirakan N4: `Gramática e Expressões — N4` (semanas 20–26) entra antes do `Vocabulário Sistemático Rikai` (semanas 27–34), antecipando a conclusão dos cartões novos do Anki para o início de agosto de 2027 (~4 meses de margem até a prova).
- Inclusão da orientação de shadowing leve com os áudios de frase no verso do `Tango N4` e de escuta prévia sem olhar o PDF antes dos balões nos diálogos do Irodori (`cronogramas/JLPT-N4-2027.md` e `cronogramas/SPEAKING-N4.md`).
- Inclusão dos 37 arquivos-fonte HTML padronizados das apostilas de gramática JLPT N4 (`Dia-01.html` a `Dia-37.html`) em `gramatica/N4/html/`.
- Correção da ordem das opções no 1º exercício (preenchimento de lacunas) das 37 apostilas N4, com embaralhamento completo (sem opções na mesma posição do gabarito) e regeneração dos PDFs em `gramatica/N4/light/` e `gramatica/N4/dark/`.
- Reorganização das 37 apostilas de gramática JLPT N4 em `gramatica/N4/light/` (leitura clara / impressão) e `gramatica/N4/dark/` (leitura noturna).
- Adição das 37 apostilas em modo escuro (`Dia-01.pdf` a `Dia-37.pdf`), com texto selecionável e preservação do layout vetorial e do furigana.
- Atualização dos links internos no `README.md`, no cronograma N4 e em `gramatica/N4/README.md` (incluindo o índice das versões Light, Dark e arquivos-fonte HTML).

## v2.1.0 — 2026-12-20

- Compreensão Auditiva em duas fases: 6 cartões por dia útil (30 por semana) enquanto o Vocabulário Sistemático — N4 Tango estiver ativo (semanas 01 a 29) e 11 por dia útil (55 por semana) a partir da semana 30, até a semana 41.
- `JLPT-Listening.apkg` redividido em 41 semanas; os demais pacotes permanecem iguais aos da v2.0.0.
- Vocabulário N5 (Hirakan) fora do cronograma N4.
- Previsão de conclusão dos cartões novos do Anki ajustada para setembro de 2027.
- Links para a página da Release e para o download direto dos `.apkg`.

## v2.0.0 — 2026-12-20

- Repositório renomeado para `jlpt-study-hub`.
- Compreensão Auditiva somente com o Kaishi 1.5k, sem o Core 2000: 1.500 cartões em semanas de até 55 (11 por dia útil), com término previsto junto ao Rikai.
- Inclusão de 37 apostilas de gramática N4, com 185 pontos na sequência do Bunpro, cinco por dia.
- Separação da preparação em aprendizado gramatical e aplicação prática.
- Reagendamento dos sábados de prática para depois da conclusão das apostilas (23/01 a 26/06/2027, previsão).
- Nova release dos cinco baralhos (5.830 cartões), sem histórico de revisões.

## v1.0.0 — 2026-12-13

- Consolidação dos cinco baralhos para N5 e N4.
- Listening dividido em semanas de até 75 cartões, Kaishi antes do Core 2000.
- Kanji N4 distribuído em 19 semanas, sincronizado com KanjiStudy.
- Vocabulário Hirakan dividido em semanas de até 50 cartões.
- Rikai organizado em blocos temáticos balanceados, separados por nível.
- Expressões N4 divididas em semanas de até 50 cartões; N5 Tuttle Publishing mantido na organização original.
- Inclusão dos cronogramas e das listas de KanjiStudy.
- Pacotes de distribuição sem histórico de revisões.
