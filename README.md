# Clima Bordados — Sistema de Gestão de Fichas Técnicas, Pedidos e Insumos (MVP)

Projeto de extensão desenvolvido na disciplina **Projeto de Software** (Análise e Desenvolvimento de Sistemas — Cruzeiro do Sul) em parceria com a **Clima Bordados**, empresa familiar localizada no bairro Novo Angelim, São Luís (MA).

## Objetivo e Alinhamento com ODS 8
Digitalizar e padronizar o cadastro de clientes, fichas técnicas visuais de bordados, acompanhamento de pedidos e controle de estoque mínimo de linhas e entretelas, reduzindo retrabalho na pré-produção e fortalecendo a produtividade local (**ODS 8 — Metas 8.2 e 8.3**).

## Stack Tecnológica
- **Back-end:** Python 3.11+, FastAPI, SQLAlchemy, Pydantic, SQLite
- **Front-end:** HTML5, Jinja2, Bootstrap 5.3 (WCAG AA — contraste >= 4.5:1, alvos de toque >= 44x44px, navegação por teclado e alertas redundantes)
- **Qualidade e CI:** Pytest (testes unitários e de integração) e GitHub Actions

## Estrutura do Projeto
```text
clima-bordados-mvp/
├── .github/workflows/ci.yml   # Pipeline de Integração Contínua (GitHub Actions)
├── app/
│   ├── main.py                # Rotas FastAPI e regras de negócio (RF01-RF06)
│   ├── models.py              # Modelos SQLAlchemy (Cliente, FichaTecnica, Pedido, Insumo)
│   ├── schemas.py             # Validação de entradas Pydantic (RNF02)
│   ├── database.py            # Conexão SQLite
│   └── templates/             # Interfaces Jinja2 + Bootstrap 5.3 (Telas 1, 2 e 3)
├── tests/
│   ├── test_unit.py           # Testes unitários de regras de estoque e validação
│   └── test_integration.py    # Testes de integração das rotas FastAPI
├── requirements.txt
└── README.md
