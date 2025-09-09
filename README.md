# 🎯 Análise de Sentimentos com Azure AI (Language Studio)

Repositório criado como parte do desafio do bootcamp da [DIO](https://www.dio.me/).  
O objetivo foi explorar o **Azure AI Language Studio** e o **Speech Studio** para realizar análises de fala e linguagem natural, documentando o processo de aprendizado.

---

## 📌 Objetivos de Aprendizagem

- Aplicar conceitos de **Processamento de Linguagem Natural (NLP)** e **IA no Azure**.  
- Explorar os recursos de **Speech Studio** (voz → texto) e **Language Studio** (texto → insights).  
- Realizar **análise de sentimentos** em textos e áudios.  
- Documentar a experiência e compartilhar no GitHub.

---

## 🛠️ Ferramentas Utilizadas

- [Azure AI Language Studio](https://language.cognitive.azure.com/)
- [Azure Speech Studio](https://speech.microsoft.com/)
- GitHub para versionamento e documentação

---

## 🚀 Passo a Passo da Prática

1. **Speech Studio**
   - Testei a conversão de fala em texto (STT - Speech to Text).
   - Configurei idioma (pt-BR) e enviei um áudio (`Aula 1.mp3`).
   - Apenas o **primeiro minuto** foi transcrito na versão gratuita.
   - Exemplo de resultado:  

   ![Exemplo de transcrição](images/transcricao-em-tempo-real.png)

2. **Language Studio**
   - Carreguei textos para análise de sentimentos.
   - Exemplo com o próprio enunciado do desafio:  

   ![Texto enviado para análise](images/language-studio_input.png)

   - Resultado da análise:  

   ![Resultado da análise de sentimentos](images/language-studio_output.png)

---

## 📊 Exemplos de Resultados

| Entrada analisada | Serviço | Resultado | Confiança / Observações |
|-------------------|---------|-----------|--------------------------|
| **Áudio (Aula 1.mp3)** | Speech Studio (Conversão fala → texto) | Transcrição parcial: <br>“Boa noite. É ao longo dos próximos 8 encontros...” | Reconhecimento em **pt-BR**, com boa acurácia. Limite de 1 min na versão gratuita. |
| **Texto (trecho do desafio do bootcamp)** | Language Studio (Análise de sentimentos) | Documento classificado como **Positivo** | **75% positivo**, 25% neutro, 0% negativo. |
| **Outros exemplos textuais** | Language Studio | Variaram entre neutro e negativo dependendo do contexto | Mostra a importância de frases bem definidas para resultados consistentes. |

---

## 💡 Insights e Aprendizados

- A análise de sentimentos do Azure é **bem intuitiva** e funciona em português.  
- A transcrição de fala (STT) foi precisa mesmo com áudio longo, mas limitada no tempo.  
- A integração **fala → texto → sentimentos** abre espaço para aplicações em **chatbots** e **call centers**.  
- Documentar o processo ajudou a consolidar os conceitos de **IA aplicada a linguagem natural**.

---

## 📂 Estrutura do Repositório

```
azure-ai-sentiment-analysis/
│
├── README.md
├── anotacoes.md
├── insights.md
└── /images
├── speech_transcricao.png
├── language_texto.png
└── language_sentimento.png
```
