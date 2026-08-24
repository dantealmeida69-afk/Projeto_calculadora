# ci-cd-python

Projeto de exemplo para a atividade prática "Construindo um Pipeline CI/CD com Python e GitHub Actions" (disciplina de Garantia de Software).

## Estrutura

```
ci-cd-python/
│
├── calculadora.py
├── test_calculadora.py
├── requirements.txt
└── .github/
    └── workflows/
        └── pipeline.yml
```

## Como rodar localmente

```bash
pip install -r requirements.txt
pytest -v
```

## Perguntas de evidência
coloca um pouco mais informal e mais curto as respostas

1. O que representa a etapa de CI neste projeto?

É o job ci rodando os testes toda vez que alguém dá push ou abre PR na main. Tipo um filtro: só passa se os testes passarem.

2. O que impede a execução do Continuous Delivery quando existe um defeito?

O needs: ci. Se o CI falha, o delivery nem roda — é pulado direto.

3. Qual seria a próxima etapa necessária para transformar este pipeline em Continuous Deployment?

Faltaria um passo extra pra jogar o artefato direto em produção sozinho, sem ninguém clicar em nada. Hoje ele só deixa o pacote pronto (Delivery); no Deployment, ele já publica sozinho.
