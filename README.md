
# Matemática Computacional em Python

Repositório de exercícios práticos que traduzem conceitos de matemática computacional em pequenos programas Python. Os exemplos abordam lógica proposicional, teoria dos conjuntos, relações, funções e análise combinatória, com foco em acompanhar e experimentar os conteúdos estudados na graduação.

## Objetivo

Registrar e praticar conceitos matemáticos por meio de programas simples e independentes. Os scripts apresentam valores, realizam operações ou avaliam expressões e exibem os resultados no terminal. Alguns exemplos também solicitam dados com `input()`.

## Stack Tecnológica

| Finalidade | Tecnologia | Uso observado |
|---|---|---|
| Linguagem | Python | Implementação dos exercícios e exemplos. |
| Biblioteca padrão | `math` | Cálculo de fatoriais com `math.factorial`, em exemplos de análise combinatória. |
| Controle de versão | Git / GitHub | Hospedagem e histórico do repositório. O arquivo `.gitattributes` configura a normalização de finais de linha. |

## Estrutura do Projeto

```text
.
├── .gitattributes
├── README.md
├── analise_combinatoria/
│   ├── ex001.py ... ex006.py
├── conjuntos/
│   ├── complementar.py
│   ├── exercicio1.py
│   ├── listagemSubconjunto.py
│   ├── 10 exercicios/
│   │   ├── ex001.py ... ex010.py
│   │   └── varios_em_umarq.py
│   ├── exercicios_15_10/
│   │   └── ex001.py ... ex005.py
│   └── exercicios_semana20/
│       └── ex001.py ... ex010.py
├── funcoes_e_relacoes/
│   ├── dominio_imagem_relacao/
│   │   └── ex001.py ... ex005.py
│   ├── inversa/
│   │   ├── ex001.py
│   │   └── ex002.py
│   ├── par_ordenado/
│   │   └── ex001.py ... ex005.py
│   ├── produto_cartesiano/
│   │   ├── ex001.py, ex002.py, ex03.py
│   │   └── ex004.py ... ex008.py
│   └── relacao_binaria/
│       ├── ex001.py ... ex007.py
│       └── ex08.py
└── proposicional/
    ├── bicondicional.py
    ├── bicondicionalE.py
    ├── e001.py
    ├── e002.py
    ├── excompleto.py
    ├── exercicio.py
    ├── exercicio2.py
    ├── logiCar.py
    ├── ou001.py
    ├── ouE001.py
    ├── ouE002.py
    ├── seEntao.py
    ├── seEntaoOu.py
    ├── somenteSe.py
    ├── tabelaVerdade/
    │   ├── and.py
    │   ├── bicondicional.py
    │   ├── or.py
    │   └── seEntao.py
    └── exercicios/
        ├── dia_15_outubro/
        │   ├── ex001.py
        │   └── ex002.py
        ├── revisao/
        │   ├── diferencaSimetrica.py
        │   ├── negacao.py
        │   ├── revE001.py
        │   ├── revOu.py
        │   ├── revSeEntao.py
        │   ├── seSomenteSe.py
        │   └── varios_em_um.py
        └── semana20/
            └── ex001.py ... ex009.py
```

### Responsabilidade das pastas e arquivos

- **`analise_combinatoria/`** — exercícios de contagem, princípio multiplicativo, permutações e fatoriais. Os arquivos `ex001.py` a `ex006.py` resolvem problemas com valores definidos no próprio código; `ex003.py` e `ex006.py` usam a função `math.factorial`.
- **`conjuntos/`** — operações e problemas de teoria dos conjuntos. Os scripts exploram união, interseção, diferença, diferença simétrica, complemento, pertinência, subconjuntos, cardinalidade e problemas de contagem.
  - **`10 exercicios/`** reúne exercícios numerados e `varios_em_umarq.py`, que agrupa exemplos de operações entre conjuntos.
  - **`exercicios_15_10/`** e **`exercicios_semana20/`** organizam listas de exercícios por data ou período, mantendo os exemplos em arquivos separados.
  - **`complementar.py`**, **`exercicio1.py`** e **`listagemSubconjunto.py`** são exemplos avulsos. `exercicio1.py` também lê um valor do usuário.
- **`funcoes_e_relacoes/`** — exemplos de pares ordenados, produtos cartesianos, relações binárias, domínio, imagem e relação inversa.
  - **`dominio_imagem_relacao/`** percorre pares de uma relação para obter os primeiros e segundos elementos.
  - **`inversa/`** apresenta pares invertidos; `ex002.py` define `inverte(r)`, que constrói e retorna a relação inversa como conjunto.
  - **`par_ordenado/`** ilustra a ordem dos elementos de uma tupla e a comparação entre pares.
  - **`produto_cartesiano/`** contém exemplos de produtos cartesianos. Em `ex008.py`, a função `produto_cartesiano(a, b)` combina os elementos com dois laços, armazena os pares em um conjunto e retorna uma lista ordenada.
  - **`relacao_binaria/`** apresenta relações como conjuntos de pares ordenados.
- **`proposicional/`** — scripts sobre proposições, conectivos lógicos e avaliação de expressões booleanas.
  - **`tabelaVerdade/`** demonstra casos dos conectivos `and`, `or`, bicondicional e condicional usando valores booleanos.
  - **`exercicios/`** agrupa listas de exercícios por data, revisão ou semana. Há exemplos de negação, expressões compostas e uma tabela verdade apresentada diretamente por texto em `dia_15_outubro/ex001.py`.
  - Os arquivos diretamente na pasta incluem exemplos de conectivos e expressões, além de `logiCar.py`, que aplica condições booleanas em um cenário de entrega.
- **`README.md`** — documentação do projeto.
- **`.gitattributes`** — habilita detecção de arquivos de texto e normalização automática de finais de linha (`* text=auto`).

## Principais Implementações

### Operações com conjuntos

Os exemplos usam o tipo `set` do Python e operações como `.union()`, `.intersection()`, `.issubset()`, além dos operadores `-` e `^`. Isso permite representar conjuntos matemáticos e calcular operações entre eles sem implementar estruturas próprias.

Arquivos representativos: `conjuntos/exercicio1.py`, `conjuntos/exercicios_15_10/ex001.py`, `conjuntos/complementar.py` e `conjuntos/listagemSubconjunto.py`.

Em `complementar.py`, os conjuntos de exemplo são combinados para obter a diferença entre o universo informado e o conjunto `A`. Em `exercicio1.py`, além das operações, há uma leitura de valor pelo terminal e uma tentativa de verificar sua presença nos conjuntos.

### Produtos cartesianos e relações

Os exemplos representam pares ordenados com tuplas e relações com conjuntos de tuplas. A função `produto_cartesiano(a, b)`, em `funcoes_e_relacoes/produto_cartesiano/ex008.py`, percorre cada combinação possível com laços aninhados. Já os scripts de domínio e imagem percorrem os pares de uma relação e acumulam os componentes em conjuntos.

Arquivos representativos: `funcoes_e_relacoes/produto_cartesiano/ex008.py`, `funcoes_e_relacoes/dominio_imagem_relacao/ex001.py`, `funcoes_e_relacoes/relacao_binaria/ex001.py` e `funcoes_e_relacoes/inversa/ex002.py`.

### Relação inversa

A função `inverte(r)`, em `funcoes_e_relacoes/inversa/ex002.py`, percorre uma relação, troca a posição dos componentes de cada par e adiciona o par invertido a um novo conjunto. O exemplo demonstra decomposição de um problema em função e reutilização da operação para a relação fornecida.

### Lógica proposicional

Os scripts usam `True` e `False`, operadores lógicos (`and`, `or`, `not`) e estruturas condicionais para avaliar proposições. Em `proposicional/tabelaVerdade/and.py` e `or.py`, os valores das duas proposições são alterados para demonstrar combinações possíveis. Em `proposicional/exercicios/dia_15_outubro/ex001.py`, as linhas de uma tabela verdade são impressas como texto, junto com a classificação final da expressão.

Arquivos representativos: `proposicional/tabelaVerdade/and.py`, `proposicional/tabelaVerdade/or.py`, `proposicional/seEntao.py` e `proposicional/exercicios/revisao/varios_em_um.py`.

### Análise combinatória

Os scripts traduzem problemas de contagem em expressões aritméticas. Alguns usam o princípio multiplicativo diretamente; outros calculam fatoriais com `math.factorial`. Os dados dos problemas e as fórmulas estão escritos nos próprios arquivos, e o resultado é apresentado no terminal.

Arquivos representativos: `analise_combinatoria/ex002.py`, `analise_combinatoria/ex003.py`, `analise_combinatoria/ex004.py` e `analise_combinatoria/ex006.py`.

## Conhecimentos Técnicos Aplicados

- **Python básico e execução de scripts:** os exemplos usam variáveis, expressões, `print()`, `input()`, condicionais, laços e funções. Isso possibilita implementar e observar no terminal as soluções de problemas matemáticos.
- **Estruturas de dados nativas:** conjuntos, tuplas e listas representam, respectivamente, coleções sem elementos repetidos, pares ordenados e sequências. São aplicados especialmente em `conjuntos/` e `funcoes_e_relacoes/`.
- **Funções e decomposição:** `inverte(r)` e `produto_cartesiano(a, b)` encapsulam operações reutilizáveis em exemplos específicos, separando o cálculo da chamada e da exibição do resultado.
- **Lógica booleana:** valores booleanos e operadores lógicos modelam conectivos e expressões proposicionais; condições `if` demonstram a avaliação dessas expressões.
- **Raciocínio combinatório:** multiplicações e fatoriais traduzem problemas de contagem em cálculos executáveis; `math.factorial` é usado nos exemplos que precisam do fatorial.
- **Organização temática:** os diretórios separam os exercícios por assunto e, em algumas listas, por data ou semana. Essa organização ajuda a localizar e comparar exemplos relacionados.

## Arquitetura e funcionamento

O repositório é uma coleção de scripts independentes, organizada por tema. Não foi identificado um ponto de entrada único nem uma aplicação que coordene a execução dos módulos. Em geral, cada arquivo define valores de exemplo, executa uma operação e imprime o resultado; alguns solicitam dados pelo terminal.

Os exemplos são executados individualmente, permitindo estudar cada tópico de maneira independente.

## Como Executar o Projeto

### Pré-requisitos

- Python instalado.
- Os exemplos analisados utilizam recursos da linguagem e da biblioteca padrão.

A versão exata do Python não está especificada nos arquivos do repositório. Recomenda-se utilizar uma versão atual do Python 3.

### Execução de um exercício

Na raiz do repositório, execute o arquivo desejado com Python. Por exemplo:

```bash
python analise_combinatoria/ex002.py
python conjuntos/exercicio1.py
python funcoes_e_relacoes/produto_cartesiano/ex008.py
python proposicional/tabelaVerdade/and.py
```

Em alguns ambientes, o comando do interpretador pode ser `python3`:

```bash
python3 analise_combinatoria/ex002.py
```

Os arquivos que usam `input()` aguardam dados no terminal.

## Diagnóstico da Análise

Foram analisados **17 diretórios relevantes**, incluindo os quatro diretórios temáticos de primeiro nível e seus subdiretórios.

As tecnologias identificadas foram **Python** e a biblioteca padrão **`math`**. Os conhecimentos mais evidentes incluem:

- Lógica booleana;
- Teoria dos conjuntos;
- Relações;
- Estruturas de dados nativas;
- Funções;
- Análise combinatória.

Não foi possível confirmar uma versão mínima oficial do Python, testes automatizados ou processos de CI/CD.

O README existente mencionava tópicos que não foram encontrados nas implementações analisadas.

**Nenhuma implementação do projeto foi modificada** durante a análise.

## Considerações finais

O projeto reúne exercícios acadêmicos em Python e evidencia a aplicação de estruturas nativas da linguagem para representar conceitos matemáticos. A organização por assunto facilita a navegação e permite executar cada exemplo separadamente.

Os exercícios permitem acompanhar a aplicação prática dos conteúdos de matemática computacional por meio de operações, expressões lógicas, estruturas de dados e cálculos executados diretamente no terminal.
