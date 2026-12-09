# Otimização Inteira — Algoritmo Exato para o VRPSD sob Política Ótima de Reabastecimento

Trabalho final desenvolvido para a disciplina de **Otimização Inteira** no Instituto de Ciência e Tecnologia da Universidade Federal de São Paulo (**ICT-UNIFESP**).

Este repositório contém a implementação computacional, o relatório técnico e a apresentação baseados no artigo de **Salavati-Khoshghalb et al. (2019)** sobre o **Problema de Roteamento de Veículos com Demandas Estocásticas (VRPSD)** sob uma política ótima de reabastecimento, além de duas extensões propostas e avaliadas experimentalmente.

## Sobre o Projeto

No paradigma de **otimização *a priori*** em dois estágios, o VRPSD busca definir rotas fixas no primeiro estágio e, no segundo estágio, aplicar ações de recurso conforme as demandas estocásticas dos clientes se revelam:
- **Back-and-Forth (BF):** retorno reativo ao depósito após falha de capacidade.
- **Preventive Restocking (PR):** retorno preventivo ao depósito guiado por limiares ótimos ($\theta_i^*$) calculados via **Programação Dinâmica (Equação de Bellman)**.

### O que foi implementado
1. **Reprodução do Artigo Base (Integer L-Shaped):**
   - Gerador de instâncias simétricas e assimétricas conforme o protocolo experimental do artigo.
   - Avaliador exato de 2º estágio (Equação de Bellman) para a política ótima e para a política clássica.
   - Algoritmo **Integer L-Shaped** em estrutura *Branch-and-Cut* no Gurobi, com cortes de sub-rotas/capacidade (SEC/RCC), cortes de otimalidade exatos, limite inferior geral ($L^*$) e cortes de rotas parciais (LBF - topologia $\alpha$).
2. **Melhoria 1 — Branch-and-Price:**
   - Reformulação por Particionamento de Conjuntos (*Set Partitioning*) com Geração de Colunas, subproblema de precificação (ESPPRC) por rotulagem com poda otimista, ramificação em arestas fracionárias e MIP final (*Price-and-Branch*).
3. **Melhoria 2 — Política de Recurso Colaborativa Multi-Veículos:**
   - Coordenação lateral em tempo de execução entre veículos com folga de capacidade para socorrer falhas (BF) ou retornos preventivos (PR), avaliada via **Simulação de Monte Carlo** (1.000 cenários por instância) com análise de custo médio, economia de recurso ($Sav_2$), frequência de falhas e risco de cauda ($CVaR_{95\%}$).

---

## Estrutura do Repositório

```text
TrabalhoFinalOtimizacaoInteira/
├── apresentacao/                  # Slides da apresentação do trabalho
├── artigo/                        # Relatório final e material de referência
├── src/
│   ├── dados/                     # Resultados consolidados (.csv) e gráficos gerados (.png)
│   └── Implementacao_OI.ipynb     # Notebook principal com toda a implementação e experimentos
├── LICENSE                        # Licença MIT
└── README.md                      # Documentação do repositório
```

---

## Principais Resultados

Os experimentos foram conduzidos em **8 instâncias de benchmark** (simétricas e assimétricas), variando de 8 a 14 clientes, 2 a 3 veículos e coeficientes de preenchimento $f \in \{0{,}90;\ 0{,}92;\ 0{,}94\}$, com limite de tempo de 35s por método e 1.000 cenários de Monte Carlo.

### 1. Desempenho Computacional: Integer L-Shaped vs. Branch-and-Price
- Na instância mais complexa (`asi_n15_m3_f94_s41`, 14 clientes e 3 veículos), o **Branch-and-Price** reduziu drasticamente o tempo de solução frente ao **Integer L-Shaped** (que atingiu o limite de ~35,4 s com gap de 1,60%), resolvendo em menos de 3 segundos com gap de 0,95%.
- O tempo médio global caiu em mais de **6 vezes** com a abordagem de geração de colunas.

### 2. Impacto das Políticas de Recurso (Simulação de Monte Carlo)
| Política de Recurso | Custo Total Médio | Economia no Custo de Recurso ($Sav_2$ médio) | Faixa de Economia ($Sav_2$) |
| :--- | :---: | :---: | :---: |
| **Clássica** (apenas BF) | 472,15 | — | — |
| **Ótima** (Bellman — Artigo) | 466,47 | **24,69%** | 11,03% a 54,24% |
| **Colaborativa** (Melhoria 2) | 462,56 | **50,78%** | 32,71% a 78,06% |

Além da redução no custo esperado, a política colaborativa reduziu significativamente a frequência de falhas em rota e o risco de cauda ($CVaR_{95\%}$). Todos os arquivos de saída (`resultados_comparacao_vrpsd.csv`, `comparacao_algoritmos_e_custos.png` e `monte_carlo_e_mapa_rotas.png`) encontram-se na pasta `src/dados/`.

---

## Como Executar

### Pré-requisitos
- Python 3.11+ (ou ambiente Google Colab)
- Licença ativa do **Gurobi** (acadêmica ou comercial) para instâncias maiores, ou licença restrita padrão do `gurobipy` para os testes incluídos no notebook.

### Instalação das dependências
```bash
pip install gurobipy numpy pandas matplotlib seaborn networkx jupyter
```

### Executando o Notebook
1. Clone o repositório:
   ```bash
   git clone https://github.com/Gu1lh3rm3-Arauj0/TrabalhoFinalOtimizacaoInteira.git
   cd TrabalhoFinalOtimizacaoInteira
   ```
2. Abra o notebook `src/Implementacao_OI.ipynb` no **Jupyter Notebook**, **VS Code** ou **Google Colab**.
3. Execute as células sequencialmente para gerar as instâncias, rodar os algoritmos, executar as simulações de Monte Carlo e reproduzir as tabelas e gráficos salvos em `src/dados/`.

---

## Referência Principal

> Salavati-Khoshghalb, M., Gendreau, M., Jabali, O., & Rei, W. (2019). *An exact algorithm to solve the vehicle routing problem with stochastic demands under an optimal restocking policy*. **European Journal of Operational Research**, 273(1), 175–189.

---

## 📄 Licença

Este projeto está licenciado sob a licença **MIT** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.
