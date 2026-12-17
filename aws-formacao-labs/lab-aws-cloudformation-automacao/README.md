# Automatizando Infraestrutura Orientada a Eventos com AWS CloudFormation

Este projeto faz parte dos laboratórios práticos de Cloud Computing na AWS (DIO) e demonstra como **automatizar o provisionamento de uma arquitetura integrada de mensageria** utilizando **Infraestrutura como Código (IaC)** com o **AWS CloudFormation**.

## 🎯 Objetivos do Laboratório

- Automatizar a criação de múltiplos recursos interdependentes na AWS a partir de um único template JSON.
- Aplicar parâmetros customizáveis (`Parameters`), políticas de segurança (`QueuePolicy`) e saídas dinâmicas (`Outputs`).
- Garantir a ordem correta de criação e exclusão dos recursos por meio de referências (`Ref`, `Fn::GetAtt`) e dependências explícitas (`DependsOn`).

## 🏗️ Arquitetura Provisionada (`template-automacao-sns-sqs.json`)

A pilha **`desafio-automacao-cloudformation`** provisiona automaticamente quatro recursos integrados:

1. **Tópico Amazon SNS (`TopicoNotificacoes`):** Canal de publicação de eventos (`AWS::SNS::Topic`).
2. **Fila Amazon SQS (`FilaProcessamento`):** Fila de destino para armazenamento e processamento das mensagens (`AWS::SQS::Queue`), com tempo de retenção configurável via parâmetro.
3. **Política de Acesso (`PoliticaFilaSQS`):** Permissão (`AWS::SQS::QueuePolicy`) que autoriza exclusivamente o tópico SNS criado a enviar mensagens (`sqs:SendMessage`) para a fila SQS, usando condição por `aws:SourceArn`.
4. **Assinatura (`AssinaturaSNSParaSQS`):** Conecta o tópico SNS à fila SQS (`AWS::SNS::Subscription`), utilizando `DependsOn` para assegurar que a permissão já esteja ativa antes da inscrição.

## 📁 Estrutura do Repositório

```text
lab-aws-cloudformation-automacao/
├── README.md
├── template-automacao-sns-sqs.json
└── images/
    ├── 01-stack-complete.png
    ├── 02-recursos-criados.png
    └── 03-saidas-outputs.png
```

## 🚀 Passo a Passo Executado

1. **Preparação do Template:** Criação do arquivo `template-automacao-sns-sqs.json` com parâmetros, recursos interligados e saídas.
2. **Deploy da Stack:** No console do **AWS CloudFormation**, selecionei _Criar pilha > Com novos recursos (padrão)_, enviei o template JSON e defini o nome da pilha como `desafio-automacao-cloudformation`.
3. **Acompanhamento de Eventos:** Monitorei na aba **Eventos** o provisionamento automático na ordem de dependência até o status `CREATE_COMPLETE`.
4. **Validação:** Conferi os quatro recursos na aba **Recursos** e os ARNs/URL gerados na aba **Saídas**.
5. **Limpeza do Ambiente:** Excluí a pilha (`Excluir pilha`) ao concluir os testes para remover todos os recursos automaticamente e manter a conta limpa.

## 📸 Evidências da Prática

_(Salve suas capturas de tela na pasta `/images` com os nomes abaixo)_

- **Visão Geral da Pilha (`CREATE_COMPLETE`):** `![Criação da Stack](images/01-stack-complete.png)`
- **Recursos Provisionados (SNS, SQS, Policy e Subscription):** `![Recursos](images/02-recursos-criados.png)`
- **Saídas Geradas (`Outputs`):** `![Saídas](images/03-saidas-outputs.png)`

## 💡 Principais Aprendizados

- O AWS CloudFormation gerencia automaticamente o grafo de dependências entre serviços, evitando erros de configuração manual.
- O uso de `DependsOn` e políticas baseadas em `SourceArn` garante que a comunicação entre SNS e SQS siga o princípio do menor privilégio desde o momento do deploy.
- Excluir a Stack remove toda a infraestrutura de forma limpa e rápida, evitando recursos órfãos na conta AWS.

## 🔗 Referências

- [Documentação Oficial - Automatizando com AWS CloudFormation](https://amazon.com)
