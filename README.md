# 🛡️ DIO Agent — Mentor de Cibersegurança

> Evolução do **DIO Agent** especializado como mentor de Cibersegurança Defensiva, conduzindo análises de vulnerabilidades com investigação de contexto, avaliação padronizada de risco e orientação prática passo a passo.

Este projeto adapta o repositório base do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) utilizando o **Hermes Agent** como harness no terminal do VS Code. Nenhum modelo foi treinado: o comportamento do agente foi especializado por meio de arquivos estruturados em Markdown (`persona.md`, `knowledge/`, `skills/` e `AGENTS.md`).

---

## 🎯 Especialização do Agente e Por Que Ela Foi Criada

Em vez de entregar respostas prontas ou comandos sem verificar o ambiente, o agente atua como um **mentor de AppSec e Segurança Defensiva**:

- **Coleta de contexto antes de agir:** pergunta qual sistema, tecnologia, ambiente (estudo ou produção) e nível de exposição estão envolvidos antes de sugerir comandos ou correções.
- **Didática orientada à defesa:** explica o conceito da vulnerabilidade, o princípio da tríade **CIA** (Confidencialidade, Integridade e Disponibilidade) afetado, o mapeamento no **MITRE ATT&CK** e como um profissional investiga o cenário.
- **Foco exclusivo em laboratório controlado:** orienta boas práticas defensivas e o uso de ambientes autorizados de estudo.

---

## 📂 Arquivos Criados e Alterados

| Arquivo / Pasta | Tipo | Descrição da alteração |
|-----------------|------|------------------------|
| [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | Criado | Roteiro da skill de análise de vulnerabilidades, regras defensivas e formato obrigatório de avaliação de risco. |
| [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) | Criado | Documentação explicativa da skill para leitura humana, incluindo objetivo, fluxo e melhoria implementada. |
| [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Criado | Base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade CIA e boas práticas de proteção. |
| [`agent/persona.md`](agent/persona.md) | Alterado | Adicionada postura de mentor em cibersegurança defensiva, priorizando contexto, clareza e pensamento crítico. |
| [`AGENTS.md`](AGENTS.md) | Alterado | Registrada a skill `vulnerability-analysis` na tabela de skills do agente. |
| [`agent/app.py`](agent/app.py) | Criado / Corrigido | Código Python de laboratório testado inicialmente com falha de SQL Injection e posteriormente corrigido com consulta parametrizada. |
| `images/` | Criado | Evidências visuais dos arquivos da skill, da análise/correção do `app.py` e do teste com servidor Ubuntu exposto. |

---

## ⭐ Melhoria Implementada: Padronização do Formato de Avaliação

Dentro de **Ideias para Evoluir**, foi implementada na skill `vulnerability-analysis` a **padronização obrigatória do bloco de avaliação de risco** em toda análise:

- **Cenário / Alvo**
- **Falha / Técnica (MITRE ATT&CK)**
- **Impacto** (Baixo, Médio, Alto ou Crítico + justificativa na tríade CIA)
- **Probabilidade** (Baixa, Média ou Alta + justificativa de exposição)
- **Severidade** (Baixa, Médio, Alto ou Crítico)
- **Próximo Passo / Contexto Necessário**

**Por que essa melhoria ajuda:** permite comparar diferentes vulnerabilidades ou cenários (como falha de SQL Injection em código de aplicação vs. exposição de serviços em um servidor Linux) com os mesmos critérios objetivos, evitando respostas soltas ou inconsistentes.

---

## 🚀 Como Rodar o Agente no Harness (Hermes)

1. **Instale o Hermes Agent** conforme a documentação oficial: https://hermes-agent.nousresearch.com/docs
2. **Clone este repositório** e abra a pasta raiz no terminal (onde fica o `AGENTS.md`):
   ```bash
   git clone [https://github.com/JovanioOliveira/dio-agent-cybersecurity.git](https://github.com/JovanioOliveira/dio-agent-cybersecurity.git)

1. Inicie o agente dentro da pasta do projeto:

hermes

Sempre rode o hermes na pasta raiz do projeto para que ele encontre AGENTS.md, agent/persona.md, agent/knowledge/security-basics.md e skills/vulnerability-analysis/SKILL.md.

🧩 Skills Disponíveis

|----------------------|---------------------------------------------------|--------------------------------------------------|
|    Skill             |      Para que serve                               |       Experimente pedir                          |
|----------------------|---------------------------------------------------|--------------------------------------------------|
|Analise de            |  Conduz análise defendiva de falhas e riscos      |   "Tenho um servidor Ubuntu de laboratório       |
|Vulberabilidade       |  com formato padronizado de Impacto, Probabili    |   exposto na internet, como devo analisar os     |
|                      |  dade e Severidade                                |   riscos"                                        |
|----------------------|---------------------------------------------------|--------------------------------------------------|
|Plano de Estudo       |  Organiza o que estudar, em que ordem e em        |   "Quero concluir esse Bootcamp em 2 meses, me   |
|                      |  quanto tempo                                     |   ajuda?"                                        |
|----------------------|---------------------------------------------------|--------------------------------------------------|
|Destravar Desafio     |  Conduz até a solução de um desafio sem dar       |   "Travei nesse desafio, me ajuda?"              |
|                      |  a resposta pronta                                |                                                  |
|----------------------|---------------------------------------------------|--------------------------------------------------|
|Explicar Conceitos    |  Explica conceito de forma simples, com analo     |   "Não entendi o que é uma API."                 |
|                      |  gia e exemplos                                   |                                                  |
|----------------------|---------------------------------------------------|--------------------------------------------------|
|Pesquisa na Web       |  Responde dúvidas atuais com fontes citadas       |   "Qual a versão estável do NODE hoje?"          |
|----------------------|---------------------------------------------------|--------------------------------------------------|
|Revisão de Portifólio |  Dá feedback sobre o seu portifólio e GitHub      | "O que falta no meu GitHub para uma vaga junior?"| 
|----------------------|---------------------------------------------------|--------------------------------------------------|
|Caminho AI Builder    |  Ajuda a escolher o próximo passo na carreira     |   "Qual formação AI Builder combina comigo?"     |
|                      |  AI Builder                                       |                                                  |
|----------------------|---------------------------------------------------|--------------------------------------------------|

📸 Evidências dos Testes

1. Estrutura e Formato Padrão na SKILL.md
Registro da skill vulnerability-analysis com o formato padrão de avaliação de risco:

2. Documentação da Skill e Melhoria Implementada (README.md)
Registro da melhoria de padronização com Impacto, Probabilidade e Severidade na documentação da skill:

3. Análise AppSec e Correção de SQL Injection (agent/app.py)
Identificação da falha (CWE-89 / MITRE ATT&CK), avaliação de risco e correção com consulta parametrizada:

4. Cenário de Infraestrutura: Servidor Ubuntu Exposto
Análise de risco no formato padronizado, orientações defensivas iniciais e perguntas de contexto antes de alterar o ambiente:

```

dio-agent-cybersecurity/
├── README.md                              Documentação principal do projeto
├── AGENTS.md                              Definição e registro das skills do agente
├── CLAUDE.md                              Atalho para o Claude Code
├── agent/
│   ├── app.py                             Código de laboratório testado e corrigido (SQL Injection)
│   ├── persona.md                         Personalidade e postura de mentor em cibersegurança
│   └── knowledge/
│       ├── dio-platform.md                Conhecimento sobre a plataforma DIO
│       ├── learning-experiences.md        Experiências de aprendizado na DIO
│       └── security-basics.md             Fundamentos de segurança, risco e tríade CIA
├── skills/
│   ├── vulnerability-analysis/
│   │   ├── SKILL.md                       Roteiro e formato padronizado de avaliação
│   │   └── README.md                      Documentação da skill
│   └── ...                                Demais skills do DIO Agent
├── docs/
│   ├── glossary.md                        Glossário de termos
│   └── youcom-mcp.md                      Configuração opcional de busca
└── images/                                Capturas de tela das evidências

```