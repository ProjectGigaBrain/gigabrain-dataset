# Ground truth de requisitos: PURE e QMSum

Esta branch reúne as **pré-anotações de requisitos** usadas para validar o Gigabrain, junto com as
fontes de onde elas foram extraídas:

- **`pure/`**: os documentos de requisitos originais (SRS) do dataset PURE e, para cada um, a lista de
  todos os requisitos que o documento contém;
- **`qmsum/`**: as transcrições das reuniões reais ES2002–ES2016 do QMSum (AMI) e, para cada série, as
  necessidades do produto discutidas nas reuniões.

As listas foram geradas por LLM e são **pré-anotações**: viram ground truth só depois da revisão de
dois especialistas, que mantêm, editam ou removem cada item e acrescentam o que faltou.

## Estrutura

```text
.
├── README.md
├── pure/
│   ├── originais/                       18 SRS em PDF (+ 1999-dii.htm)
│   └── ground_truth/<doc>_requisitos.json
└── qmsum/
    ├── transcricoes/
    │   ├── json/<série>/<reunião>.json   cópia byte a byte do QMSum
    │   └── txt/<série>/<reunião>.txt     mesmo conteúdo, em .txt (para o NotebookLM)
    └── ground_truth/<série>/
        ├── <série>_requirements_ground_truth.json
        └── <série>_validacao.json
```

## Como as listas foram geradas

Nos dois casos, o modelo foi o **Gemini 4 Hydrogen (`gemini-4-hydrogen-medium`)**, chamado pelo
Antigravity CLI (`agy`) com saída em JSON validada por schema. O Gemini é de uma família diferente da do
modelo usado pelo Gigabrain (DeepSeek), o que evita que o sistema avaliado seja comparado com a saída de
um modelo parecido com ele. Cada documento ou série passou por uma **extração** e por uma **segunda
passada** na mesma conversa, que procura o que faltou e aponta o que não é requisito.

Depois das chamadas ao modelo, uma validação automática (sem LLM) confere cada item contra a fonte:
texto literal no PDF, citação literal na transcrição e comparação com a lista de requisitos do XML do
PURE.

## `pure/`

### `originais/`

Os 18 documentos do dataset **PURE** (*Public Requirements Engineering Dataset*, Ferrari, Spagnolo e
Gnesi, RE 2017; [Zenodo 10.5281/zenodo.1414117](https://doi.org/10.5281/zenodo.1414117), CC BY 4.0),
os mesmos usados para gerar as reuniões sintéticas do Gigabrain. O `1999-dii` também está em `.htm`.

### `ground_truth/<doc>_requisitos.json`

**Todos** os requisitos do documento, não só os 60 sorteados para as reuniões sintéticas. O prompt foi
escrito para ser inclusivo: além das frases com "shall", "must", "should" ou "will", entram as
descrições do que o sistema ou seus módulos fazem, e na dúvida o item entra com confiança baixa. Perder
um requisito foi considerado pior do que incluir um duvidoso, que os especialistas removem depois.

| campo | conteúdo |
|---|---|
| `doc_id`, `source` | documento e PDF de origem |
| `n_requirements`, `by_class` | total e contagem por classe (FR/NFR) |
| `n_flagged_not_requirement` | itens que a segunda passada marcou como "não é requisito" |
| `requirements[]` | um item por frase de requisito (ver abaixo) |
| `open_items[]` | o que o documento deixa em aberto (TBD, TBC, *action items*) |
| `validation` | conferência automática contra o PDF e o XML (ver abaixo) |

Cada requisito tem:

| campo | conteúdo |
|---|---|
| `id` | `<doc>:E0001`, `E0002`… na ordem do documento |
| `text` | texto **literal** do documento |
| `section`, `doc_req_id` | seção e identificador que o documento dá ao requisito (ou `null`) |
| `class`, `subtype` | FR ou NFR; subtipo ISO/IEC 25010 para NFR (PE, SE, US, LF, A, SA, PO, MN, SC, L, FT, OT) |
| `modality` | shall, must, should, will, may, none (sem verbo modal) ou other |
| `compound`, `parts` | se a frase reúne vários requisitos, e quais |
| `confidence`, `note` | confiança da LLM e observação para o revisor |
| `flagged_not_requirement` | presente quando a segunda passada considerou que não é requisito (com o motivo) |
| `from_second_pass` | presente quando o item foi acrescentado na segunda passada |
| `literal_status`, `literal_score` | `literal` (igual ao PDF), `ruido_de_layout` (igual, salvo IDs, números, marca d'água ou quebras que o PDF intercala), `alterado` ou `ausente`; e a fração de sequências de 4 palavras encontradas no PDF |
| `xml_ids`, `gabarito_ids` | requisitos correspondentes na lista do XML do PURE e no gabarito das reuniões sintéticas |

Em `validation`:

- `lista_xml`: comparação com os requisitos que o gerador de reuniões extraiu do XML do PURE.
  `encontrados_inteiros` conta os itens do XML cobertos por um requisito extraído; `encontrados_divididos`,
  os cobertos por várias frases consecutivas (o XML guarda o parágrafo ou a linha de tabela inteira, e
  a extração separa por frase). Também lista `faltando` (só no XML) e `so_na_extracao`.
- `coverage`: seções que a LLM declarou ou que têm requisitos no XML e ficaram sem nenhum item extraído.
- `problems`: textos que não batem com o PDF.

**Números (18 documentos):** 7.444 requisitos extraídos, contra 2.926 na lista do XML, dos quais 2.576
(88%) aparecem na extração. 6.515 textos são literais e 563 só diferem por ruído de layout. Os 366
`alterado`/`ausente` ficam quase todos em documentos com tabelas em colunas (TCS, EIRENE-sys, PEPPOL); nos
casos conferidos, o texto existia no PDF. 1.221 itens têm confiança baixa e 3.009 não têm verbo modal:
são os primeiros candidatos a corte na revisão.

## `qmsum/`

### `transcricoes/`

As 60 reuniões das séries **ES2002 a ES2016** do domínio *Product* do **QMSum** (Zhong et al., NAACL
2021; [Yale-LILY/QMSum](https://github.com/Yale-LILY/QMSum), commit `83d7768`, licença MIT), que vêm do
**AMI Meeting Corpus** (Carletta et al., 2005; CC BY 4.0). Em cada série, uma equipe de quatro pessoas
(Project Manager, Marketing, User Interface, Industrial Designer) projeta um controle remoto de TV em
quatro reuniões: `a` kick-off, `b` design funcional, `c` design conceitual, `d` design detalhado.

Os arquivos são cópias sem alteração do QMSum. A transcrição está em `meeting_transcripts` (lista de
turnos com `speaker` e `content`). Os campos `topic_list`, `general_query_list` e `specific_query_list`
são resumos escritos pelos anotadores do QMSum e foram ignorados na extração.

### `ground_truth/<série>/<série>_requirements_ground_truth.json`

As necessidades do produto discutidas nas quatro reuniões da série.

- `table_1_requirements[]`: `id` (N01…), `need` (uma frase), `class` (FR, NFR ou CON para custo, preço e
  marca), `status` (`accepted`, `proposed`, `rejected` ou `open`, pela última menção), `raised_by`,
  `evidence`, `history` (valores anteriores), `vague`, `confidence` e `note`.
- `table_2_open_alternatives[]`: alternativas comparadas sem decisão, com `topic`,
  `options_discussed` e `evidence`.

A evidência é uma citação literal no formato `[ES2003a:T0056] Project Manager: "..."`, em que `T0056` é a
posição do turno em `meeting_transcripts` (a mesma usada em `relevant_text_span` no QMSum). O número do
turno não vem da LLM: o script localiza a citação na transcrição e o escreve.

### `ground_truth/<série>/<série>_validacao.json`

Quantos itens a segunda passada acrescentou, distribuição por status e as citações que não foram
encontradas literalmente na reunião e no falante indicados.

**Números (15 séries):** 929 necessidades (316 FR, 481 NFR, 132 CON; 612 aceitas, 129 propostas, 166 rejeitadas, 22 em aberto) e 34 alternativas em aberto. A segunda passada acrescentou 145 itens. Das 1.641 citações, 1.639 foram encontradas literalmente na reunião e no falante indicados; as 2 restantes (ES2012, N26 e N40) existem na transcrição, mas uma omite uma hesitação ("um") e a outra junta dois turnos seguidos do mesmo falante.

## Limitações

- **Pré-anotação, não gabarito final.** Os especialistas partem da lista da LLM e tendem a se ancorar
  nela, o que pode subestimar as omissões e favorecer a forma como a LLM decompôs os requisitos.
- **Granularidade.** No PURE, a extração separa por frase; o XML e o gabarito das reuniões guardam
  parágrafos ou linhas de tabela inteiras. A comparação soma frases consecutivas para compensar, mas
  itens estruturados (como os blocos Input/Processing/Output do `2003-qheadache`) ainda aparecem como
  faltando sem estarem de fato ausentes.
- **Excesso.** O prompt inclusivo traz muitos itens descritivos (sem verbo modal, confiança baixa), que
  precisam ser cortados na revisão.
- **Domínio único no QMSum.** Todas as séries tratam do mesmo produto (controle remoto).
- **Propriedade intelectual dos SRS.** Os curadores do PURE avisam que os documentos foram coletados na
  web e que os direitos de origem são desconhecidos.
