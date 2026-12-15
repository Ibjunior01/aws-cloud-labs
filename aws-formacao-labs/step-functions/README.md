# 🚀 Orquestração de Workflows com AWS Step Functions (`HelloWorldStateMachine`)

Este repositório documenta o laboratório prático realizado durante a formação na **DIO (Digital Innovation One)**, explorando a criação, execução e observabilidade de máquinas de estado (*State Machines*) no **AWS Step Functions**.

---

## 🎯 Objetivos do Projeto
* Compreender a estrutura visual e declarativa de uma máquina de estados no **AWS Step Functions**.
* Analisar a transição de estados, variáveis e manipulação de saída (*State Output*).
* Observar a execução paralela, controle de tempo e tratamento de falhas sem a necessidade de código externo.
* Documentar a arquitetura e os resultados obtidos no console da AWS.

---

## 🏗️ Fluxo de Trabalho Executado (`HelloWorldStateMachine`)
O laboratório utilizou o template padrão **Standard** do Step Functions, percorrendo **10 transições de estado** em aproximadamente 3 segundos:

1. **`Set Variables and State Output` (`Pass`):** Inicializa as variáveis e define os dados de saída iniciais do fluxo.
2. **`Is Hello World Example?` (`Choice`):** Avalia uma condição lógica nos dados de entrada:
   * Se **verdadeiro**, segue para a etapa de espera.
   * Caso contrário (`Default`), desvia para **`Fail the Execution` (`Fail`)**, encerrando o fluxo com erro.
3. **`Wait for X Seconds` (`Wait`):** Pausa a execução por um intervalo configurado antes de prosseguir.
4. **`Execute in Parallel` (`Parallel`):** Executa duas tarefas simultaneamente em ramos independentes:
   * **`Format Execution Start Date` (`Pass`):** Formata a data e hora de início da execução.
   * **`Snapshot Execution Elapsed Time` (`Pass`):** Captura o tempo decorrido da execução.
   * *(Inclui bloco `Catch #1` para captura de eventuais exceções durante o processamento paralelo).*
5. **`Set Checkpoint` (`Pass`):** Registra um ponto de verificação após a conclusão dos ramos paralelos.
6. **`Summarize the Execution` (`Succeed`):** Consolida o resultado e finaliza a máquina de estados com status **Com êxito**.

---

## 📸 Evidência de Execução
![Execução com êxito no AWS Step Functions](./images/hello-world-execution.png)

---

## 💡 Principais Aprendizados
* **Visualização e Auditoria:** A aba *Visualização do gráfico* permite acompanhar em tempo real cada etapa (destacada em verde quando bem-sucedida) e inspecionar o tempo exato de duração.
* **Lógica Declarativa:** Estados como `Choice`, `Wait` e `Parallel` permitem construir regras de negócio complexas diretamente na definição da máquina de estados (ASL), sem depender de código imperativo.
* **Controle de Falhas:** O uso de caminhos alternativos (`Fail` e `Catch`) garante previsibilidade quando condições esperadas não são atendidas.

---

## 🔗 Referências
* [Documentação Oficial - AWS Step Functions](https://amazon.com)
