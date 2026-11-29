# 📰 Comparador de Cobertura Jornalística — G1 × BBC Brasil

**Projeto Prático — Processamento de Linguagem Natural [2026.Q3]**
Prof. Alexandre Donizeti Alves — UFABC

**Equipe 17**
- Luan Gibin Fernandes Pereira — 11202230995
- Gabriel de Oliveira Dalpian — 11202230264
- Carolina F. Riccomi Alves — 11201921825
- Débora Barbosa do Nascimento — 11202021848

---

## Sobre o projeto

O notebook lê, no momento da execução, as notícias publicadas pelo **G1** e pela **BBC Brasil** (via RSS) e usa **LangChain** + **Gemini** para:

1. **classificar** cada notícia por editoria (política, economia, esporte...);
2. **extrair as entidades** citadas (pessoas, lugares e organizações);
3. **encontrar o mesmo fato** publicado pelos dois veículos (similaridade de textos);
4. **gerar um briefing do dia** (sumarização);
5. por meio de um **agente**, **comparar o enfoque e o tom** com que cada veículo cobriu o mesmo fato.

Como os dados vêm direto do RSS, **cada execução analisa as notícias do dia**.

## Tecnologias

| Item | Escolha |
|---|---|
| Framework | [LangChain](https://python.langchain.com/) (`langchain`, `langchain-google-genai`) |
| LLM | `gemini-3.8-flash` ([documentação](https://aistudio.google.com/docs/models/gemini-3.8-flash)) |
| Embeddings | `gemini-embedding-001` |
| Fonte dos dados | RSS do [G1](https://g1.globo.com/rss/g1/) e da [BBC Brasil](https://feeds.bbci.co.uk/portuguese/rss.xml), lidos com [feedparser](https://feedparser.readthedocs.io/) 6.0.14 (sem chave de API) |
| Outras bibliotecas | pandas, NLTK, scikit-learn, WordCloud, matplotlib, Pydantic |

## Técnicas de PLN e onde foram vistas na disciplina

| Etapa do notebook | Técnica | Recursos do LangChain | Aula de referência |
|---|---|---|---|
| 2 | Coleta e limpeza (regex) | — | Aulas 02 e 03 |
| 4 | Tokenização, stopwords, nuvem de palavras | — | Aula 05 |
| 5 | **Classificação de Textos** (editoria) | `ChatPromptTemplate`, `with_structured_output` (Pydantic + `Literal`), `batch` | Aula 15 (NB 29) |
| 6 | **Reconhecimento de Entidades Nomeadas** | `with_structured_output` (Pydantic) | Aula 14 (NB 27) |
| 7 | **Similaridade de Textos**: TF-IDF × embeddings × LLM | `GoogleGenerativeAIEmbeddings`, saída estruturada | Aulas 07 e 15 (NB 10, 31, 32) |
| 8 | **Sumarização de Textos** (estratégia Stuff) | cadeia LCEL, `with_structured_output` | Aula 14 (NB 28) |
| 9 | **Agente** comparador de enfoque + análise de tom | `@tool`, `create_agent`, `ToolStrategy`, busca semântica com embeddings | Aulas 16 e 17 (NB 33–36) |
| 10 | Aplicações: clipping por editoria e perguntas livres sobre as notícias (RAG) | cadeia LCEL, embeddings | Aula 17 (NB 36, 38) |

## Fluxo

```
RSS G1 + RSS BBC ──► feedparser ──► limpeza (regex) ──► DataFrame
                                                          │
          ┌───────────────────────┬───────────────────────┼──────────────────────┐
          ▼                       ▼                       ▼                      ▼
  Classificação (editoria)   NER (entidades)   Similaridade (mesmo fato)   Sumarização
          └───────────────────────┴──────────┬────────────┴──────────────────────┘
                                             ▼
                              Agente (tools) ──► comparação de enfoque e tom
```

## Como executar

1. Abra o notebook `PLN_PROJETO_PRÁTICO_EQUIPE_17.ipynb` no **Google Colab**.
2. Crie uma chave da API do Gemini no [Google AI Studio](https://aistudio.google.com/apikey).
3. No Colab, abra **Secrets** (ícone de chave na barra lateral), adicione `GEMINI_API_KEY` com a sua chave e libere o acesso para o notebook.
4. Execute **Ambiente de execução → Executar tudo**.

Ao executar, o Colab pede permissão para acessar o **Google Drive**: o notebook guarda nele a pasta `PLN_Equipe17`.

### Limite da API gratuita e cache

A camada gratuita do `gemini-3.8-flash` permite só **5 requisições por minuto e 20 por dia**. Por isso o notebook:
- divide as notícias em **2 grupos por técnica**, com saída estruturada em lista (um resultado por notícia). A análise completa usa **cerca de 10 a 13 chamadas** em uma única execução, em vez de cerca de 250, e um contador mostra o total no final;
- limita o ritmo a 4 chamadas por minuto com o `InMemoryRateLimiter` do LangChain;
- salva **as notícias e todas as respostas do LLM no Google Drive** (`MyDrive/PLN_Equipe17/`).

Se a cota do dia acabar no meio (por exemplo, por execuções anteriores no mesmo dia), as células mostram um aviso. Ao executar de novo, o que já foi feito vem do cache e só o restante é enviado ao Gemini. Para analisar as notícias do momento em vez das salvas, mude `USAR_CORPUS_SALVO = False` no passo 4. A cota diária é renovada à meia-noite do horário do Pacífico, que corresponde a **5h no horário de Brasília**.

No fim, o notebook gera no Drive `resultados_noticias.csv` (notícias com editoria, entidades e fato) e `briefing_do_dia.md`.

Para rodar fora do Colab: `pip install -r requirements.txt` e troque a leitura da chave (`userdata.get`) por uma variável de ambiente.

## Limitações

- O RSS traz só título e resumo, então a comparação de enfoque se baseia nesse trecho.
- G1 (mais nacional e regional) e BBC Brasil (mais internacional) têm perfis diferentes, então em alguns dias há poucos fatos em comum.
- Os limiares de similaridade foram definidos olhando os dados.
- A camada gratuita do Gemini limita as requisições por minuto.
