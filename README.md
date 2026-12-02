# Ground truth de requisitos: PURE e QMSum

Pré-anotações de requisitos geradas por LLM (`gemini-4-hydrogen-medium`), para revisão por especialistas.

```text
├── pure/
│   ├── originais/                         18 SRS do PURE (PDF; 1999-dii também em .htm)
│   └── ground_truth/<doc>_requisitos.json  todos os requisitos de cada SRS (7.444)
└── qmsum/
    ├── transcricoes/json|txt/<série>/      reuniões ES2002–ES2016 do QMSum (60), sem alteração
    └── ground_truth/<série>/
        ├── <série>_requirements_ground_truth.json   necessidades do produto (929) e alternativas em aberto
        └── <série>_validacao.json                   citações não encontradas e o que a segunda passada mudou
```

Fontes: [PURE](https://doi.org/10.5281/zenodo.1414117) (CC BY 4.0) e [QMSum](https://github.com/Yale-LILY/QMSum)
(MIT), domínio Product, que vem do AMI Meeting Corpus (CC BY 4.0).
