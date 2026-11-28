# Detecção de Estados de Ansiedade em Sinais de EEG utilizando Escalogramas Wavelet e EEG-Conformer
 
Trabalho de Conclusão de Curso de Engenharia de Telecomunicações, Instituto Federal de Santa Catarina (IFSC), Campus São José, 2026.
 
- **Autora:** Júlia Espíndola Steinbach
- **Orientador:** Prof. Dr. Ramon Mayor Martins
- **Coorientadora:** Profa. Dra. Elen Macedo Lobato
> Este projeto é uma investigação experimental com uma base pública pequena. Ele **não tem finalidade diagnóstica** e não substitui avaliação clínica ou psicológica.
 
## O que este repositório faz
 
Compara duas formas de entrada para o EEG-Conformer (Song et al., 2023) na classificação binária entre **ansiedade** e **não ansiedade**, na base DASPS (Baghdadi et al., 2019):
 
- **1D:** sinal temporal multicanal (14 canais × 128 amostras por janela de 1 s).
- **2D:** escalogramas da Transformada Wavelet Contínua (14 eletrodos × 24 frequências × 64 instantes), com o modelo adaptado na entrada e no bloco convolucional.
## Estrutura
 
```
.
├── tcc_eeg_conformer.ipynb            # notebook de referência: configuração padrão, com saídas e gráficos
└── resultados/
    ├── registro_experimentos.csv      # registro bruto de todos os experimentos (1 linha por modelo)
    └── planilha-organizada.xlsx       # as mesmas variações, organizadas para leitura
```
 
- **O notebook** traz os resultados da configuração padrão (rotulagem por quadrantes, validação por situação, semente 42). As saídas e os gráficos ficam visíveis direto no GitHub.
- **O CSV** guarda, para cada execução, os parâmetros usados e as métricas (média e desvio entre folds, métricas agregadas e tempo de execução).
- **A planilha** é a versão mais fácil de ler para comparar as variações de cada parâmetro.
## Resultado principal
 
Comparação entre 1D e 2D com a semente 42:
 
| Métrica | Acaso | 1D | 2D | Diferença (2D − 1D) |
|---|---:|---:|---:|---:|
| Acurácia | 0,5140 | 0,5248 | **0,5712** | +0,0464 |
| Acurácia balanceada | 0,5000 | 0,5080 | **0,5659** | +0,0579 |
| AUC | 0,5000 | 0,5108 | **0,5763** | +0,0655 |
| Precisão | 0,4860 | 0,4890 | **0,5532** | +0,0642 |
| Recall | – | 0,3764 | **0,5589** | +0,1825 |
| F1-score | – | 0,3868 | **0,5523** | +0,1655 |

A coluna "Acaso" é o valor de um classificador que não discrimina as classes: a acurácia da classe majoritária (0,514) e a fração de janelas ansiosas como precisão (0,486). Recall e F1-score não têm referência única de acaso.
 
### O protocolo de validação 
 
Acurácia com a semente 42:
 
| Protocolo | 1D | 2D |
|---|---:|---:|
| Janelas aleatórias (há vazamento entre treino e teste) | 0,7283 | 0,7176 |
| Por situação (referência) | 0,5248 | 0,5712 |
| Por participante (5 folds) | 0,4531 | 0,4498 |
| Leave-one-subject-out (LOSO) | 0,4915 | 0,5225 |
 
### Em resumo
 
- A entrada 2D foi melhor que a 1D em todas as métricas, mas o ganho é pequeno e o desempenho absoluto é modesto.
- Com participantes que o modelo não viu no treinamento, os dois ficaram no nível do acaso.
- Sortear janelas soltas infla a acurácia em 15 a 20 pontos percentuais por vazamento. Resultados assim não devem ser comparados diretamente com os de validação por situação ou por participante.
- Os parâmetros da CWT (wavelet-mãe, faixa de frequência, passo) tiveram efeito menor que a variação entre sementes. A normalização e a fase do ensaio pesaram mais, e a recordação foi a fase mais informativa.
## Dados
 
A base **DASPS** (Database for Anxious States based on a Psychological Stimulation) **não está neste repositório**. O notebook baixa os arquivos sozinho a partir da opção `FONTE`:
 
| `FONTE` | Origem |
|---|---|
| `"github"` | Espelho público `Arthitkhotsaenlee/Stress_DASPS`, com commit fixado (usada nos experimentos do CSV) |
| `"kaggle"` | Conjunto `suhitakarmakar07/dasps-dataset`, que exige credenciais do Kaggle |
| `"pasta"` | Pasta local ou no Drive, definida em `PASTA_LOCAL` |
| `"sintetico"` | Base artificial, só para testar o fluxo, sem download |
 
Fonte original da base: <https://ieee-dataport.org/open-access/dasps-database>. 
 
## Como reproduzir
 
1. Abra o notebook no Colab: [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/julia-e2002/tcc/blob/main/tcc_eeg_conformer.ipynb)
2. Use **Ambiente de execução → Alterar tipo → GPU (T4)**.
3. Na célula de configuração, deixe `FONTE = "github"` e `MODO = "completo"`.
4. Execute todas as células. Cada versão (1D e 2D) leva poucos minutos na T4.
Para reproduzir uma linha do CSV, altere na célula de configuração o parâmetro correspondente à coluna indicada e mantenha o restante:
 
| Coluna do CSV | Parâmetro no notebook |
|---|---|
| `rotulagem` | `ROTULAGEM` (`quadrante`, `baghdadi2019`, `hamilton`) |
| `protocolo` | `PROTOCOLO` (`situacao_kfold`, `sujeito_kfold`, `loso`, `janela_aleatoria`) |
| `janela_s`, `passo_s` | `JANELA_S`, `PASSO_S` |
| `fases`, `canais` | `FASES`, `CANAIS` |
| `filtro` | `FILTRAR`, `F_CORTE_BAIXA`, `F_CORTE_ALTA` |
| `normalizacao` | `NORMALIZACAO` |
| `wavelet`, `n_freqs`, `contexto_cwt` | `WAVELET`, `N_FREQS`, `CONTEXTO_CWT` |
| `adaptacao_2d` | `ADAPTACAO_2D` |
| `semente` | `SEMENTE` |
 
 
## Ambiente
 
- Google Colab, GPU NVIDIA T4, Python 3.
- Bibliotecas: PyTorch, NumPy, Pandas, SciPy, scikit-learn, PyWavelets, Matplotlib, h5py e openpyxl. A primeira célula do notebook instala o que faltar.


