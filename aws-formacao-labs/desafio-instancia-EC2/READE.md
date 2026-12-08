# Arquitetura da Aplicação na AWS

Este documento descreve a arquitetura em nuvem utilizada para o processamento, armazenamento de arquivos e gestão de dados da aplicação na **Amazon Web Services (AWS)**.

![Diagrama da Arquitetura AWS](./image/desafio-ELB-EC2-EBS-backup.drawio.png)

## Visão Geral do Fluxo

1. **Entrada e Distribuição de Tráfego:** O usuário envia requisições e arquivos por meio do navegador ou aplicativo, que são recebidos pelo **Elastic Load Balancer (ELB)**. O balanceador distribui a carga de forma segura para a camada de computação.
2. **Processamento:** A instância **Amazon EC2** recebe a requisição, processa os arquivos enviados utilizando seus volumes locais **EBS** (`D:` e `E:`) como área de trabalho/sistema e gerencia as regras de negócio.
3. **Persistência de Arquivos e Dados:**
   - Os arquivos finais são enviados pela EC2 para o **Amazon S3**, garantindo alta durabilidade e escalabilidade.
   - Os metadados dos arquivos e registros transacionais da aplicação são gravados no banco de dados **Amazon RDS**.
4. **Resiliência e Continuidade:** O **AWS Backup** executa rotinas automatizadas de snapshots e cópias de segurança dos volumes **EBS** e da instância **RDS**.

---

## Componentes Utilizados

| Serviço AWS                     | Função na Arquitetura                                                                                                               |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------- |
| **Elastic Load Balancer (ELB)** | Ponto único de entrada que distribui o tráfego HTTP/HTTPS externo para as instâncias EC2, aumentando a disponibilidade e segurança. |
| **Amazon EC2**                  | Servidor virtual responsável por hospedar a aplicação/API e processar o upload dos arquivos.                                        |
| **Amazon EBS (`D` e `E`)**      | Volumes de armazenamento em bloco anexados à EC2 para o sistema operacional, logs e processamento temporário.                       |
| **Amazon S3**                   | Armazenamento de objetos escalável utilizado para guardar definitivamente os arquivos enviados pelos usuários.                      |
| **Amazon RDS**                  | Banco de dados relacional gerenciado para armazenar informações estruturadas e referências (URLs/chaves) dos arquivos no S3.        |
| **AWS Backup**                  | Serviço centralizado que automatiza a política de backups (snapshots) dos discos EBS e do banco de dados RDS.                       |

---

## Boas Práticas Aplicadas

- **Desacoplamento de Armazenamento:** Arquivos estáticos e uploads ficam no S3 em vez de sobrecarregar os discos locais (EBS) da instância EC2.
- **Proteção de Dados:** Rotinas automatizadas via AWS Backup mitigam riscos de perda de dados em caso de falhas operacionais.
- **Escalabilidade Horizontal:** O uso do ELB prepara o ambiente para adicionar novas instâncias EC2 no futuro caso o volume de acessos aumente.
