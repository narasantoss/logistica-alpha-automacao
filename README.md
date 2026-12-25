# Logística Alpha

Programa de computador para cadastrar fretes e clientes sem precisar editar a planilha na mão. Os dados são preenchidos em uma tela e salvos em arquivos CSV.

Fiz este projeto em 2025, enquanto estudava análise de dados no bootcamp da Generation Brasil.

![Tela inicial da Logística Alpha](docs/tela.png)

## O que ele faz

- Cadastra fretes: registro, origem, destino, cliente, produto e status
- Cadastra clientes: registro, nome, sobrenome, cidade e bairro
- Avisa quando falta um campo obrigatório (registro e cliente no frete, nome no cliente)
- Avisa quando o CSV está aberto em outro programa e não pode ser salvo

## Como rodar

Você precisa do Python 3. O Tkinter já vem junto na instalação do Windows.

```bash
pip install -r requirements.txt
python main.py
```

Os cadastros são salvos em `dados_frete.csv` e `dados_clientes.csv`, na pasta de onde o programa foi aberto. Se os arquivos não existirem, ele cria.

## Arquivos

| Arquivo | O que tem |
|---|---|
| `main.py` | As telas, feitas com Tkinter |
| `funcoes.py` | As validações e o salvamento com Pandas |
| `requirements.txt` | A dependência do projeto |

## Próximos passos

- [ ] Listar os cadastros na tela
- [ ] Impedir registros repetidos
- [ ] Trocar os CSVs por um banco de dados
