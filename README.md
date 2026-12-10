# 🗳️ Tutorial Django — App de Enquetes

Aplicação de enquetes feita em aula seguindo o tutorial oficial do Django. Permite criar perguntas, votar nas opções e ver os resultados.

## O que pratiquei

- Models e relacionamentos (`Question` e `Choice` com chave estrangeira)
- Migrations e painel administrativo do Django
- Views, URLs e templates (lista, detalhe e resultados)
- Formulário de votação

## 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)

## ▶️ Como rodar

```bash
pip install django
python manage.py migrate
python manage.py runserver
```

Acesse `http://127.0.0.1:8000/polls/`.
