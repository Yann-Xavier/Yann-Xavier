<div align="center">

# Yann Xavier

**Liderança técnica · Integrações confiáveis · Automação · IA aplicada a operações**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yann-xavier/)

</div>

## Sobre mim

Sou Supervisor de Integrações API, com trajetória em liderança de operações, Customer Success e suporte técnico. Meu trabalho conecta desenvolvimento de pessoas, prioridades operacionais e decisões técnicas.

Uso Python, JavaScript, SQL e APIs para explorar problemas de integração, automação e confiabilidade. Em IA, estudo arquitetura de agentes, avaliação de respostas, limites de atuação e uso seguro de ferramentas.

Este perfil reúne projetos pessoais e independentes, construídos com dados sintéticos e escopo reproduzível.

## Projetos em destaque

O receptor gravou o pedido, mas a resposta se perdeu. O que acontece se o emissor tentar de novo? Comece pelo Delivery Lab para acompanhar o fluxo completo.

| Projeto | Experimento | Limite da demonstração |
| --- | --- | --- |
| [Delivery Lab](https://github.com/Yann-Xavier/delivery-lab) | Um proxy descarta a resposta HTTP. O receptor reconhece a nova tentativa pelo ID e pelo conteúdo. Se o mesmo ID chegar com outro conteúdo, o receptor devolve 409 e preserva o original. | Um worker, sem autenticação ou limite de tentativas. |
| [Webhook Lab](https://github.com/Yann-Xavier/webhook-lab) | Quatro entregas simultâneas do mesmo evento resultam em uma gravação no SQLite. | O ID vale para o banco inteiro. A primeira mensagem prevalece. |
| [Outbox Lab](https://github.com/Yann-Xavier/Outbox-Lab) | O supervisor acompanha o tempo desde a última tentativa com resultado gravado. Se o envio trava após o receptor abrir o chamado, o evento fica em revisão. | Um envio lento também pode exceder o prazo. Encerrar o worker não desfaz a operação remota. |

Os três laboratórios usam Python e SQLite em ambiente local. O GitHub Actions executa os testes de cada projeto. Os [testes de supervisão da v1.6](https://github.com/Yann-Xavier/Outbox-Lab/blob/v1.6/test_supervisor.py) incluem uma consulta de estado antes, durante e após a interrupção, distinguindo a trava ocupada das pendências disponíveis para revisão e conferindo quais eventos o worker envia na retomada. A [v1.5](https://github.com/Yann-Xavier/Outbox-Lab/blob/v1.5/test_supervisor.py) permanece disponível como referência histórica.

## Como desenvolvo

- Começo por um cenário de falha e um resultado observável.
- Defino critérios de aceitação antes de ampliar a implementação.
- Uso testes para proteger regras, concorrência e regressões relevantes.
- Documento como executar, o que esperar e o que a demonstração não cobre.
- Prefiro projetos pequenos, completos e reproduzíveis.

## Conhecimentos e ferramentas

- **Integrações e automação:** APIs REST, webhooks, Python, FastAPI, JavaScript, SQL, SQLite e GitHub Actions.
- **IA aplicada:** arquitetura de agentes, engenharia de prompts, avaliação, guardrails e defesa contra prompt injection.
- **Operações e dados:** indicadores, dashboards, análise de causa raiz e melhoria contínua.
- **Liderança:** desenvolvimento de pessoas, Customer Success, suporte técnico e gestão de prioridades.

## Contato

No LinkedIn, compartilho experimentos e aprendizados sobre liderança técnica, integrações, automação e IA aplicada.

[LinkedIn](https://www.linkedin.com/in/yann-xavier/)
