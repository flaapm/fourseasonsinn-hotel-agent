## Arquitetura e Fluxo de Requisições (Under the Hood)

[Entrada do Usuário] ──▶ [Microsoft Foundry (Endpoint API)] ──▶ [Agente Meg (GPT-5.1)] ──▶ [Resposta JSON]

O código de integração em Python (`/src/agent.py`) conecta uma aplicação cliente ao agente **Meg (`FourSeasonsInn`)** hospedado no Microsoft Foundry através dos seguintes componentes:

1. **Autenticação Segura:** Utiliza `DefaultAzureCredential` (Microsoft Entra ID) para autenticar a sessão no Azure sem expor chaves de API ou credenciais diretamente no código-fonte.
2. **Endpoint da API:** Conecta-se ao ponto de extremidade do projeto (`AIProjectClient`) para instanciar o agente pelo seu identificador exclusivo.
3. **Ciclo Percepção–Raciocínio–Ação:**
   * **Entrada (Percepção):** Uma thread de conversa (`threads.create`) é iniciada e a mensagem do hóspede é enviada em formato JSON via `messages.create`.
   * **Processamento (Raciocínio):** O método `runs.create_and_process` aciona o modelo subjacente para interpretar a intenção do usuário e consultar as diretrizes de hospitalidade configuradas.
   * **Saída (Ação):** Após a conclusão da execução, `messages.list` recupera a resposta estruturada e a exibe ao usuário.

---

## Documentação de API e Configuração

### Endpoint Principal
* **Project Endpoint:** `https://<seu-recurso>.services.ai.azure.com/api/projects/<seu-projeto>` *(ponto de acesso REST/SDK onde os serviços do agente ficam disponíveis)*.

### Exemplo de Requisição e Resposta (JSON)

**Requisição enviada ao agente:**
* `role`: `"user"`
* `content`: `"Qual o horário do Check-in no Pullman São Paulo Guarulhos Airport?"`

**Resposta retornada pelo agente:**
* `role`: `"assistant"`
* `agent`: `"FourSeasonsInn (Meg)"`
* `content`: `"Sobre o Pullman São Paulo Guarulhos Airport: Check-in a partir das 15h00 e Check-out até às 12h00."`

### Guia de Parâmetros de Configuração
* **Modelo Base (`gpt-5.1`):** Motor de linguagem responsável por compreender o contexto da conversa e formular respostas naturais e precisas.
* **Temperature:** Controla o nível de criatividade versus previsibilidade das respostas. Valores mais baixos (próximos de `0.2` a `0.5`) mantêm o agente objetivo e fiel às regras do hotel, evitando invenções.
* **Top-p:** Define a diversidade de vocabulário considerada pelo modelo ao gerar cada frase, equilibrando fluidez e precisão técnica.

---

## Como Configurar e Executar Localmente

1. **Pré-requisitos:** Python 3.10 ou superior instalado e uma conta ativa no Azure com acesso ao projeto no Microsoft Foundry.
2. **Instalar as dependências do SDK do Azure:** `pip install azure-ai-projects azure-identity`
3. **Autenticar no ambiente local:** `az login`
4. **Executar o script do agente:** `python src/agent.py`

---

## Screenshots do Agente em Ação

![Assistente Meg do FourSeasonsInn respondendo sobre a política de pets do hotel, porte permitido e taxas](docs/demo-pets.png)

![Assistente Meg do FourSeasonsInn informando os horários oficiais de check-in e check-out](docs/demo-checkin.png)

---

## Reflexão e Lições Aprendidas

* **O que funcionou bem:** A estruturação das respostas da Meg em tópicos claros (com negrito para horários, valores e limites) facilitou a leitura rápida para o hóspede, além da capacidade de solicitar dados complementares (como datas e horário do voo) para personalizar o atendimento.
* **Desafios enfrentados e soluções:** Durante os testes no Playground, notou-se que a assistente repetia sua saudação inicial (*"Olá, o meu nome é Meg... Qual é o seu nome?"*) a cada nova interação dentro da mesma conversa. Além disso, a transição entre diferentes interfaces do portal exigiu atenção para localizar o protocolo de respostas e o código SDK.
* **Melhorias futuras:** Refinar as instruções de sistema (*System Prompt*) para que a apresentação ocorra apenas na primeira mensagem da *thread*, garantindo um fluxo de diálogo ainda mais natural, e integrar uma base de conhecimento dinâmica (RAG) conectada ao sistema de reservas em tempo real.

---

## Contribuição e Licença

Contribuições são bem-vindas por meio de *issues* ou *pull requests* para melhorias nos fluxos de atendimento e testes de casos de borda.  
Este projeto é distribuído sob a licença **MIT**.
