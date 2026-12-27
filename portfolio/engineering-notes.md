[← Voltar ao perfil](../README.md) · [Portfólio](README.md)

# Notas de engenharia

Princípios técnicos que orientam meu trabalho e critérios para decidir entre abordagens. São diretrizes, não promessas de que todas se aplicam indistintamente a todos os projetos.

## 1. Integridade antes da velocidade

Quando um fluxo altera registros de negócio, o problema não termina no HTTP 200. Defino a identidade estável da operação, o que deve acontecer quando ela é repetida e como rastrear mudanças posteriores. Distingo falhas transitórias, inconsistências e operações que precisam de revisão humana.

## 2. Arquitetura evolutiva

Começar com fronteiras claras é mais útil que introduzir complexidade antecipada. Prefiro contratos explícitos, separação entre domínio e integração e escolhas justificadas de persistência. Serviços, filas e caches entram quando há um motivo de escala, resiliência ou acoplamento.

## 3. Automação com controle

Automatizar não significa ignorar exceções. Validação de entrada, regras de negócio, auditoria, testes e caminhos seguros de reprocessamento fazem parte do fluxo. Para tarefas com modelos de IA, respostas probabilísticas precisam de validação determinística quando afetam dados operacionais.

## 4. Segurança e privacidade como requisitos

Evito colocar segredos em código ou expor informação além do que o usuário precisa. Trato permissões, escopo de integração e segregação de ambientes durante o desenho da solução, não como uma correção posterior.

## 5. Entrega verificável

Um fluxo crítico precisa de cenário reproduzível, testes de sucesso e falha, observabilidade proporcional ao risco e uma forma de recuperar uma execução problemática. Homologação e produção são contextos distintos: mudanças devem ser testadas e validadas antes de impactar o usuário final.

## 6. Produto e experiência

A solução técnica precisa resolver o problema real. Interfaces devem reduzir esforço cognitivo, apresentar o próximo passo com clareza e esconder complexidade que não pertence ao usuário. O design evolui junto da arquitetura, não como uma camada decorativa aplicada no final.

---

[← Voltar ao perfil](../README.md)
