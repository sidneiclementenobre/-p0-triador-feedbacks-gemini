# Relatório de Execução — Projeto P0 (Triador de Feedbacks com IA)

**Autor:** Sidnei Clemente Nobre  
**Projeto:** Triador de Feedbacks com Google Gemini  

## 1. Problema e Objetivo
Pequenos negócios (como restaurantes e lojas locais) recebem diversas avaliações textuais de clientes diariamente e precisam identificar rapidamente problemas operacionais sem ler tudo manualmente. A aplicação classifica o sentimento predominante (`Positivo`, `Neutro` ou `Negativo`), extrai os pontos críticos em tópicos e gera um resumo executivo de uma única frase.

## 2. Evolução Incremental
* **`p0-basico`:** Implementação do núcleo funcional em Python utilizando o SDK `google-genai` para envio de prompt e retorno textual simples.
* **`p0-intermediario`:** Introdução de segurança de credenciais via *Secrets* do Google Colab, validação de entradas vazias, tratamento estruturado de exceções (`try/except` com `APIError`) e definição de saída estruturada em JSON via `Pydantic` (`FeedbackAnalise`).
* **`p0-avancado`:** Consolidação da documentação (`README.md` e `RELATORIO_EXECUCAO.md`), bateria de testes reproduzíveis (cenários positivo, neutro, negativo e falha de entrada) e publicação do vídeo de demonstração.

## 3. Evidências de Testes Realizados
1. **Cenário Normal (Feedback Misto/Negativo):** Entrada elogiando o sabor da comida, mas relatando atraso de 1h na entrega e batata fria. O modelo classificou corretamente como `Negativo` e listou os pontos críticos.
2. **Cenário Normal (Feedback Positivo):** Entrada elogiando atendimento e rapidez. Classificado como `Positivo`.
3. **Cenário de Falha (Entrada Vazia):** Envio de string vazia (`""`) interceptado pela validação antes da chamada à API, exibindo mensagem amigável sem quebrar a aplicação.

## 4. Decisões Técnicas e Reflexão
* **Segurança:** A `GEMINI_API_KEY` foi armazenada exclusivamente no gerenciador de segredos (*Secrets*) do Google Colab, evitando exposição no código-fonte.
* **Saída Estruturada:** O uso de `response_schema` com `Pydantic` garantiu respostas determinísticas e fáceis de integrar em sistemas reais.
* **Limitação Conhecida:** A versão atual processa um feedback por execução via notebook, sem leitura em lote de arquivos CSV/planilhas ou interface web dedicada.
* **Uso de IA no Desenvolvimento:** A IA foi utilizada como apoio para estruturar a arquitetura incremental, ajustar a compatibilidade das versões da API do Gemini e refinar o tratamento de exceções.
