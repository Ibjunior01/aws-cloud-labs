# Implementando sua Primeira Stack com AWS CloudFormation

Este projeto faz parte dos laboratórios práticos de Cloud Computing na AWS (DIO) e tem como objetivo aplicar conceitos de **Infraestrutura como Código (IaC)** utilizando o **AWS CloudFormation**.

## 🎯 Objetivos do Laboratório
- Compreender o provisionamento automatizado de recursos na AWS por meio de templates declarativos em JSON.
- Criar, acompanhar eventos, validar saídas e excluir uma **Stack (Pilha)** no console do AWS CloudFormation.
- Documentar o processo técnico de forma clara e estruturada no GitHub.

## 🛠️ Arquitetura e Estrutura do Template (`template.json`)
A pilha **`desafio-cloudformation`** foi executada na região **`us-east-1`** com a seguinte estrutura declarativa:

- **Parameters (`PrefixoBucket`):** Define o prefixo customizável para o nome do bucket (padrão: `dio-cloudformation-lab`).
- **Resources (`MeuPrimeiroBucketS3`):** Provisiona um recurso do tipo `AWS::S3::Bucket` com:
  - Nome único gerado dinamicamente via `Fn::Sub` (`${PrefixoBucket}-${AWS::AccountId}-${AWS::Region}`).
  - Bloqueio total de acesso público ativado (`PublicAccessBlockConfiguration`).
  - Tag de identificação (`Projeto: DIO-CloudFormation-Lab`).
- **Outputs:** Retorna automaticamente o nome (`NomeDoBucket`) e o ARN (`ArnDoBucket`) do recurso criado.

## 📁 Estrutura do Repositório
```text
lab-aws-cloudformation/
├── README.md
├── template.json
└── images/
    ├── 01-stack-create.png
    └── 02-resources.png
```

## 🚀 Passo a Passo Executado
1. **Preparação do Template:** Criação do arquivo `template.json` definindo parâmetros, recursos e saídas do bucket S3.
2. **Criação da Stack:** No console do AWS CloudFormation, acessei *Criar pilha > Com novos recursos (padrão)* e fiz o upload do `template.json`.
3. **Configuração e Provisionamento:** Nomeei a pilha como `desafio-cloudformation`, revisei os parâmetros e iniciei a criação.
4. **Validação:** Acompanhei o status até `CREATE_COMPLETE`, conferindo os detalhes nas abas **Informações da pilha**, **Recursos** e **Saídas**.
5. **Limpeza do Ambiente:** Excluí a pilha (`Excluir pilha`) ao final dos testes para remover os recursos provisionados e evitar custos.

## 📸 Evidências da Prática
*(Salve suas capturas de tela na pasta `/images` com os nomes abaixo)*

- **Visão Geral da Pilha (`CREATE_COMPLETE`):** `![Criação da Stack](images/01-stack-create.png)`
- **Recursos e Saídas Provisionados:** `![Recursos](images/02-resources.png)`

## 💡 Principais Aprendizados
- O AWS CloudFormation permite versionar a infraestrutura em arquivos JSON/YAML, garantindo padronização e repetibilidade.
- O uso de funções intrínsecas como `Fn::Sub`, `Ref` e `Fn::GetAtt` evita conflitos de nomes globais (como no S3) e facilita a obtenção de dados dos recursos criados.
- Excluir a pilha remove automaticamente todos os recursos associados de forma limpa e segura.

## 🔗 Referências
- [Documentação Oficial do AWS CloudFormation](https://amazon.com)
