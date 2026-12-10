# Convenções de organização

Este guia define como nomear e organizar tudo dentro desta pasta.

## 1. Estrutura de pastas

Cada pasta de primeiro nível tem um número e uma categoria. Números fixos mantêm a ordem na tela.

| Pasta | Cor de referência | Para que serve |
|---|---|---|
| `01_Projetos` | Azul | Trabalhos com começo, meio e fim |
| `02_Documentos` | Verde | Textos, relatórios, contratos, formulários |
| `03_Planilhas-e-Dados` | Amarelo | Planilhas, CSVs, bases de dados |
| `04_Apresentacoes` | Roxo | Slides e apresentações |
| `05_Midia` | Laranja | Imagens, vídeos, áudios |
| `06_Codigo-e-Scripts` | Ciano | Scripts, código, páginas web |
| `07_Referencias` | Cinza | Links, pesquisas, modelos e templates |
| `08_Arquivo` | Vermelho | Versões antigas e itens encerrados |

Subpastas seguem a mesma lógica, com número à frente:
`02_Documentos\01_Textos-e-Relatorios`, `02_Documentos\02_Contratos-e-Formularios`, e assim por diante.

**Regra de profundidade:** no máximo três níveis (pasta > subpasta > arquivo). Mais que isso fica difícil de achar.

## 2. Nomes de arquivos

Formato:

`AAAA-MM-DD_Tipo_Descricao.ext`

Exemplos:
- `2026-12-10_Relatorio_Vendas-Novembro.xlsx`
- `2026-12-10_Proposta_Cliente-Empresa-X.docx`
- `2026-12-10_Slides_Reuniao-Equipe.pptx`

Regras:
- Data no início (ano-mês-dia) faz os arquivos ordenarem sozinhos por data.
- Use **hífen (-)** dentro de uma descrição e **underline (_)** para separar partes.
- Sem acentos, cedilha, espaços nem caracteres especiais (`# % & ! ?`).
- Descrição curta e específica. Evite `final`, `novo`, `teste2`.
- Versões: acrescente `_v2`, `_v3` no fim do nome. Versões antigas vão para `08_Arquivo`.

## 3. Nomes de pastas

- Número + categoria, com hífen entre palavras: `01_Projeto-Exemplo`.
- Pastas de projeto podem ter o nome do cliente ou tema: `01_Projetos\03_Site-Loja-Joao`.
- Não use espaços no início ou no fim do nome.

## 4. Cores

O Windows não tem cor própria para pastas, então as cores valem como referência visual: use a tabela da seção 1 para escolher onde algo se encaixa. Se quiser ver cores de verdade no Explorador, é possível trocar o ícone de cada pasta por um colorido.

## 5. Quando criar pasta nova

- Crie uma pasta nova quando houver pelo menos três arquivos do mesmo tipo ou tema.
- Projetos grandes ganham pasta própria dentro de `01_Projetos`.
- Nada fica solto na raiz, exceto este guia e as pastas de categoria.

## 6. Arquivamento

Quando um projeto acabar, mova a pasta inteira para `08_Arquivo` e acrescente `_ENCERRADO` no nome. Não apague nada sem perguntar antes.
