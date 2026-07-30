# Copiloto Flyers

Guia prático e repositório de engenharia de prompts focado em apoiar micro e pequenos empreendedores na criação de materiais visuais naturais e profissionais.

## Contexto e Objetivos

* **Contexto:** O projeto explora o uso de inteligência artificial generativa, focando na integração do ecossistema Google Workspace com os modelos de imagem Nano Banana. A dor principal abordada é a dificuldade de pequenos empreendedores em gerar artes visuais que não pareçam artificiais ou genéricas para os seus clientes.
* **Objetivos:** 
    * Desmistificar a engenharia de prompts para usuários sem conhecimento técnico.
    * Fornecer estruturas baseadas no framework: Persona, Tarefa, Contexto e Formato.
    * Otimizar os fluxos de trabalho na criação de divulgações visuais.

## Curadoria de Fontes

O Caderno Temático no NotebookLM foi alimentado com 39 fontes, 3 inicias e mais 32 em deep research, detalhando estratégias de prompting. Abaixo estão as referências iniciais essenciais utilizadas neste projeto:

1. [The ultimate Nano Banana prompting guide] - https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana
2. [Prompting Guide 101] - https://services.google.com/fh/files/misc/workspace_with_gemini_prompting_guide.pdf
3. [Técnicas de Engenharia de
Prompt] - https://www.canva.com/design/DAGYbpmAiQA/NH0YSZ6tAbdBjNgKJsnFIw/edit

## Engenharia de Prompts e "Cicatrizes"

Esta seção documenta o troubleshooting e as variações de prompts testadas para evitar o aspecto de "imagem gerada por IA".

* **Teste 1 - Abordagem inicial (Cicatriz):**
    * *Prompt testado:* "Crie uma imagem de um bolo para divulgar minha confeitaria no Instagram."
    * *Resultado obtido:* A IA gerou uma imagem com iluminação plástica, cores saturadas demais e uma estética visivelmente artificial.
* **Teste 2 - Refinamento com Framework (Sucesso):**
    * *Prompt testado:* "[Persona] Você é um fotógrafo profissional de alimentos gastronômicos. [Tarefa] Crie uma fotografia realista de um bolo de chocolate artesanal recém-assado. [Contexto] A imagem será usada para atrair clientes locais, deve passar a sensação de comida caseira. Iluminação natural de fim de tarde vindo de uma janela lateral. [Formato] Proporção 4:5, estilo fotografia DSLR."
    * *Resultado obtido:* Geração de uma imagem com iluminação natural, texturas reais e pronta para uso comercial imediato.

## Miniguia de Estudo

### 1. Resumos Estruturados
* **Integração Workspace:** O uso do Gemini no Workspace permite estruturar o texto base das divulgações e campanhas com agilidade.
* **Modelos Nano Banana:** Ideais para a criação visual devido às suas capacidades de raciocínio profundo e edição precisa, permitindo refinar detalhes sem comprometer o realismo.
* **Framework de Prompting Base:** O uso contínuo da estrutura `Persona + Tarefa + Contexto + Formato` é o método mais eficaz para reduzir alucinações e alinhar a entrega da IA à necessidade do empreendedor.

### 2. Glossário
* **Engenharia de Prompt:** O processo de desenhar e estruturar instruções claras para obter o melhor resultado possível de uma IA generativa.
* **Raciocínio Profundo (Deep Reasoning):** A capacidade do modelo de inferir o contexto por trás da solicitação (ex: entender que "comida caseira" exige texturas menos polidas e iluminação específica).
* **Edição Precisa:** Ferramental do modelo que permite alterar apenas partes específicas da imagem gerada.
* **Alucinação:** Quando a IA insere elementos incorretos, distorcidos ou textos incompreensíveis na imagem.

### 3. Prompts Reutilizáveis

**Para Geração de Imagens de Produto (Copie e Cole):**
> "Atue como um fotógrafo profissional de produtos. Crie uma fotografia hiper-realista de [NOME E DETALHES DO PRODUTO] ambientado em [LOCAL, ex: uma mesa de madeira rústica]. A iluminação deve ser [TIPO DE LUZ, ex: natural, suave], transmitindo uma sensação [EMOÇÃO/CLIMA, ex: acolhedora]. Não inclua textos na imagem. Proporção [PROPORÇÃO, ex: 16:9 ou 1:1]."

**Para Criação de Legendas Promocionais (Copie e Cole):**
> "Atue como um copywriter focado em negócios locais. [Contexto: Insira detalhes sobre o produto gerado acima]. Crie uma legenda para o Instagram com um tom de voz próximo, natural e não corporativo. A legenda deve ter até 3 parágrafos curtos e terminar com uma chamada para ação convidando o cliente para [AÇÃO, ex: clicar no link da bio ou enviar uma mensagem]."
