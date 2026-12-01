# Do Texto à Decisão: Análise de Sentimentos e Temas nas Avaliações da Americanas

Projeto de Processamento de Linguagem Natural (PLN) com avaliações reais de clientes da Americanas: auditoria da base, classificação de sentimento e descoberta de temas, terminando em recomendações exploratórias para o negócio.

## Visualizações principais

<p align="center">
  <img src="images/matriz_confusao_linearsvc.png" width="45%" alt="Matriz de confusão do LinearSVC">
  <img src="images/distribuicao_classes.png" width="50%" alt="Distribuição das classes de sentimento">
</p>

*À esquerda, a matriz de confusão do LinearSVC no teste: a maior parte dos erros está na classe neutra, confundida com positiva. À direita, o desbalanceamento das classes e o baseline de 60,7%.*

## Contexto e objetivo

A base **B2W-Reviews01** reúne 132.373 avaliações de produtos publicadas na Americanas.com entre janeiro e maio de 2018. O objetivo foi responder: *é possível classificar automaticamente o sentimento das avaliações e identificar os assuntos que mais aparecem, de forma confiável?*

O ponto central do projeto não foi apenas obter uma acurácia alta, e sim **auditar os dados antes de acreditar nos números**: textos repetidos, títulos que "vazam" o rótulo e classes desbalanceadas.

## Estrutura

```
notebooks/
├── 01_auditoria.ipynb     # qualidade da base, rótulo e baseline
├── 02_sentimento.ipynb    # pré-processamento, TF-IDF, Word2Vec e classificadores
└── 03_temas.ipynb         # temas com NMF, sentimento × categoria e recomendações
requirements.txt
```

## Metodologia

**01 — Auditoria**
- Amostra estratificada de **30.000 avaliações** (semente 42), lida em blocos direto do repositório oficial.
- Verificação de textos repetidos, valores faltantes, distribuição das notas e discordância entre nota e "recomendaria a um amigo".
- Definição do rótulo: **1–2 estrelas = negativo, 3 = neutro, 4–5 = positivo**.
- Baseline da classe majoritária: **60,7%**.

**02 — Sentimento**
- Pré-processamento tratado como decisão de projeto, com medida antes/depois de cada etapa (URLs, caixa alta, vogais esticadas, acentos, stopwords).
- Divisão treino/teste com **StratifiedGroupKFold**, usando o texto como grupo, para que avaliações idênticas não apareçam nos dois lados (evita vazamento).
- Representações: **TF-IDF** e **Word2Vec** treinado apenas no treino.
- Classificadores: Regressão Logística e LinearSVC.
- Teste de vazamento: texto × título × título + texto.
- Métrica principal: **Macro-F1**, acompanhada do recall por classe.

**03 — Temas**
- **NMF sobre TF-IDF** em recortes por polaridade (negativo × positivo, com k = 4 e k = 6) e pelas 7 categorias mais frequentes.
- Leitura de avaliações reais representativas para nomear os temas e marcação de **temas-artefato** (ruído), que não entram nas recomendações.
- Cruzamento tema × sentimento × categoria e recomendações para as áreas da empresa.

## Resultados

Resultados **registrados na execução original dos notebooks** (conjunto de teste com 5.841 avaliações):

| Modelo | Acurácia | Macro-F1 | Recall neutro |
|---|---:|---:|---:|
| TF-IDF + Regressão Logística | 83,80% | 0,6828 | 19,55% |
| **TF-IDF + LinearSVC** | 83,38% | **0,6905** | 23,91% |
| Word2Vec + Regressão Logística | 81,61% | 0,6265 | 10,13% |



- O **LinearSVC** foi escolhido para a análise de erros por ter o melhor Macro-F1.
- Todos os modelos superam o baseline de 60,7%, mas a **classe neutra** é a mais difícil: 3 estrelas não significa neutralidade para o cliente (na base, 88,5% das avaliações de 3 estrelas recomendam o produto).
- Usar **título + texto** elevou a acurácia para 86,39%, mas isso foi tratado como possível vazamento, e não como melhoria legítima, porque os títulos são muito concentrados em uma classe.

> A reprodução dos resultados em um ambiente limpo ainda está em andamento. Quando concluída, esta seção indicará os valores reproduzidos.

## Limitações

- Os dados são de **janeiro a maio de 2018** e não representam a operação atual da Americanas.
- Somente quem avaliou aparece na base; não há preço, resposta da loja ou devolução.
- As classes são desbalanceadas e a classe neutra tem baixo recall.
- Os temas do NMF dependem do pré-processamento e do número de tópicos escolhido.
- As recomendações são exploratórias: a base é observacional e não permite conclusões causais.

## Como executar

```bash
git clone https://github.com/mgabrieladumont/analise-sentimentos-americanas.git
cd analise-sentimentos-americanas
python -m venv .venv
.venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook
```

Execute os notebooks na ordem 01 → 02 → 03. A base é baixada automaticamente do repositório oficial (versão fixada por commit), por isso **não está incluída** aqui.

## Base de dados e licença

- Fonte: [B2W-Reviews01 — americanas-tech](https://github.com/americanas-tech/b2w-reviews01)
- Referência: REAL, L.; OSHIRO, M.; MAFRA, A. *B2W-Reviews01: an open product reviews corpus*. STIL — Symposium in Information and Human Language Technology, 2019.
- Licença da base: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Uso não comercial, com atribuição.

## Autoria

Trabalho em grupo da disciplina *Projeto Integrado: Redes Sociais e Marketing* (CDIA, 4º período, PUC-SP, 2026.2).

- **Maria Gabriela Dumont** — desenvolvimento técnico dos três notebooks: auditoria, classificação de sentimento, descoberta de temas e integração.
- **Giovanna Freitas e Beatriz Inoue** — integrantes do grupo.

## Aprendizados

Treinar um classificador leva poucas linhas; saber se o número vale alguma coisa é o resto do trabalho. O projeto reforçou a importância de auditar a base, evitar vazamento entre treino e teste, escolher métricas adequadas a classes desbalanceadas e comunicar limitações junto com os resultados.

---

**Projeto acadêmico — Bacharelado em Ciência de Dados e Inteligência Artificial | PUC-SP**  
Autora do repositório: [Maria Gabriela Dumont](https://www.linkedin.com/in/maria-gabriela-ferreira-santos-dumont)
