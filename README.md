SINASC São Leopoldo (2014–2024) — ETL, Análises e ML sobre Baixo Peso ao Nascer (BPN)

Objetivos
Calcular KPIs de BPN e de qualidade do pré-natal.
Identificar fatores associados ao BPN (regressão logística).
Construir um modelo preditivo (ML) para estratificar risco de BPN.
Publicar dashboards e documentação com foco em gestão.

Principais resultados
BPN global (2014–2024): 9,77%
Idade média materna: 27,5 anos
PN adequado (início ≤3º mês & ≥6 consultas): 69,36% 
BPN por tipo de parto: Cesáreo 11,07% vs Vaginal 7,94%
Completude média (variáveis-chave): ~99%/ano.

Regressão logística:
Mais consultas, parto vaginal e sexo masculino reduzem chance de BPN.
Machine Learning (classificação BPN 0/1):
Modelos testados: Logistic Regression (balanced) e Random Forest.
Melhor modelo: RF — ROC AUC (CV 5-fold): 0,873 ± 0,012.

Requisitos
Python ≥ 3.10
Bibliotecas (mínimos):
pandas>=2.2, numpy>=1.26, pyarrow>=15, scipy, statsmodels,
scikit-learn, matplotlib, joblib, requests, zipfile (stdlib), jupyter
Power BI Desktop (opcional, para abrir .pbix)

KPIs
BPN% = (nascidos com PESO < 2.500 g / total de NV) × 100
Início oportuno: MESPRENAT ≤ 3
Pré-natal adequado: MESPRENAT ≤ 3 e CONSPRENAT ≥ 6
Qualidade de dados: completude média e %NA por variável/ano

Recomendações
Priorizar pré-natal oportuno (≤3º mês) e ≥6 consultas.
Foco em prematuridade (IG <37s), principal driver do BPN.
Monitorar partos cesáreos (BPN mais alto) e revisar indicações clínicas.
Manter qualidade de dados.

Ética e limitações
Dados secundários administrativos; ausência de variáveis clínicas.
Modelo preditivo é apoio à decisão, não substitui julgamento clínico.
Revisar limiares de probabilidade conforme capacidade de intervenção local.
