# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 20/02/2026  
**Empresa:** Abstergo Industries  
**Responsável:** THIAGO FERNANDO  
**Formação:** Graduando em Engenharia de Computação — 5º Semestre

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por THIAGO FERNANDO. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1: Amazon S3 (Simple Storage Service)

- **Nome da ferramenta:** Amazon S3
- **Foco da ferramenta:** Armazenamento de arquivos na nuvem (notas fiscais, relatórios de estoque, documentos regulatórios, laudos técnicos de medicamentos)
- **Descrição de caso de uso:** A Abstergo Industries atualmente mantém servidores físicos locais para armazenar documentos como notas fiscais, laudos de qualidade, registros da ANVISA e relatórios de distribuição. Isso gera custos com hardware, manutenção, energia elétrica e equipe de TI. Com o Amazon S3, todos esses arquivos seriam migrados para a nuvem, onde a empresa paga apenas pelo espaço que realmente utiliza (modelo pay-as-you-go — ou seja, "pague conforme usa", como uma conta de água). Além disso, o S3 oferece backups automáticos, protegendo contra perda de dados, e permite acesso seguro de qualquer lugar, facilitando o trabalho entre filiais e parceiros. A estimativa de redução de custos com armazenamento é de até 60% comparado à manutenção de servidores próprios.

### Etapa 2: Amazon EC2 (Elastic Compute Cloud)

- **Nome da ferramenta:** Amazon EC2
- **Foco da ferramenta:** Computação em nuvem sob demanda (servidores virtuais para rodar sistemas internos como ERP, controle de estoque e gestão de pedidos)
- **Descrição de caso de uso:** A Abstergo Industries utiliza servidores físicos para rodar seus sistemas internos de gestão — como controle de estoque de medicamentos, processamento de pedidos e comunicação com farmácias parceiras. Esses servidores ficam ligados 24 horas, mesmo quando a demanda é baixa (como durante a madrugada ou finais de semana). Com o Amazon EC2, a empresa cria máquinas virtuais (computadores que existem na nuvem) que podem ser ligadas e desligadas conforme a necessidade. Pense como um táxi: você paga só a corrida que usa, em vez de comprar um carro e pagar IPVA, seguro e manutenção o ano todo. Em períodos de alta demanda, como distribuição de vacinas em campanhas sazonais, é possível aumentar a capacidade dos servidores em minutos. Na baixa demanda, reduz e economiza. A estimativa de redução com infraestrutura de servidores é de até 50% ao ano.

### Etapa 3: Amazon RDS (Relational Database Service)

- **Nome da ferramenta:** Amazon RDS
- **Foco da ferramenta:** Banco de dados gerenciado na nuvem (armazenamento organizado de dados de clientes, estoque, pedidos e histórico de distribuição)
- **Descrição de caso de uso:** A Abstergo Industries precisa gerenciar uma grande quantidade de dados: cadastro de farmácias parceiras, controle de lotes de medicamentos com datas de validade, histórico de pedidos e rastreamento de entregas. Hoje, manter um banco de dados em servidor próprio exige um profissional especializado chamado DBA (Database Administrator — o "administrador do banco de dados"), além de custos com licenças de software, backups manuais e atualizações constantes. Com o Amazon RDS, tudo isso é automatizado pela AWS. É como trocar uma padaria onde você mesmo faz o pão, limpa o forno e compra os ingredientes, por uma franquia que já te entrega tudo pronto — você só se preocupa em vender. O RDS faz backups automáticos, aplica atualizações de segurança sozinho e escala (aumenta a capacidade) quando o volume de dados cresce. A estimativa de economia com manutenção de banco de dados é de até 40%, além de eliminar o risco de perda de dados por falha humana.

---

## Conclusão

A implementação de ferramentas na empresa Abstergo Industries tem como esperado a **redução significativa de custos operacionais com infraestrutura de TI, eliminação de gastos com servidores físicos e aumento da segurança dos dados**. Com o Amazon S3, a empresa economiza até 60% em armazenamento. Com o Amazon EC2, reduz até 50% em servidores. E com o Amazon RDS, elimina até 40% dos custos com manutenção de banco de dados. Juntas, essas três ferramentas transformam gastos fixos elevados em custos variáveis sob demanda, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

---

## Anexos

- [Documentação oficial Amazon S3](https://aws.amazon.com/s3/)
- [Documentação oficial Amazon EC2](https://aws.amazon.com/ec2/)
- [Documentação oficial Amazon RDS](https://aws.amazon.com/rds/)
- [Calculadora de preços AWS](https://calculator.aws/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

---

**Assinatura do Responsável pelo Projeto:**

THIAGO FERNANDO
