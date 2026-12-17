# Ferramenta Computacional para Dimensionamento de Lastro e Cubagem de Via Permanente (Lcvp)

> [!WARNING]
> Este projeto foi desenvolvido por estudantes no contexto de uma disciplina de graduação e possui finalidade exclusivamente educacional. Os resultados não foram necessariamente validados para uso profissional e devem ser utilizados com cautela e verificados independentemente.

## Descrição
Em uma ferrovia, o peso do trem passa pelas rodas, pelo trilho e pelo dormente e chega ao solo por uma camada de pedra britada chamada LASTRO. Se essa camada for fina demais, o solo cede e a linha se deforma. Se for grossa demais, a obra fica mais cara.

Esse projeto, desenvolvido para a disciplina de Projetos Integrados III (ENG01066), calcula a __espessura mínima da camada de lastro__ e a __quantidade de pedra necessária__ para um trecho de ferrovia. O método utilizado é o da aula sobre superestrutura ferroviária: sublastro e lastro, com a fórmula de Talbot administrada pelo professor Fernando Dutra Michel na disciplina Infra Fer-Hidro-Aéro-Dutoviária (ENG09030).

**Principais Funcionalidades**
- Descobrir qual a altura mínima de lastro ($h$) que deve existir sob os dormentes para que a pressão que chega na plataforma não ultrapasse a pressão que o solo suporta com segurança.
- Com $h$ definido, calcular quanto material de lastro e quantos dormentes serão necessários no trecho (cubagem líquida e majorada).
- Exibir o relatório executivo no terminal e visualizar a seção transversal tipo por meio de interface gráfica desktop (Tkinter).

## Instalação

Python >=3.11, <=3.14 (gerenciado com Poetry)

tkinter (biblioteca padrão do Python): gera a interface gráfica e o desenho da seção tipo

tabulate (opcional): desenha tabelas formatadas no terminal

Por exemplo:

```bash
poetry install
poetry run pip install tabulate # É uma biblioteca opcional que desenha tabelas bonitas no terminal
```

## Uso

### Representação Esquemática da Seção Transversal

![Representação esquemática da seção transversal da via permanente](docs/imagens/secao_transversal_esquema.png)

| Elemento / Variável | Símbolo | Descrição |
| :--- | :---: | :--- |
| Bitola | — | Distância interna entre os trilhos (ex.: $1{,}00\text{ m}$ na bitola estreita e $1{,}60\text{ m}$ na bitola larga) |
| Espessura do lastro | $h$ | Altura mínima da camada de pedra britada sob a face inferior do dormente |
| Dormente | $\text{comp}$, $\text{larg}$, $\text{alt}$ | Comprimento, largura e altura do dormente (com parcela enterrada no lastro e parte descoberta) |
| Faixa efetiva de soca | $s$ ($\text{comp soca}$) | Extensão socada sob um trilho ($2 \times \text{soca lateral}$) usada no cálculo da pressão $P_m$ |
| Ombreira | $\text{larg ombro}$ | Largura lateral de lastro em cada extremidade do dormente |
| Inclinação do talude | $1:x$ | Proporção vertical : horizontal das laterais do lastro |
| Largura superior e base inferior | $b$ e $B$ | Largura do topo ($b = \text{comp dormente} + 2 \cdot \text{larg ombro}$) e da base ($B = b + 2 \cdot h \cdot x$) |
| Plataforma / Sublastro | $\text{CBR}$, $P_{ap}$ | Solo de fundação caracterizado pelo índice $\text{CBR}$ e pressão admissível $P_{ap}$ |

### 1. Dimensionamento Estrutural (8 Passos de Talbot)
Segue os 8 passos da aula ($P, P_g, k_v, P_v, P_m, P_r, P_{ap}, h$). A altura mínima de lastro utiliza a Equação de Talbot:

PASSO 1 – Quanto peso cada roda carrega?

$$P = \frac{\text{peso total}}{\text{num rodas}} \quad [\text{kgf}]$$

Exemplo: vagão de 119.000 kg com 8 rodas -> $P = 119000 / 8 = 14.875\text{ kgf}$ por roda.

PASSO 2 – Quanto do peso de UMA roda fica em UM dormente?

$$P_g = P \cdot \left(\frac{\text{espaçamento dormentes}}{\text{dist eixos}}\right) \quad [\text{kgf}]$$

PASSO 3 – Quanto o movimento "aumenta" o peso? (coeficiente dinâmico)

$$k_v = 1 + \frac{4{,}5 \cdot v^2}{100000} \quad (\text{adotando } k_v \ge 1{,}4)$$

PASSO 4 – Peso "de projeto" sobre um dormente (já com o efeito do movimento)

$$P_v = P_g \cdot k_v \quad [\text{kgf}]$$

PASSO 5 – Pressão que o dormente faz na pedra logo abaixo dele

$$P_m = \frac{P_v}{\text{comp soca} \cdot \text{larg dormente} \cdot 10000} \quad [\text{kgf/cm}^2]$$

PASSO 6 – Pressão que faria o solo ROMPER (ceder)

$$P_r = 0{,}7 \cdot \text{CBR} \quad [\text{kgf/cm}^2]$$

PASSO 7 – Pressão que aceitamos aplicar no solo (com folga de segurança)

$$P_{ap} = \frac{P_r}{\text{fator segurança}} \quad [\text{kgf/cm}^2]$$

PASSO 8 – Qual a espessura mínima de pedra? (Equação de Talbot)

$$h_{\text{pol}} = \left(\frac{16{,}8 \cdot P_m}{P_{ap}}\right)^{1/1{,}25} \implies h_{\text{m}} = \frac{h_{\text{pol}} \cdot 2{,}54}{100} \quad [\text{m}]$$

### 2. Modelagem Geométrica e Cubagem
Com a altura $h$ definida, calculam-se as dimensões da seção transversal e os volumes ao longo do trecho:

- **Largura superior do lastro ($b$):**
  $$b = \text{comp dormente} + 2 \cdot \text{larg ombro} \quad [\text{m}]$$
- **Largura da base inferior do lastro ($B$):**
  $$B = b + 2 \cdot h \cdot \text{inclinação talude} \quad [\text{m}]$$
- **Área da seção transversal tipo ($A_{\text{seção}}$):**
  $$A_{\text{seção}} = (b \cdot \text{alt dormente}) + \frac{(B + b) \cdot h}{2} \quad [\text{m}^2]$$
- **Volume bruto da seção tipo no trecho ($V_{\text{seção}}$):**
  $$V_{\text{seção}} = A_{\text{seção}} \cdot \text{extensão trecho (m)} \quad [\text{m}^3]$$
- **Volume unitário do dormente ($V_d$) e volume total de dormentes ($V_{ds}$):**
  $$V_d = \text{comp dormente} \cdot \text{larg dormente} \cdot \text{alt dormente} \quad [\text{m}^3]$$
  $$V_{ds} = \text{qtd dormentes/km} \cdot V_d \cdot \text{extensão trecho (km)} \quad [\text{m}^3]$$
- **Volume líquido de lastro ($V_L$) e volume majorado ($V_{L,\text{maj}}$):**
  $$V_L = V_{\text{seção}} - V_{ds} \quad [\text{m}^3]$$
  $$V_{L,\text{maj}} = V_L \cdot \left(1 + \frac{\text{fator majoração (\%)}}{100}\right) \quad [\text{m}^3]$$

### 3. Execução do Programa

Para executar o programa interativo no **terminal (CLI)**:

```bash
poetry run python src/Lcvp/main.py
```

![Execução do programa pelo terminal](docs/imagens/uso_terminal.png)

Para abrir a **interface gráfica desktop**:

```bash
poetry run python src/Lcvp/interface_grafica.py
```

![Execução do programa pela interface gráfica](docs/imagens/uso_interface_grafica.png)

## Exemplos

O diretório [`exemplos/`](exemplos/) contém dois scripts prontos que reproduzem exercícios da disciplina ENG09030 sem precisar digitar os dados manualmente:

### Exemplo 1 — Ferrovia de Bitola Estreita (350 km)
Arquivo: [`exemplos/exemplo_lastro_ferrovia.py`](exemplos/exemplo_lastro_ferrovia.py) (transporte de produtos agrícolas e carga geral).

- **Dados de entrada:**

| Parâmetro | Valor | Parâmetro | Valor |
| :--- | :--- | :--- | :--- |
| Carga total do vagão | $90.000\text{ kgf}$ | Dormente (comp. $\times$ larg. $\times$ alt.) | $2{,}00 \times 0{,}22 \times 0{,}16\text{ m}$ |
| Eixos / Rodas | $4$ eixos ($8$ rodas) | Soca por lado / Efetiva ($s$) | $30\text{ cm}$ / $0{,}60\text{ m}$ |
| Velocidade operacional | $70\text{ km/h}$ | Ombreira / Talude | $35\text{ cm}$ ($0{,}35\text{ m}$) / $1:1{,}5$ |
| Distância entre eixos | $1{,}574\text{ m}$ | Extensão do trecho | $350\text{ km}$ ($350.000\text{ m}$) |
| Espaçamento entre dormentes | $55\text{ cm}$ ($0{,}55\text{ m}$) | Dormentes por km | $1.820\text{ und/km}$ |
| CBR / Fator de segurança ($N_s$) | $30\%$ / $5{,}5$ | Majoração do lastro | $10\%$ |

- **Hipóteses adotadas:**
  - Como $v = 70\text{ km/h}$ resulta em $k_{v,\text{calc}} = 1{,}2205 < 1{,}4$, adota-se o mínimo normativo $k_v = 1{,}400$.
  - Mantém-se precisão completa em ponto flutuante nas etapas intermediárias ($h = 26{,}040\text{ cm}$ no código vs. $26{,}039\text{ cm}$ no caderno).
  - Na cubagem do script de terminal usa-se $h$ exato e altura integral do dormente ($0{,}16\text{ m}$), com arredondamento de $A_{\text{seção}}$ e $V_d$ em 2 casas decimais. *(Na interface gráfica, o preset desconta $5\text{ cm}$ descobertos do dormente.)*

- **Procedimento de execução:**
  - No terminal (a partir da raiz do projeto):
    ```bash
    poetry run python exemplos/exemplo_lastro_ferrovia.py
    ```
  - Na interface gráfica: execute `poetry run python src/Lcvp/interface_grafica.py` e clique em **Exemplo 1: Bitola Estreita (350 km)**.

- **Resultados esperados (script de terminal):**

| Parâmetro | Valor esperado | Parâmetro | Valor esperado |
| :--- | :--- | :--- | :--- |
| $P$ / $P_g$ | $11.250{,}000$ / $3.931{,}067\text{ kgf}$ | Área da seção tipo | $1{,}24\text{ m}^2$ (caderno: $1{,}24\text{ m}^2$) |
| $k_v$ / $P_v$ | $1{,}400$ / $5.503{,}494\text{ kgf}$ | Volume da seção tipo | $434.000{,}00\text{ m}^3$ |
| $P_m$ / $P_r$ / $P_{ap}$ | $4{,}169$ / $21{,}000$ / $3{,}818\text{ kgf/cm}^2$ | $V_d$ / $V_{ds}$ | $0{,}07\text{ m}^3$ / $44.590{,}00\text{ m}^3$ |
| Altura mínima $h$ | $> 26{,}040\text{ cm}$ (caderno: $\ge 26{,}039\text{ cm}$) | $V_L$ / **$V_{L,\text{maj}}$** | $389.410{,}00\text{ m}^3$ / **$428.351{,}00\text{ m}^3$** |

### Exemplo 2 — Ferrovia de Bitola Larga (200 km)
Arquivo: [`exemplos/exemplo_bitola_larga.py`](exemplos/exemplo_bitola_larga.py) (escoamento de minério de ferro).

- **Dados de entrada:**

| Parâmetro | Valor | Parâmetro | Valor |
| :--- | :--- | :--- | :--- |
| Carga total do vagão | $119.000\text{ kgf}$ | Dormente (comp. $\times$ larg. $\times$ alt.) | $2{,}80 \times 0{,}24 \times 0{,}17\text{ m}$ |
| Eixos / Rodas | $4$ eixos ($8$ rodas) | Soca por lado / Efetiva ($s$) | $40\text{ cm}$ / $0{,}80\text{ m}$ |
| Velocidade operacional | $70\text{ km/h}$ | Ombreira / Talude | $30\text{ cm}$ ($0{,}30\text{ m}$) / $1:1{,}5$ |
| Distância entre eixos | $2{,}00\text{ m}$ | Extensão do trecho | $200\text{ km}$ ($200.000\text{ m}$) |
| Espaçamento entre dormentes | $55\text{ cm}$ ($0{,}55\text{ m}$) | Dormentes por km | $1.820\text{ und/km}$ |
| CBR / Fator de segurança ($N_s$) | $18{,}5\%$ / $5{,}5$ | Majoração do lastro | $10\%$ |

- **Hipóteses adotadas:**
  - Adota-se o mínimo normativo $k_v = 1{,}400$ (para $v = 70\text{ km/h}$).
  - Aplica-se arredondamento construtivo para cima em $h$ para a cubagem: $h_{\text{exato}} = 29{,}326\text{ cm} \rightarrow h_{\text{adotado}} = 30{,}00\text{ cm}$.
  - No script de terminal considera-se a altura total do dormente ($17\text{ cm}$); na interface gráfica descontam-se $5\text{ cm}$ descobertos ($12\text{ cm}$ enterrados).

- **Procedimento de execução:**
  - No terminal (a partir da raiz do projeto):
    ```bash
    poetry run python exemplos/exemplo_bitola_larga.py
    ```
  - Na interface gráfica: execute `poetry run python src/Lcvp/interface_grafica.py` e clique em **Exemplo 2: Bitola Larga (200 km)**.

- **Resultados esperados:**

| Parâmetro | Script de terminal ($17\text{ cm}$) | Interface gráfica ($12\text{ cm}$ enterrados) |
| :--- | :--- | :--- |
| $P$ / $P_g$ / $k_v$ / $P_v$ | $14.875{,}000$ / $4.090{,}625\text{ kgf}$ / $1{,}400$ / $5.726{,}875\text{ kgf}$ | $14.875{,}000$ / $4.090{,}625\text{ kgf}$ / $1{,}400$ / $5.726{,}875\text{ kgf}$ |
| $P_m$ / $P_r$ / $P_{ap}$ | $2{,}983$ / $12{,}950$ / $2{,}355\text{ kgf/cm}^2$ | $2{,}983$ / $12{,}950$ / $2{,}355\text{ kgf/cm}^2$ |
| Altura mínima $h$ (adotada) | $> 29{,}326\text{ cm}$ ($30{,}00\text{ cm}$) | $> 29{,}326\text{ cm}$ ($30{,}00\text{ cm}$) |
| Área / Volume da seção tipo | $1{,}73\text{ m}^2$ / $346.000{,}00\text{ m}^3$ | $1{,}56\text{ m}^2$ / $312.000{,}00\text{ m}^3$ |
| $V_d$ / $V_{ds}$ | $0{,}11\text{ m}^3$ / $40.040{,}00\text{ m}^3$ | $0{,}08\text{ m}^3$ / $29.120{,}00\text{ m}^3$ |
| $V_L$ / **$V_{L,\text{maj}}$** | $305.960{,}00\text{ m}^3$ / **$336.556{,}00\text{ m}^3$** | $282.880{,}00\text{ m}^3$ / **$311.168{,}00\text{ m}^3$** |

## Testes

Os testes automatizados estão no arquivo [`tests/test_lcvp.py`](tests/test_lcvp.py) e validam os 8 passos da fórmula de Talbot, o limite normativo mínimo $k_v \ge 1{,}4$, a proteção contra divisão por zero ($\text{CBR} = 0$), a cubagem da seção transversal e a geração do relatório no terminal.

Para executá-los:

```bash
poetry run pytest -v
```

## Estrutura do projeto

```text
.
├── src/
│   └── Lcvp/
│       ├── __init__.py
│       ├── calculos.py
│       ├── entrada_dados.py
│       ├── interface.py
│       ├── interface_grafica.py
│       ├── main.py
│       └── modelagem_geometrica.py
├── tests/
│   └── test_lcvp.py
├── exemplos/
│   ├── exemplo_bitola_larga.py
│   └── exemplo_lastro_ferrovia.py
├── docs/
│   └── imagens/
│       ├── secao_transversal_esquema.png
│       ├── uso_interface_grafica.png
│       └── uso_terminal.png
├── README.md
├── LICENSE
└── pyproject.toml
```

- Código-fonte: [`src/Lcvp/`](src/Lcvp/) • Exemplos: [`exemplos/`](exemplos/) • Testes: [`tests/test_lcvp.py`](tests/test_lcvp.py) • Documentação e figuras: [`docs/`](docs/)

## Versão Estável

A versão estável do programa está disponível na aba [**Releases**](https://github.com/ProjetosIntegrados/lcvp/releases) deste repositório. Para utilizá-la, baixe o pacote da release mais recente (ou clone o repositório), execute `poetry install` na raiz e valide com `poetry run pytest -v`.

## Desenvolvimento

COMO O PROGRAMA FUNCIONA (visão geral)
--------------------------------------------------------------------------------
1. Pergunta e valida os dados ao usuário (`entrada_dados.py`)
2. Calcula pesos, pressões e a espessura mínima $h$ por Talbot (`calculos.py`)
3. Calcula o tamanho da seção e a quantidade de pedra necessária (`modelagem_geometrica.py`)
4. Mostra o relatório em tabelas no terminal (`interface.py`) ou na janela gráfica (`interface_grafica.py`)
 
**Unidades de medidas**
- comprimento e dimensões em metros ($\text{m}$) ou centímetros ($\text{cm}$) na entrada;
- cargas em $\text{kgf}$ para pesos;
- pressões em $\text{kgf/cm}^2$;
- velocidade em $\text{km/h}$;
- áreas em $\text{m}^2$ e volumes em $\text{m}^3$.

O programa responde a duas perguntas:
  1) Que espessura ($h$) a camada de pedra precisa ter para que o solo aguente?
  2) Quantos metros cúbicos de pedra devem ser comprados para o trecho todo?

## Autores

**Alunos**

- Bruna Soldera Terres (2026/2)
- Tainá Yumi Isse Sato (2026/2)

**Professores orientadores**

- Felipe Pinto da Motta Quevedo
- Felipe Schaedler de Almeida

## Referências

Slides de aula da disciplina ENG09030 - Infra Fer-Hidro-Aéro-Dutoviária do professor Fernando Dutra Michel

## Licença

Este projeto está distribuído sob a licença MIT. Consulte o arquivo [`LICENSE`](LICENSE).