# Roteiro da apresentação presencial — GoNginx Observer

**Formato:** apresentação com slides editáveis e demonstração executada ao vivo.  
**Duração sugerida:** 12–13 minutos, incluindo aproximadamente 2 minutos de demonstração.  
**Material:** `GoNginx_Observer_Apresentacao.pptx` e os diagramas da pasta `goninx_assets/`.

## Narrativa central

A apresentação deve contar uma história única:

1. **Problema:** o NGINX Open Source gera logs, mas não oferece a experiência de painel operacional que o projeto quer demonstrar. A experiência avançada de monitoramento e dashboard está associada ao NGINX Plus, a edição comercial.
2. **Proposta:** criar uma camada própria, independente e simples, que lê os logs existentes sem modificar o NGINX nem depender do NGINX Plus.
3. **Tecnologias:** identifique a stack de linguagem, servidor, containers, interface, formatos e ferramentas de qualidade.
4. **Escolha técnica:** Go combina concorrência simples, processamento paralelo, binário pequeno e implantação enxuta para esse serviço contínuo.
5. **Arquitetura:** explicar o caminho do evento e por que o pipeline usa filas limitadas e backpressure.
6. **Evidência:** mostrar métricas e alertas no dashboard, por meio de uma demonstração local ao vivo.
7. **Maturidade:** apresentar testes, garantias, limitações e próximos passos.

A ordem é intencional: comece pelo problema do usuário e só depois aprofunde linguagem e arquitetura. Isso ajuda quem não conhece Go ou NGINX a entender por que o projeto existe.

---

## 1. Abertura — slides 1 e 2

**Tempo:** 0:00–1:25

### Slide 1 — GoNginx Observer

**Fala sugerida:**

> “Este é o GoNginx Observer, um projeto de observabilidade para NGINX Open Source. A ideia é transformar os registros de acesso do servidor em métricas, alertas e um painel que seja útil tanto para quem está começando quanto para uma equipe técnica.”

Apresente o nome e o objetivo. Não comece mostrando código.

### Slide 2 — Problema a ser resolvido

**Fala sugerida:**

> “O NGINX Open Source recebe as requisições e registra o que aconteceu em arquivos de log. Isso é uma boa fonte de dados, mas não entrega, por si só, a visão operacional que queremos: acompanhar erros e acessos em tempo real, descobrir os endpoints mais usados, ver IPs ativos e perceber comportamentos fora do normal. O NGINX Plus, que é a edição comercial, inclui recursos avançados de monitoramento e dashboard. Nosso objetivo foi criar uma camada independente para o NGINX Open Source.”

**Ponto importante de precisão:** não diga que o NGINX Open Source “não tem nenhuma forma de monitoramento”. Ele fornece logs e informações básicas de status. O problema abordado é a ausência da experiência integrada de painel, rankings e alertas que o projeto implementa.

---

## 2. Solução, tecnologias e escolha de Go — slides 3 a 7

**Tempo:** 1:25–4:50

### Slide 3 — Proposta

**Fala sugerida:**

> “O Observer roda ao lado do NGINX como um sidecar. Ele lê o arquivo JSON Lines em modo somente leitura, valida e agrega os eventos, avalia regras simples de alerta e disponibiliza tudo em uma API REST e em um dashboard. Na demonstração, temos quatro sites em portas diferentes.”

Destaque que o projeto não altera o código do NGINX e não utiliza componentes do NGINX Plus.

### Slide 4 — Tecnologias utilizadas

**Fala sugerida:**

> “A stack reúne Go 1.25.14 no Observer e no gerador de tráfego; NGINX Open Source 1.28-alpine para servir os sites e gerar os logs; Docker e Docker Compose v2 para executar os serviços; e um dashboard em HTML, CSS e JavaScript, servido pelo próprio binário Go. A comunicação usa HTTP e API REST; os logs são JSON Lines e as respostas da API são JSON. Também usamos as ferramentas nativas de teste, race detector e fuzzing do Go. Python 3.13 aparece somente no benchmark comparativo.”

**Como apresentar:** percorra os quatro grupos do slide (runtime, infraestrutura, interface/comunicação e testes). Não é necessário explicar cada ferramenta; o objetivo é deixar explícita a stack utilizada.

### Slide 5 — Por que Go?

**Fala sugerida:**

> “A aplicação fica em execução contínua e precisa ler dados o tempo todo. A etapa de parsing é a parte mais pesada em CPU, então faz sentido paralelizar os parsers. Go oferece goroutines leves e channels para organizar a passagem de eventos. Além disso, gera um binário nativo e a biblioteca padrão já cobre HTTP, JSON, testes e ferramentas de concorrência. O go.mod deste projeto não tem dependências externas.”

Conecte cada característica a uma necessidade do projeto. Evite explicar goroutines ou channels em profundidade neste momento; a arquitetura mostrará isso mais adiante.

### Slide 6 — Benchmark

**Fala sugerida:**

> “Para não ficar apenas na preferência pela linguagem, comparamos uma tarefa concreta: ler um milhão de linhas JSONL, validar os dados e agregar métricas. Na mediana de cinco rodadas, Go com quatro goroutines chegou a aproximadamente 1,45 milhão de eventos por segundo. Python sequencial ficou perto de 148 mil. Isso representa 9,8 vezes mais vazão nesta tarefa e neste ambiente.”

Em seguida, apresente a ressalva:

> “Esse resultado não significa que Go seja sempre 9,8 vezes mais rápido. O teste mede apenas parsing e agregação de logs. A variante paralela de Go também usou mais memória que Python: 14,1 MiB contra 11,8 MiB. O ganho tem trade-offs.”

**Evite:** comparar esse número com aplicações que usam NumPy, Node.js ou Java. Node.js e Java não foram medidos no benchmark deste projeto.

### Slide 7 — Comparação com outras linguagens

**Fala sugerida:**

> “Python seria uma ótima escolha para prototipagem e análise offline. Node.js atende muito bem I/O assíncrono. Java tem ferramentas maduras e pode alcançar excelente desempenho em serviços de longa duração. Para este caso específico, Go reuniu concorrência direta, paralelismo no mesmo processo, baixo footprint e implantação simples.”

Não leia todos os cartões. Use um exemplo rápido por linguagem e retorne ao motivo principal da escolha.

---

## 3. Arquitetura e funcionamento — slides 8 a 11

**Tempo:** 4:50–8:05

### Slide 8 — Visão geral da arquitetura

**Fala sugerida:**

> “O NGINX recebe as requisições e acrescenta linhas ao arquivo access.jsonl. Esse arquivo fica em um volume compartilhado. O Observer monta o volume somente para leitura, processa as linhas e disponibiliza as métricas pela API e pelo dashboard. Assim, o NGINX continua servindo as páginas sem depender do Observer para responder a cada requisição.”

Aponte o caminho do lado esquerdo para o direito: clientes → NGINX → arquivo → Observer → API/dashboard.

### Slide 9 — Pipeline concorrente e backpressure

**Fala sugerida:**

> “Dentro do Observer, o Tailer lê linhas completas. Um pool de quatro parsers valida o JSON em paralelo. Depois, uma única goroutine agregadora atualiza o Store. Os channels têm capacidade limitada. Se o processamento ficar mais lento, as filas enchem e o Tailer aguarda em vez de descartar eventos. As linhas continuam no arquivo, que funciona como buffer durável, e o NGINX não é desacelerado pelo Observer.”

Se perguntarem por que há um único agregador, explique que isso mantém um único escritor do Store e reduz contenção, simplificando a contagem correta.

### Slide 10 — Métricas e alertas

**Fala sugerida:**

> “O sistema mantém métricas acumuladas desde a inicialização e uma janela móvel dos últimos 60 segundos. Os alertas são heurísticos: um IP com mais de 300 requisições em 60 segundos ou uma proporção de respostas 5xx acima de 20%, desde que existam pelo menos 50 amostras. Eles servem como indicadores para investigação, não como bloqueios automáticos.”

Explique que crawlers, proxies, testes de carga e deploys podem gerar falsos positivos.

### Slide 11 — Dois níveis de leitura

**Fala sugerida:**

> “O modo leigo troca termos técnicos por expressões simples, como ‘acessos’, ‘páginas com problema’ e ‘tempo de espera’. O modo avançado mostra status HTTP, endpoints, IPs, alertas, goroutines e filas. Os filtros permitem isolar uma porta ou um período.”

Não navegue pela interface inteira antes da demonstração. Mostre apenas a diferença de propósito entre os dois modos.

---

## 4. Demonstração ao vivo — slide 12

**Tempo:** 7:35–9:50 (aproximadamente 2 minutos e 15 segundos)

**Não incluir vídeo gravado.** A demonstração será feita no ambiente local durante a apresentação.

### Preparação antes de começar

No terminal, deixe o diretório do projeto aberto e execute:

```bash
docker compose up -d --build
```

Confirme que o Observer responde:

```bash
curl -f http://localhost:8080/healthz
```

Deixe duas abas preparadas:

- Site de demonstração: `http://localhost:8082`
- Observer: `http://localhost:8080`

Também é útil deixar o navegador com zoom suficiente para que os indicadores e filtros sejam legíveis.

### Sequência principal

1. Abra `http://localhost:8082` e mostre rapidamente que a página oferece caminhos como `/api`, `/slow`, `/missing` e `/error`.
2. Clique uma vez em **Gerar testes deste site**. Explique que o navegador fará tráfego misto por até 30 segundos.
3. Volte para `http://localhost:8080` e mostre o modo leigo: acessos, erros e gráfico atualizando.
4. Selecione a porta **8082** no filtro para isolar o teste.
5. Alterne para o modo avançado e aponte a distribuição de status, endpoints, filas e alertas.
6. Feche a demonstração com a ideia principal: uma ação no site gera eventos no log e esses eventos aparecem no Observer.

**Não espere necessariamente um alerta** no teste misto. O objetivo principal desse botão é produzir respostas normais, lentas, inexistentes e de erro para tornar o fluxo visível.

### Se quiser demonstrar um alerta específico

Use o gerador de carga em um terminal, caso a demonstração principal tenha tempo e o ambiente esteja estável:

```bash
docker compose run --rm loadgen -scenario spike -n 400
```

Esse cenário concentra requisições em um IP e pode acionar a regra A. Alternativamente, o cenário `errors` gera uma proporção alta de respostas 500 e pode acionar a regra B:

```bash
docker compose run --rm loadgen -scenario errors -n 1500
```

### Plano de contingência

Se o dashboard não atualizar como esperado, não fique repetindo cliques sem explicar. Mostre a evidência no log bruto:

```bash
docker compose exec nginx tail -n 5 /var/log/observer/access.jsonl
```

E, em seguida, a API:

```bash
curl -s http://localhost:8080/api/v1/metrics
```

Isso permite demonstrar que o NGINX está registrando eventos e que o Observer expõe métricas em JSON, mesmo se houver algum problema visual no navegador.

---

## 5. Qualidade, limites e fechamento — slides 13 a 15

**Tempo:** 10:20–12:20

### Slide 13 — Qualidade e segurança

**Fala sugerida:**

> “A qualidade do projeto não está só na interface. Há testes unitários e de integração, race detector, fuzzing do parser, verificação de contagem exatamente uma vez e teste de desligamento gracioso. O container do Observer roda como usuário não-root, com filesystem somente leitura, log montado em read-only e limite de 64 MiB.”

Não é necessário executar os testes durante a apresentação; basta apontar as evidências e explicar por que importam.

### Slide 14 — Limitações e evolução

**Fala sugerida:**

> “O escopo atual é deliberadamente simples: as métricas ficam em memória e reiniciar o Observer zera o estado; há uma única instância; os alertas são heurísticos; e o acesso não tem autenticação, por isso as portas ficam restritas a localhost. Como evolução, podemos exportar métricas para Prometheus, persistir séries em uma TSDB e executar o Observer como sidecar em Kubernetes.”

Reconhecer limites de forma objetiva demonstra domínio do projeto.

### Slide 15 — Fechamento

**Fala sugerida:**

> “O GoNginx Observer transforma os logs que o NGINX Open Source já produz em visibilidade operacional. Go foi uma escolha adequada porque o serviço é contínuo, concorrente e precisa ser leve para implantação. O resultado atende tanto quem precisa entender rapidamente a saúde do site quanto quem precisa investigar detalhes técnicos. Obrigado — podemos seguir para as perguntas.”

---

## Sugestões para apresentar melhor

### 1. Controle o foco

- Não leia os slides. Use-os como mapa visual e desenvolva uma ideia por vez.
- Dê prioridade ao problema, à proposta e à demonstração. São as partes que tornam o projeto relevante para quem não conhece o código.
- Nos slides de comparação, não tente ensinar quatro linguagens. Explique somente por que cada uma poderia ser adequada e por que Go foi o encaixe escolhido.
- Na arquitetura, siga sempre a direção do evento. Evite alternar entre diretórios do código e detalhes da infraestrutura sem necessidade.

### 2. Faça a demonstração parecer uma prova

- Mostre primeiro o site, depois gere tráfego e só então volte ao Observer.
- Use o filtro de porta 8082 para tornar a relação entre ação e resultado inequívoca.
- Mostre uma métrica, um erro HTTP e um detalhe do modo avançado. Não é necessário percorrer todos os gráficos.
- Se houver pouco tempo, não rode o loadgen no terminal; o botão da página já conta a história principal.

### 3. Diferencie evidência de expectativa

- Diga “neste benchmark” ao apresentar os números de desempenho.
- Informe que Node.js e Java não foram medidos.
- Ao falar dos alertas, use “sinaliza” ou “indica”, não “detecta ataques” nem “bloqueia usuários”.
- Ao falar de confiabilidade, explique o backpressure e também reconheça que métricas em memória são perdidas quando o processo reinicia.

### 4. Prepare o ambiente

- Suba os containers antes da apresentação e deixe as abas abertas.
- Confirme que `localhost:8080` e `localhost:8082` respondem.
- Aumente a fonte do terminal e o zoom do navegador.
- Feche notificações e abas que não serão usadas.
- Tenha o comando de consulta à API pronto como plano B.

### 5. Se o tempo total for menor

Para uma apresentação de aproximadamente 8 minutos, mantenha os slides 1–6, 8–12, 13 e 15. Resuma o slide 7 em uma frase, explique backpressure em 20 segundos e apresente as limitações do slide 14 verbalmente no fechamento. Preserve a demonstração ao vivo; ela é a evidência mais concreta do funcionamento do sistema.

---

## Perguntas que podem surgir

**Por que ler o arquivo de log em vez de criar um módulo para o NGINX?**  
Porque o arquivo é produzido pelo NGINX Open Source, é durável e permite manter o Observer independente, sem modificar o servidor nem introduzir dependências específicas. O `stub_status` fornece contadores de conexão, mas não substitui o conjunto de métricas e rankings que o projeto agrega.

**O Observer pode desacelerar o NGINX?**  
O NGINX escreve no arquivo e o Observer lê esse arquivo separadamente. Quando o pipeline fica sobrecarregado, o Observer pausa a leitura; o NGINX continua escrevendo no log.

**Os dados continuam disponíveis depois de reiniciar?**  
As métricas e alertas do Observer são mantidos em memória e reiniciar o processo zera esse estado. O arquivo de log pertence ao NGINX e tem retenção separada; por padrão, o Observer começa a acompanhar eventos novos.

**Por que um único agregador?**  
Para manter um único escritor do Store, reduzir contenção e simplificar a garantia de contagem correta dos eventos.

**O sistema identifica ataques ou bloqueia IPs?**  
Não. Os alertas são heurísticos e não realizam ações automáticas. Eles destacam padrões que merecem investigação.

**O que falta para usar em produção?**  
Persistência, autenticação e autorização, TLS, agregação distribuída, integração de alertas e observabilidade de longo prazo são evoluções necessárias conforme o ambiente.
