# 🅿️ estaciON

Sistema de **gestão de estacionamento** para desktop, feito em Python com Tkinter e SQLite. Cadastro de clientes, controle de entrada e saída de veículos, contratos diarista e mensalista, mapa de vagas em tempo real, painel financeiro e relatórios exportáveis em PDF.

![Mapa de vagas](docs/mapa.png)

## ✨ Funcionalidades

- **Clientes**: cadastro com nome, CPF (validado), placa (padrão antigo e Mercosul) e tipo (rotativo, diarista ou mensalista). Lista em cards com busca, edição e exclusão.
- **Movimentação (rotativo)**: registro de entrada e saída por placa, com cálculo automático do valor por hora e limite máximo de horas.
- **Contratos**
  - *Diarista*: contrato por dia, com valor padrão configurável.
  - *Mensalista*: calendário interativo para escolher os dias de uso, com atalhos (dias úteis, fins de semana, todos, nenhum).
- **Mapa de vagas**: 20 vagas em 2 seções, mostrando em tempo real o que está livre e o que está ocupado (rotativo, diarista e mensalista).
- **Financeiro**: resumo de recebimentos de hoje, do mês, do ano e total geral, além da configuração de preços.
- **Relatórios**: clientes, recebimentos, recebimentos em aberto e top clientes, todos com pesquisa e **exportação para PDF**.

## 📸 Telas

### Clientes

| Cadastro | Clientes cadastrados |
|---|---|
| ![Cadastro](docs/cadastro.png) | ![Clientes](docs/clientes.png) |

### Movimentação

![Movimentação](docs/movimentacao.png)

### Contratos

| Diarista | Mensalista |
|---|---|
| ![Diarista](docs/contratos-diarista.png) | ![Mensalista](docs/contratos-mensalista.png) |

### Financeiro

| Resumo financeiro | Configuração de preços |
|---|---|
| ![Financeiro](docs/financeiro.png) | ![Preços](docs/precos.png) |

### Relatórios

![Relatórios](docs/relatorios.png)

## 🚀 Como executar

### Opção 1: executável (Windows)

1. Baixe o arquivo `estaciON-windows.zip` na página de [Releases](https://github.com/GabrielKrull/EstaciON/releases/latest).
2. Extraia o `.zip` em uma pasta qualquer.
3. Abra `estacion/estacion.exe`. Não precisa instalar nada.

> Mantenha o `estacion.exe` junto da pasta `_internal`. O banco `estacionamento.db` é criado ao lado do executável no primeiro uso.

### Opção 2: pelo código-fonte

Requisitos: Python 3.10+ (Tkinter e SQLite já vêm com o Python).

```powershell
pip install reportlab
python estacion.py
```

O banco `estacionamento.db` é criado automaticamente na pasta de execução, se ainda não existir.

### Gerar o executável

```powershell
pip install pyinstaller
pyinstaller estacion.spec
```

## 🗂️ Estrutura

```
EstaciON/
├── estacion.py          # aplicação completa (interface + regras + banco)
├── estacion.spec        # configuração do PyInstaller
├── estacionamento.db    # banco SQLite
├── docs/                # imagens usadas neste README
├── build/ dist/         # saída do PyInstaller
└── LICENSE
```

## 🛠️ Tecnologias

- [Python](https://www.python.org/) + Tkinter / ttk (interface)
- [SQLite](https://www.sqlite.org/) (tabelas `clientes`, `movimentacoes`, `contratos` e `config_financeiro`)
- [ReportLab](https://www.reportlab.com/) (geração de PDF)
- [PyInstaller](https://pyinstaller.org/) (executável)

## 📄 Licença

Distribuído sob a licença descrita em [LICENSE](LICENSE).
