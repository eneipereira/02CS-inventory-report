# Inventory Report

Aplicação Python para importar inventários em CSV, JSON ou XML e gerar relatórios simples ou completos. O relatório simples mostra as datas de fabricação e validade relevantes e a empresa com mais produtos; o completo também apresenta as quantidades por empresa.

## Requisitos

- Python 3.9 ou compatível.

## Instalação

Na raiz do projeto:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r dev-requirements.txt
pip install -e .
```

## Uso

O comando recebe o caminho do arquivo e o tipo de relatório (`simples` ou `completo`). A extensão determina o formato de importação.

```bash
inventory_report inventory_report/data/inventory.csv simples
inventory_report inventory_report/data/inventory.json completo
```

Há exemplos nos formatos CSV, JSON e XML em `inventory_report/data/`.

## Testes

```bash
pytest
```

## Estrutura

- `inventory_report/importer/`: importadores CSV, JSON e XML.
- `inventory_report/inventory/`: produto, inventário, iteração e refatoração do inventário.
- `inventory_report/reports/`: geração de relatórios simples, completos e coloridos.
- `inventory_report/data/`: inventários de exemplo.
- `tests/`: testes e fábrica de produtos.
- `Dockerfile` e `docker-compose.yml`: ambiente de desenvolvimento em contêiner.

## Autoria e origem

- **Enei (commits registrados no Git):** implementações e alterações nos importadores, inventário, relatórios, CLI e testes; adicionou `inventory_iterator.py` e `inventory_refactor.py`.
- **Trybe:** estrutura e arquivos-base do projeto, configurações, dados de exemplo e versões iniciais dos módulos e testes.
