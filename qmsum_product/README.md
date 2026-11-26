# QMSum – domínio Product: reuniões reais de design de produto

Conjunto de **137 transcrições de reuniões reais** em que equipes projetam um produto. Ao contrário das
variantes deste repositório geradas a partir do PURE, aqui nada foi simulado: são reuniões gravadas,
com fala espontânea, requisitos que surgem no meio da conversa, mudam de valor entre reuniões e são
descartados no caminho.

## Origem

Os arquivos são uma **cópia sem alterações** do domínio *Product* do dataset original
**QMSum** (Zhong et al., NAACL 2021), repositório
[Yale-LILY/QMSum](https://github.com/Yale-LILY/QMSum), pasta `data/Product/all`, commit
[`83d7768`](https://github.com/Yale-LILY/QMSum/tree/83d7768c1f2b4dfeb091385d3dc7e239b8e5bb7e/data/Product).

O QMSum, por sua vez, tirou essas reuniões do **AMI Meeting Corpus** (Carletta et al., 2005),
cenário *remote control design*: em cada série, quatro participantes com papéis fixos (`Project
Manager`, `Marketing`, `User Interface`, `Industrial Designer`) projetam um novo controle remoto de TV
ao longo de quatro reuniões:

| fase | reunião |
|:---:|---|
| `a` | kick-off |
| `b` | design funcional |
| `c` | design conceitual |
| `d` | design detalhado |

Licenças: o QMSum é distribuído sob MIT e o AMI Meeting Corpus sob CC BY 4.0. Ao usar estes dados,
cite os dois trabalhos (ver [Citação](#citação)).

## Números

| | |
|---|---:|
| reuniões | 137 |
| séries | 35 (ES: 15, IS: 10, TS: 10) |
| turnos | 73.379 |
| palavras | 823.050 |
| palavras por reunião | 942 – 11.979 (mediana 6.156) |
| partição original do QMSum | train 97 · val 20 · test 20 |

Três séries estão incompletas no QMSum: `IS1002` (sem a fase `a`), `IS1005` (sem `d`) e
`TS3012` (sem `c`). O detalhamento por reunião está em [`indice_reunioes.csv`](indice_reunioes.csv).

## Estrutura

```text
qmsum_product/
├── README.md
├── indice_reunioes.csv        # meeting, series, phase, split, n_turns, n_words, json, txt
├── json/<série>/<reunião>.json   # cópia byte a byte do QMSum
└── txt/<série>/<reunião>.txt     # mesmo conteúdo do .json, só com extensão .txt
```

As pastas `json/` e `txt/` têm **conteúdo idêntico**. A cópia em `.txt` existe para ferramentas que
não aceitam `.json` como fonte (por exemplo, o NotebookLM). As reuniões ficam agrupadas por série
(`ES2002/ES2002a … ES2002d`) para carregar uma série inteira de uma vez.

## Formato de cada arquivo

```jsonc
{
  "topic_list": [{"topic": "...", "relevant_text_span": [["0", "20"]]}],
  "general_query_list": [{"query": "Summarize the whole meeting.", "answer": "..."}],
  "specific_query_list": [{"query": "...", "answer": "...", "relevant_text_span": [["21", "286"]]}],
  "meeting_transcripts": [
    {"speaker": "Project Manager", "content": "Okay Right {vocalsound} Um well this is the kick-off meeting ..."}
  ]
}
```

- **`meeting_transcripts`** é a transcrição: uma lista de turnos com `speaker` e `content`. A
  posição do turno na lista (a partir de 0) é o índice usado em `relevant_text_span`.
- A fala mantém as marcas do AMI: `{vocalsound}` (riso, tosse), `{disfmarker}` (disfluência) e
  `{gap}` (trecho inaudível).
- **`topic_list`, `general_query_list` e `specific_query_list`** são resumos e perguntas escritos pelos
  anotadores do QMSum. Para a extração de requisitos, use **só** `meeting_transcripts`: os resumos
  não são o que foi dito na reunião e entregariam ao sistema uma versão já interpretada.

## Gabarito de requisitos

O QMSum não traz requisitos anotados. O gabarito destas reuniões ainda será construído assim:

1. uma LLM pré-anota as necessidades do produto em uma amostra de séries, com evidência literal
   (reunião, falante e citação) para cada uma;
2. dois especialistas revisam cada item de forma independente (manter, editar, remover) e acrescentam
   o que a LLM omitiu;
3. os especialistas discutem as divergências e consolidam o gabarito.

Limitação: como os especialistas partem da lista da LLM, eles tendem a se ancorar nela. Isso pode
subestimar as omissões e favorecer a forma como a LLM decompôs os requisitos.

## Como regenerar

```bash
git clone --filter=blob:none --no-checkout https://github.com/Yale-LILY/QMSum.git
cd QMSum
git checkout 83d7768c1f2b4dfeb091385d3dc7e239b8e5bb7e
git sparse-checkout set --cone data/Product
git checkout
```

Depois copie `data/Product/all/<reunião>.json` para `json/<série>/` e `txt/<série>/` (com extensão
`.txt`), em que `<série>` são os seis primeiros caracteres do nome (`ES2002a` → `ES2002`). A coluna
`split` do índice vem das pastas `train/`, `val/` e `test/` do QMSum.

## Citação

```bibtex
@inproceedings{zhong2021qmsum,
  title     = {{QMS}um: {A} {N}ew {B}enchmark for {Q}uery-based {M}ulti-domain {M}eeting {S}ummarization},
  author    = {Zhong, Ming and Yin, Da and Yu, Tao and Zaidi, Ahmad and Mutuma, Mutethia and Jha, Rahul and
               Hassan Awadallah, Ahmed and Celikyilmaz, Asli and Liu, Yang and Qiu, Xipeng and Radev, Dragomir},
  booktitle = {North American Association for Computational Linguistics (NAACL)},
  year      = {2021}
}

@inproceedings{carletta2005ami,
  title     = {The {AMI} Meeting Corpus: A Pre-announcement},
  author    = {Carletta, Jean and others},
  booktitle = {Machine Learning for Multimodal Interaction (MLMI 2005)},
  series    = {Lecture Notes in Computer Science},
  volume    = {3869},
  pages     = {28--39},
  publisher = {Springer},
  year      = {2005}
}
```
