# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 08/01/2026 </br>
Empresa: Abstergo Industries </br>
Responsável: Nayara Almeida

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos especí­ficos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- **Serviço:** Amazon EC2
- **Foco:** Computação escalável sob demanda
- **Caso de Uso:** Hospedagem da aplicação principal da farmácia/distribuidora, permitindo escalar recursos conforme o crescimento do negócio, pagando apenas pelo uso real e evitando investimentos iniciais elevados em infraestrutura.

Etapa 2: 
- **Serviço:** Amazon RDS
- **Foco:** Banco de dados relacional gerenciado
- **Caso de Uso:** Centralização dos dados transacionais da farmácia (estoque, pedidos, clientes e fornecedores), garantindo alta disponibilidade, backups automáticos e redução de custos operacionais ao eliminar a necessidade de administração manual do banco.

Etapa 3: 
- **Serviço:** S3 Intelligent-Tiering
- **Foco:** Redução de custos com armazenamento de dados
- **Caso de Uso:** Armazenamento de documentos fiscais, relatórios, históricos de vendas e arquivos operacionais, com movimentação automática entre camadas conforme o padrão de acesso real, evitando custos desnecessários por superdimensionamento.




## 📌 Fluxo da Solução AWS

Usuário → Camada de Aplicação → Dados Transacionais → Armazenamento de Objetos


```java
Usuários / Sistemas Internos
            |
            v
     Amazon EC2 (Aplicação)
     - API
     - Sistema de pedidos
     - Lógica de negócio
            |
            |  (consultas transacionais)
            v
     Amazon RDS (MySQL/PostgreSQL)
     - Clientes
     - Pedidos
     - Estoque
     - Fornecedores
            |
            |  (armazenamento de arquivos e histórico)
            v
 Amazon S3 (Intelligent-Tiering)
 - Documentos fiscais
 - Relatórios
 - Histórico de vendas
 - Arquivos operacionais

```
> Figura 1 – Diagrama lógico da arquitetura proposta na AWS, demonstrando a separação entre camadas de computação, dados transacionais e armazenamento de objetos, com foco em escalabilidade e otimização de custos.



## Conclusão
A escolha dos serviços Amazon S3 Intelligent-Tiering, Amazon RDS e Amazon EC2 foi orientada pela necessidade de redução imediata de custos, simplicidade operacional e capacidade de crescimento da Abstergo Industries. Essa combinação permite armazenar dados de forma eficiente, gerenciar informações transacionais com segurança e operar a aplicação com recursos computacionais escaláveis, evitando superdimensionamento inicial. A arquitetura proposta estabelece uma base escalável e financeiramente eficiente para a expansão da empresa como distribuidora.

___

Assinatura do Responsável pelo Projeto:

Nayara Almeida
