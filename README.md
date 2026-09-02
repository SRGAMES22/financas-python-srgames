# App de Finanças Pessoais

Aplicação web simples para controle de receitas e despesas.

## Funcionalidades
- Cadastro de transações (entrada/saída)
- Visualização de saldo atual
- Listagem e filtros de movimentações
- Persistência com SQLite

## Tecnologias
- Python 3
- Flask + Flask-SQLAlchemy
- SQLite
- Jinja2 (templates)

## Como executar
```bash
git clone https://github.com/SRGAMES22/financas-python-srgames.git
cd financas-python-srgames

python -m venv venv
# Windows: venv\Scripts\activate
# Linux/Mac: source venv/bin/activate
pip install -r requirements.txt   # ajuste o nome do arquivo se necessário
python view.py
