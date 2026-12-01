# GoNginx Observer

**Projeto — Disciplina de Linguagens de Programação (UnB)**

| Integrante | Matrícula |
|---|---|
| Adriano Lopes de Sousa | 170097960 |
| Breno Temóteo de Queiroz Guimarães Elias | 261012228 |
| Daniel José de Assumpção Palmar | 211068379 |
| Davi Lopes Brito | 242023425 |
| Wagner de Sousa da Silva | 242039882 |

> **Atribuições e autoavaliação do grupo:** [CONTRIBUICOES.md](CONTRIBUICOES.md).

---

Painel para observar acessos, erros e alertas de quatro sites
executados em portas separadas com NGINX Open Source.

## Demonstração rápida

1. Inicie os serviços: `docker compose up --build`
2. Abra o Observer: http://localhost:8080
3. Acesse um dos quatro sites: http://localhost:8081 a http://localhost:8084
4. Clique em **Gerar testes deste site** em qualquer página
5. Observe o resultado por 30 segundos no modo leigo ou avançado do Observer

O modo leigo usa palavras simples como “acessos” e “páginas com problema”.
O modo avançado mostra status HTTP, IPs, filas, goroutines e detalhes técnicos.

## Links principais

| Recurso | Endereço | Finalidade |
|---|---|---|
| Observer | http://localhost:8080 | Dashboard, busca, filtros e API |
| Site 1 | http://localhost:8081 | Página principal e endpoints básicos |
| Site 2 | http://localhost:8082 | Página independente com `/api`, `/slow` e `/error` |
| Site 3 | http://localhost:8083 | Página independente com `/api`, `/slow` e `/error` |
| Site 4 | http://localhost:8084 | Página independente com `/api`, `/slow` e `/error` |

**Documentação completa:** consulte a seção
[Documentação](#documentação) para acessar arquitetura, comparação de linguagens,
roteiro do vídeo, roadmap, licenças e contribuições.

Serviço **independente, escrito em Go**, que estende a observabilidade do
**NGINX Open Source**: lê os access logs estruturados (JSON Lines), processa os
eventos em um pipeline concorrente de goroutines e channels, calcula métricas
HTTP em tempo real, detecta anomalias simples e expõe tudo por uma API REST e
um dashboard web.

## Problema

O NGINX Open Source registra cada requisição em log, mas não oferece um painel
de métricas em tempo real, rankings ou alertas — recursos presentes na edição
comercial NGINX Plus. Este projeto implementa uma **camada própria** de
observabilidade usando apenas o que o NGINX Open Source já produz, **sem
modificar o código do NGINX** e sem usar nada do NGINX Plus. O Observer roda
ao lado do NGINX como um *sidecar*.

## Arquitetura
