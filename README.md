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

**1. O que representa a etapa de CI neste projeto?**

A etapa de Continuous Integration é o job `ci` do workflow. Ela baixa o código, configura o Python, instala as dependências e executa os testes automatizados a cada `push` ou `pull request` na branch `main`. É o quality gate que garante que nenhuma alteração seja integrada sem antes ser validada por testes.

**2. O que impede a execução do Continuous Delivery quando existe um defeito?**

A cláusula `needs: ci` no job `delivery` faz esse job depender explicitamente do sucesso do job `ci`. Se qualquer teste falhar, o job `ci` termina com status de falha e o GitHub Actions não executa o job `delivery`, mesmo que a condição do `if` (push na `main`) seja verdadeira. Ou seja, a geração do artefato só ocorre se os testes passarem.

**3. Qual seria a próxima etapa necessária para transformar este pipeline em Continuous Deployment?**

Seria preciso adicionar, após a geração do artefato aprovado, um passo (ou job) que faça o deploy automático desse artefato para o ambiente de produção (ou staging), sem intervenção manual — por exemplo, publicando em um servidor, registry de containers, serviço de cloud (AWS/Azure/GCP) ou PyPI, dependendo do tipo de entrega do projeto. A diferença entre Continuous Delivery e Continuous Deployment é justamente essa: no Delivery o artefato fica pronto e aprovado para ser implantado (implantação manual/aprovação humana); no Deployment, a implantação em produção também é automática.
