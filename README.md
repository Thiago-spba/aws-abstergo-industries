# ☁️ Implementação de Serviços AWS — Abstergo Industries

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Amazon%20Web%20Services-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Concluído-34D399?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Responsável-THIAGO%20FERNANDO-527FFF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Data-20%2F02%2F2026-8FA3BF?style=for-the-badge" />
</p>

---

## 📋 Sobre o Projeto

Relatório técnico de implementação de **3 serviços AWS** na empresa **Abstergo Industries** — uma distribuidora farmacêutica — com o objetivo de **reduzir custos operacionais de TI** de forma imediata.

O projeto foi desenvolvido como parte do bootcamp da [DIO](https://www.dio.me/), simulando um cenário real onde um gestor financeiro (não técnico) precisa entender como a nuvem pode reduzir os gastos da empresa.

---

## 🏢 Cenário

| Item | Detalhe |
|------|---------|
| **Empresa** | Abstergo Industries |
| **Setor** | Indústria Farmacêutica / Distribuição |
| **Problema** | Custos elevados com infraestrutura de TI (servidores físicos, manutenção, licenças) |
| **Solução** | Migração para serviços AWS com modelo pay-as-you-go (pague conforme usa) |
| **Público do relatório** | Gestor financeiro (linguagem simples e acessível) |

---

## 🛠️ Serviços AWS Implementados

### Etapa 1 — Amazon S3 (Simple Storage Service)
> **Foco:** Armazenamento de arquivos na nuvem

Notas fiscais, laudos de qualidade, registros da ANVISA e relatórios de distribuição migrados para a nuvem. A empresa paga apenas pelo espaço utilizado, eliminando custos com servidores físicos.

📉 **Economia estimada: até 60%**

---

### Etapa 2 — Amazon EC2 (Elastic Compute Cloud)
> **Foco:** Servidores virtuais sob demanda

Sistemas internos (ERP, controle de estoque, gestão de pedidos) rodando em máquinas virtuais que ligam e desligam conforme a necessidade. Escala em campanhas sazonais e reduz na baixa demanda.

📉 **Economia estimada: até 50%**

---

### Etapa 3 — Amazon RDS (Relational Database Service)
> **Foco:** Banco de dados gerenciado na nuvem

Cadastro de farmácias, controle de lotes com validade, histórico de pedidos e rastreamento — tudo com backups automáticos, atualizações de segurança e sem necessidade de DBA dedicado.

📉 **Economia estimada: até 40%**

---

## 📊 Comparativo de Custos

| Aspecto | Antes (Sem AWS) | Depois (Com AWS) | Economia |
|---------|-----------------|-------------------|----------|
| 📁 Armazenamento | Servidores físicos, backup manual | Amazon S3 — paga só o que usa | **~60%** |
| 🖥️ Servidores | Ligados 24h, alto custo fixo | Amazon EC2 — sob demanda | **~50%** |
| 🗄️ Banco de Dados | DBA dedicado, licenças caras | Amazon RDS — gerenciado | **~40%** |
| 💰 **Custo Mensal** | **~R$ 37.000** | **~R$ 18.700** | **~R$ 18.3k/mês** |

---

## 📂 Estrutura do Repositório

```
📦 aws-abstergo-industries
 ├── 📄 README.md                          ← Você está aqui
 ├── 📄 RELATORIO_IMPLEMENTACAO_AWS.md     ← Relatório completo
 └── 📄 dashboard-abstergo-aws.html        ← Dashboard interativo
```

---

## 🚀 Como Visualizar o Dashboard

1. Faça o download do arquivo `dashboard-abstergo-aws.html`
2. Abra no seu navegador (Chrome, Firefox, Edge)
3. Explore os cards, gráficos animados e diagrama de arquitetura

> 💡 **Dica:** O dashboard é responsivo — funciona tanto no computador quanto no celular!

---

## 🔗 Links Úteis

- [Documentação Amazon S3](https://aws.amazon.com/s3/)
- [Documentação Amazon EC2](https://aws.amazon.com/ec2/)
- [Documentação Amazon RDS](https://aws.amazon.com/rds/)
- [Calculadora de Preços AWS](https://calculator.aws/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

---

## ✍️ Autor

**THIAGO FERNANDO**
Graduando em Engenharia de Computação — 5º Semestre

Projeto desenvolvido durante o bootcamp [DIO](https://www.dio.me/) como parte do desafio de implementação de serviços AWS.

---

## 📝 Licença

Este projeto é de uso educacional e faz parte de um desafio de portfólio.
