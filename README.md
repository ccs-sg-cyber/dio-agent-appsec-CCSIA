# 🛡️ DIO Agent: Especialização em AppSec e Red Team

Este repositório documenta a evolução do **DIO Agent**, transformando-o de um mentor generalista em um **Engenheiro de Segurança Sênior (AppSec)** e consultor de **Red Team**. O agente agora é capaz de avaliar riscos, identificar vulnerabilidades e orientar sobre técnicas de evasão de defesas.

## 🎯 A Especialização Escolhida

A especialização escolhida foi a de **Segurança Ofensiva e Defensiva (AppSec e Red Team)**.

**Por que essa escolha?**
No mercado atual, não basta escrever código que funciona; é preciso escrever código seguro. Além disso, a demanda por profissionais que entendem como os atacantes pensam (Red Team) e como se defender (Blue Team) é altíssima. O agente foi treinado para ser cauteloso, exigir contexto antes de dar respostas e avaliar o risco (Impacto x Probabilidade) antes de sugerir uma correção.

## 📂 Arquivos Criados e Alterados

Abaixo está a lista de arquivos que compõem o "cérebro" do agente:

* **`agent/persona.md`**: Adição da persona "Modo AppSec" (cauteloso, focado em contexto e avaliação de risco).
* **`agent/knowledge/security-basics.md`**: Fundamentos de segurança (Vulnerabilidade, Ameaça, Risco, Tríade CIA e boas práticas).
* **`AGENTS.md`**: Atualização da tabela de skills e adição das regras de segurança.
* **`skills/vulnerability-analysis/SKILL.md`**: Análise de código (SQL Injection, etc.) com roteiro de contexto, risco e MITRE ATT&CK.
* **`skills/web-reconnaissance/SKILL.md`**: Orientação para mapeamento de alvos (Nmap, ffuf, fingerprinting).
* **`skills/api-security-testing/SKILL.md`**: Teste de APIs focado em JWT e IDOR.
* **`skills/devsecops-review/SKILL.md`**: Revisão de código pré-deploy (Security Champion / Shift Left).
* **`skills/advanced-pentest/SKILL.md`**: Técnicas de evasão de WAF, EDR e ofuscação de payloads.

## 🧪 Evidências dos Testes

### 1. Teste de Vulnerabilidade (SQL Injection)
Mostrando o agente exigindo contexto antes de analisar.

![Print do agente pedindo contexto](docs/images/evidencia-1-sqli.png)

### 2. Correção e Validação
Mostrando o agente bloqueando o deploy e sugerindo o código seguro (consultas parametrizadas).

![Print do agente bloqueando o deploy](docs/images/evidencia-2-devsecops.png)

![Print da correção sugerida pelo agente](docs/images/evidencia-2-devsecops2.png)

### 3. Teste de API (JWT/IDOR)
Mostrando o agente explicando o ataque de algoritmo `none` no JWT.

![Print do agente explicando JWT](docs/images/evidencia-3-jwt.png)

## ⚙️ Como Rodar o Agente

Para reproduzir este ambiente e testar o agente utilizando o **Antigravity**:

1. Clone este repositório:
   ```bash
   git clone [https://github.com/ccs-sg-cyber/dio-agent-appsec-CCSIA.git](https://github.com/ccs-sg-cyber/dio-agent-appsec-CCSIA.git)
   ```
Abra a pasta raiz do projeto (dio-agent-appsec-CCSIA) diretamente no Antigravity (é essencial abrir a raiz para que o harness carregue automaticamente o AGENTS.md e a pasta skills/).


Inicie uma nova sessão com o agente no Antigravity e envie um código vulnerável para testar a skill de DevSecOps:

Python
# Exemplo de teste:
"Olhe esse código que eu acabei de escrever para produção... query = 'SELECT * FROM usuarios WHERE nome = \'' + nome + '\''"
🚀 Melhorias Futuras (Roadmap)
Este agente foi construído para ser modular. As próximas evoluções incluem:

Integração com RAG (Retrieval-Augmented Generation): Conectar o agente ao meu cofre do Obsidian (Red Team Core) para que ele possa consultar as minhas próprias notas de laboratório antes de responder.

DevSecOps Ativo: Integrar o agente em uma esteira de CI/CD (GitHub Actions) para bloquear Pull Requests automaticamente se encontrar vulnerabilidades no código.

✍️ Autor: [CCS_CYBER]

📌 Projeto desenvolvido para o desafio final do Bootcamp de Cibersegurança da DIO.

## 📚 Referências

* **Repositório Base:** [DIO Agent - Digital Innovation One](https://github.com/digitalinnovationone/dio-agent)
* **OWASP Top 10 & API Security Top 10:** Referência para análise de SQL Injection, quebra de autenticação (JWT) e controle de acesso (IDOR).
* **MITRE ATT&CK®:** Matriz utilizada para mapeamento de táticas, técnicas e procedimentos (TTPs) de adversários.
* **CWE (Common Weakness Enumeration):** Classificação padrão de fraquezas de software aplicada nas revisões de código.
