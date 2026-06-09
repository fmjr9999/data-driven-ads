# Data-Driven Ads 🎯
### Usando IA para prever o lucro antes de investir

> **Disciplina:** Inteligência Artificial — SENAC  
> **Aluno:** Fábio Malaguêta  
> **2º Processo Avaliativo — 2026.1**

---

## 📌 Sobre o Projeto

Modelo de Machine Learning (XGBoost) que atribui um **score de probabilidade de conversão (0–100%)** a cada lead **antes** que o orçamento total da campanha seja investido, permitindo decisões de alocação de budget baseadas em dados.

---

## 📁 Estrutura do Repositório

```
data-driven-ads/
├── Data_Driven_Ads.ipynb  # Notebook principal (rodar no Google Colab)
├── requirements.txt       # Dependências (caso rode localmente)
└── README.md
```

---

## ▶️ Como Executar

### Opção 1 — Google Colab (recomendado)

1. Acesse o repositório e clique em `Data_Driven_Ads.ipynb`
2. Clique no botão **"Open in Colab"**
3. No Colab: **Runtime → Run all**
4. O dataset é baixado automaticamente — nenhuma configuração necessária

### Opção 2 — Localmente

```bash
git clone https://github.com/SEU_USUARIO/data-driven-ads.git
cd data-driven-ads
pip install -r requirements.txt
jupyter notebook Data_Driven_Ads.ipynb
```

---

## 📊 O que o notebook faz

| Etapa | Descrição |
|---|---|
| 1. Coleta | Download automático do dataset (9.240 leads reais) |
| 2. Pré-processamento | Limpeza, encoding e tratamento de nulos |
| 3. Treinamento | XGBoost com validação cruzada (5-fold) |
| 4. Métricas | Acurácia, ROC-AUC, F1-Score, Curva ROC, Matriz de Confusão |
| 5. Scoring | Score 0–100% por lead com recomendação de alocação de budget |
| 6. Demo interativa | Altere parâmetros de um lead e veja o score em tempo real |

---

## 📈 Resultados

| Métrica | Resultado |
|---|---|
| Acurácia | **93,9%** |
| ROC-AUC | **97,9%** |
| F1-Score | **92,1%** |
| CV AUC (5-fold) | **98,1%** |

---

## 🧠 Tecnologias

`Python` · `XGBoost` · `scikit-learn` · `pandas` · `numpy` · `matplotlib`

---

## ⚠️ LGPD e Ética

O dataset utilizado é **público e anonimizado** (fonte: GitHub). Nenhum dado pessoal identificável foi coletado ou utilizado no projeto.
