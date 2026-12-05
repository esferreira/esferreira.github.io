# Série de Lançamento no LinkedIn (1 Post-Âncora + 3 Posts de Aprofundamento)

Arte visual do Post 1 gerada em:
- HTML editável: `social/post-4-livros-arquitetura.html`
- Imagem HiDPI (2160×2160 px): `social/post-4-livros-arquitetura.png`

---

## POST 1 — Post-Âncora (Os 3 Pilares + Imagem das 4 Capas Lado a Lado)
**Quando publicar:** Dia 1 (abre a série)  
**Anexo no LinkedIn:** `social/post-4-livros-arquitetura.png`

```text
Quatro livros publicados. Mas, na prática, todos eles contam partes da mesma história.

Nos últimos meses, vendo projetos de IA no mundo corporativo, uma coisa ficou cada vez mais clara para mim: o modelo de IA virou commodity. O que separa uma IA que resolve problemas reais de uma IA que "chuta com convicção" é a engenharia que existe ao redor dela.

Por isso, essas 4 publicações que acabam de sair do forno (duas obras inéditas e duas 2ª edições) não foram escritas como ilhas isoladas — elas formam uma única arquitetura em 3 camadas:

1️⃣ A Filosofia e o Problema Organizacional — "Engenharia de Contexto" (1ª Edição)
Por que conectar a IA em dez sistemas diferentes não gera entendimento nenhum se a equipe começa do "menos zero": chamados encerrados só com "resolvido", pastas de arquivos velhos que viram um segundo cérebro com Alzheimer e regras de negócio trancadas dentro de dashboards. Escrito sem exigir código, para gestores, analistas e engenheiros.

2️⃣ O Mapa e a Memória Viva — "Rebellion" (2ª Edição) & "Babadoc" (2ª Edição)
As duas plataformas que nasceram na trincheira para resolver essa base em ambientes reais de dados:
• Rebellion mapeia a linhagem viva de ponta a ponta (do pipeline até a fórmula DAX do Power BI) e combate o "verde falso" — quando o job marca sucesso, mas o dado não chegou.
• Babadoc transforma documentação em ativo vivo (43 facetas, Semantic Views em YAML e auditoria contínua de drift), impedindo que o conhecimento evapore quando alguém muda de área ou sai da empresa.

3️⃣ Os Agentes em Produção — "LangGraph no Mundo Real" (Edição 2026)
Com o terreno arrumado, como construir agentes de verdade fora do notebook? Um guia direto ao ponto para tirar agentes do Jupyter e colocá-los em produção com Python, FastAPI, checkpoints em banco de dados, WhatsApp, portais web — e critério de engenharia para saber quando um simples if/else é melhor (e mais barato) do que um agente.

Nos próximos dias vou compartilhar um post dedicado a cada uma dessas 3 frentes (incluindo o repositório aberto com todo o código testado do livro de LangGraph).

Para quem quiser conhecer a vitrine completa com todas as obras publicadas:
🔗 https://esferreira.github.io/#livros

#EngenhariaDeContexto #EngenhariaDeDados #InteligenciaArtificial #LangGraph #DataOps #GovernancaDeDados #PowerBI #Databricks
```

---

## POST 2 — Aprofundamento: *Engenharia de Contexto*
**Quando publicar:** 3 a 4 dias após o Post 1  
**Público-alvo:** Gestores, líderes, POs, analistas de negócio, professores e profissionais de dados/TI  
**Anexo sugerido:** `assets/books/capa-engenharia-de-contexto.jpg`

```text
Dar acesso a tudo não significa dar entendimento de nada.

Primeiro disseram que o segredo da Inteligência Artificial era escrever prompts perfeitos.
Depois disseram que bastava plugar conectores (MCP) nos bancos, planilhas e sistemas da empresa que a mágica aconteceria sozinha.

Quem trabalha na vida real sabe o que acontece no dia seguinte: a IA conectada a dez sistemas continua perdida — a única diferença é que agora ela erra mais rápido e com muito mais convicção.

Foi para conversar abertamente sobre esse muro invisível que escrevi e publiquei o livro "Engenharia de Contexto: Como ajudar a inteligência artificial a entender antes de responder".

Não escrevi um manual cheio de código. Escrevi um livro para ser lido com um café ao lado — tanto por quem lidera equipes, dá aula ou toca uma operação de negócio quanto por quem trabalha com dados e tecnologia.

Alguns temas que trago para a mesa ao longo dos capítulos:
• O "menos zero" das empresas: como o hábito inocente de fechar chamados escrevendo apenas "resolvido" destrói a memória de um time inteiro;
• Por que pastas cheias de documentos sem validade viram um "segundo cérebro com Alzheimer";
• Como destrancar regras de negócio que ficam presas dentro de caixas-pretas (como painéis de BI) para que a IA pare de inventar números;
• A "arte de esquecer" (aposentar regras vencidas) e o que fazer quando o Comercial e o Financeiro levam dois números certos — e diferentes — para a mesma reunião;
• Dilemas reais: custos, privacidade, o "paradoxo do aprendiz" (como formar novos especialistas se a IA entrega tudo pronto?) e um capítulo inteiro sobre onde eu mesmo posso estar errado.

Se você já sentiu que o gargalo da IA na sua empresa não é o modelo, mas a bagunça do conhecimento ao redor dele, esse livro foi escrito para você.

🔗 Mais detalhes na vitrine: https://esferreira.github.io/#livros

#EngenhariaDeContexto #GestaoDoConhecimento #Lideranca #InteligenciaArtificial #Dados #Negocios
```

---

## POST 3 — Aprofundamento: *Rebellion (2ª Ed.) + Babadoc (2ª Ed.)*
**Quando publicar:** 3 a 4 dias após o Post 2  
**Público-alvo:** Engenheiros de Dados, Arquitetos, Analistas de BI/Analytics, DataOps e Governança  
**Anexo sugerido:** Capas `capa-rebellion-2ed.jpg` e `capa-babadoc-2ed.jpg`

```text
Todo time de dados conhece dois fantasmas que tiram o sono às 7h da manhã:

1. O "verde falso": o pipeline rodou sem erro técnico, o painel de monitoramento está todo verde, mas a tabela Gold recebeu zero linhas novas — e quem descobre é o diretor abrindo o Power BI na reunião das 8h.
2. A documentação que evapora: a regra daquele KPI crítico vivia na cabeça de quem saiu do time no semestre passado (ou enterrada numa medida DAX de 80 linhas que ninguém tem coragem de mexer).

Acabo de publicar a 2ª Edição dos dois livros que documentam a arquitetura que criei para enfrentar exatamente esses dois problemas:

📕 REBELLION — Inteligência, Linhagem e Observabilidade (2ª Edição)
Como parar de descobrir os próprios erros pela boca do cliente — com ou sem IA. Mostra por dentro como mapear a linhagem viva de ponta a ponta (Databricks, Data Factory, Synapse, Airflow, Analysis Services até a medida DAX no Power BI), auditar SLAs reais e entregar evidência pronta para o plantão em segundos.

📙 BABADOC — Documentação Viva para Dados (2ª Edição)
Por que wikis estáticas sempre morrem e como modelar documentação da mesma forma que modelamos dados: roteiros estruturados de 43 facetas, engenharia reversa nativa de modelos de BI, geração de Semantic Views (.yaml) e auditoria contínua de drift entre o que foi documentado e o que está rodando em produção.

Nas 2ª edições, aprofundei justamente o elo entre os dois: quando o mapa vivo (Rebellion) encontra a memória curada do time (Babadoc), a investigação deixa de ser arqueologia braçal de 4 horas e vira decisão técnica em 90 segundos.

🔗 Conheça as obras e o simulador interativo: https://esferreira.github.io/#livros

#EngenhariaDeDados #DataOps #Observabilidade #GovernancaDeDados #PowerBI #Databricks #AnalyticsEngineering
```

---

## POST 4 — Aprofundamento: *LangGraph no Mundo Real* (+ Código Aberto no GitHub)
**Quando publicar:** 3 a 4 dias após o Post 3  
**Público-alvo:** Desenvolvedores Python, Engenheiros de IA, Engenheiros de Software e Arquitetos  
**Anexo sugerido:** `assets/books/capa-langgraph-mundo-real.jpg`

```text
Fazer um agente de IA funcionar num Jupyter Notebook em 15 minutos é fácil.
Fazer esse mesmo agente sobreviver no mundo real — com múltiplos usuários simultâneos, estado salvo em banco, webhook assíncrono no WhatsApp, controle de custo de token e sem alucinar loop infinito — é outra conversa.

É exatamente essa ponte que construo no meu novo livro publicado: "LangGraph no Mundo Real".

Escrevi o guia prático que eu gostaria de ter lido quando comecei a colocar fluxos agênticos em produção:

⚙️ Critério de engenharia antes do hype (Cap. 2): comparação honesta entre LangGraph, LangChain, n8n e um bom e velho if/else em Python — incluindo quando NÃO usar agentes;
🧠 Memória e estado de verdade (Cap. 4): checkpoints persistentes em banco de dados e controle real da janela de contexto;
📲 A última milha de produção (Cap. 5, 7 e 8): arquitetura completa saindo do zero com FastAPI, bancos relacionais, Human-in-the-Loop, portais Web, WhatsApp, Telegram e SMS;
🧪 Código 100% testado e opção gratuita local: todo o código impresso no livro possui suíte automatizada de testes e pode ser rodado 100% local e sem custo com Ollama (qwen2.5), sem obrigar ninguém a gastar com chave de API para estudar.

O repositório oficial com todos os códigos dos capítulos e exercícios resolvidos está aberto (licença MIT):
💻 GitHub: https://github.com/esferreira/langgraph_ebook
📚 Vitrine completa dos livros: https://esferreira.github.io/#livros

Salve o post se estiver estudando arquitetura de agentes em Python!

#LangGraph #Python #EngenhariaDeIA #FastAPI #AgentesDeIA #OpenSource #LLMs #DesenvolvimentoDeSoftware
```
