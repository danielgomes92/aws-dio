# ☁️ AWS Cloud - Fluxo Básico de Processamento

Este diagrama representa uma arquitetura simples na AWS para demonstrar o fluxo de processamento de arquivos utilizando uma instância EC2, volumes EBS e um banco de dados RDS.

## Fluxo

1. O usuário (Actor) envia um arquivo para a aplicação.
2. O arquivo é armazenado inicialmente no volume **D (EBS)**.
3. A **instância EC2** acessa o arquivo armazenado.
4. Durante o processamento, a aplicação consulta ou grava informações no banco de dados **Amazon RDS**.
5. Após o processamento, o resultado pode ser armazenado em outro volume **E (EBS)**.

## Componentes

| Serviço | Função |
|----------|--------|
| **EC2** | Máquina virtual responsável por executar a aplicação. |
| **EBS (Volume D)** | Armazenamento persistente para os arquivos enviados pelo usuário. |
| **EBS (Volume E)** | Armazenamento para arquivos processados ou resultados da aplicação. |
| **RDS** | Banco de dados gerenciado utilizado pela aplicação. |
| **AWS Cloud** | Infraestrutura onde todos os serviços estão hospedados. |

## Objetivo do exemplo

Este exemplo demonstra como diferentes serviços da AWS podem trabalhar em conjunto:

- Receber arquivos do usuário;
- Armazenar os dados de forma persistente;
- Processar informações através de uma instância EC2;
- Persistir dados em um banco de dados gerenciado (RDS);
- Salvar o resultado em outro volume de armazenamento.

## Conceitos praticados

- Amazon EC2
- Amazon EBS
- Amazon RDS
- Persistência de dados
- Processamento de arquivos
- Arquitetura básica na AWS
