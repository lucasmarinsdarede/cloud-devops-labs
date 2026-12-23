# ☁️ Cloud & DevOps Homelab

![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## 📖 Sobre o projeto

O **Cloud & DevOps Homelab** é um repositório dedicado ao estudo,
à prática e à documentação de tecnologias relacionadas à
infraestrutura, Cloud Computing, DevOps e automação.

O objetivo é desenvolver conhecimentos técnicos por meio de
laboratórios práticos, simulando cenários de administração de
sistemas, troubleshooting, provisionamento de infraestrutura,
contêineres e automação.

Os laboratórios são organizados de forma progressiva,
desde configurações básicas até arquiteturas mais complexas.

## 🎯 Objetivos

- Desenvolver habilidades em Linux e administração de sistemas.
- Automatizar tarefas utilizando Bash e Python.
- Trabalhar com contêineres Docker.
- Provisionar infraestrutura com Terraform e CloudFormation.
- Explorar serviços AWS utilizando LocalStack.
- Implementar automações com Ansible.
- Criar pipelines de CI/CD com GitHub Actions.
- Aplicar boas práticas de segurança e documentação.
- Construir um portfólio técnico de projetos reproduzíveis.

## 🛠️ Tecnologias

| Tecnologia | Aplicação |
|------------|-----------|
| Linux / Ubuntu | Administração e troubleshooting |
| Bash | Automação de tarefas |
| Python | Scripts e ferramentas |
| Docker | Contêineres e ambientes locais |
| Docker Compose | Orquestração de serviços locais |
| LocalStack | Emulação de serviços AWS |
| Nginx | Servidor web e proxy reverso |
| Terraform | Infraestrutura como código |
| CloudFormation | Provisionamento de recursos AWS |
| Ansible | Automação e gerenciamento de configurações |
| GitHub Actions | Integração e entrega contínuas |
| Prometheus | Monitoramento e métricas |
| Grafana | Visualização e observabilidade |

## 📂 Estrutura do repositório

```text
cloud-devops-homelab/
│
├── 00-setup/
│   ├── docker/
│   │   ├── localstack/
│   │   ├── nginx/
│   │   └── monitoring/
│   ├── scripts/
│   ├── configs/
│   └── docs/
│
├── 01-linux/
│   ├── 01-user-management/
│   ├── 02-disk-monitoring/
│   ├── 03-log-analysis/
│   ├── 04-backup-automation/
│   └── 05-service-monitoring/
│
├── 02-docker/
│   ├── 01-nginx-container/
│   ├── 02-docker-compose/
│   ├── 03-python-app/
│   └── 04-container-monitoring/
│
├── 03-terraform/
│   ├── 01-s3-localstack/
│   ├── 02-sqs-localstack/
│   ├── 03-ec2-aws/
│   └── 04-vpc-aws/
│
├── 04-cloudformation/
│   ├── 01-s3-bucket/
│   ├── 02-sqs-queue/
│   ├── 03-ec2-instance/
│   └── 04-vpc-network/
│
├── 05-ansible/
│   ├── 01-inventory/
│   ├── 02-playbooks/
│   └── 03-roles/
│
├── 06-github-actions/
│   ├── 01-terraform-validation/
│   └── 02-docker-build/
│
├── .github/
│   └── workflows/
│
├── .gitignore
├── Makefile
└── README.md
```

## 🧪 Laboratórios

| Módulo | Tema | Descrição |
|--------|------|-----------|
| 00 | Setup | Preparação e configuração do ambiente |
| 01 | Linux | Administração, scripts e troubleshooting |
| 02 | Docker | Contêineres e aplicações |
| 03 | Terraform | Infraestrutura como código |
| 04 | CloudFormation | Infraestrutura AWS declarativa |
| 05 | Ansible | Automação de configurações |
| 06 | GitHub Actions | CI/CD e validação automatizada |

> **Status:** projeto em desenvolvimento. Os laboratórios
> serão implementados e documentados progressivamente.

## ⚙️ Ambiente de desenvolvimento

O ambiente principal utiliza:

- Windows com WSL2.
- Ubuntu no WSL.
- Docker com integração ao WSL.
- Visual Studio Code.
- Git e GitHub.

### Pré-requisitos

Verifique a disponibilidade das ferramentas:

```bash
git --version
docker --version
docker compose version
```

As ferramentas Terraform, AWS CLI e Ansible serão
configuradas conforme os requisitos de cada laboratório.

### Clonar o repositório

```bash
git clone https://github.com/lucasmarinsdarede/cloud-devops-labs
cd cloud-devops-lab
```

### Configuração inicial

Consulte a documentação disponível em:

[00 - Configuração do ambiente](./00-setup/README.md)

## 🐳 Infraestrutura local

O módulo `00-setup` será responsável pela configuração
dos serviços utilizados pelos laboratórios.

| Serviço | Finalidade | Porta padrão |
|---------|------------|--------------|
| LocalStack | Emulação de serviços AWS | 4566 |
| Nginx | Servidor web | 8080 |
| Prometheus | Monitoramento | 9090 |
| Grafana | Dashboards | 3000 |

Os serviços serão disponibilizados por meio de
arquivos Docker Compose independentes.

A disponibilidade de cada serviço dependerá da
configuração do respectivo laboratório.

## 🗺️ Roadmap

### Fase 1 - Fundamentos
- [ ] Configurar ambiente WSL e Docker.
- [ ] Implementar Docker Compose do LocalStack.
- [ ] Implementar Docker Compose do Nginx.
- [ ] Criar scripts de gerenciamento do ambiente.
- [ ] Desenvolver laboratórios Linux.

### Fase 2 - Contêineres e automação
- [ ] Criar aplicações utilizando Docker.
- [ ] Trabalhar com Docker Compose.
- [ ] Automatizar tarefas com Bash e Python.
- [ ] Implementar monitoramento com Prometheus e Grafana.

### Fase 3 - Cloud e IaC
- [ ] Criar recursos AWS com Terraform.
- [ ] Integrar Terraform ao LocalStack.
- [ ] Desenvolver templates CloudFormation.
- [ ] Provisionar infraestrutura em uma conta AWS.

### Fase 4 - DevOps
- [ ] Criar playbooks Ansible.
- [ ] Implementar pipelines GitHub Actions.
- [ ] Automatizar validações de infraestrutura.
- [ ] Desenvolver projetos integrando múltiplas tecnologias.

## 🔐 Segurança e boas práticas

- Não armazenar credenciais no repositório.
- Utilizar arquivos `.env.example` para configurações.
- Proteger arquivos de estado do Terraform.
- Aplicar o princípio do menor privilégio.
- Documentar procedimentos de limpeza dos recursos.
- Validar custos antes de provisionar recursos na AWS.
- Evitar exposição desnecessária de portas e serviços.

## 📚 Documentação

Cada laboratório deverá conter:

1. Objetivo.
2. Cenário proposto.
3. Arquitetura.
4. Pré-requisitos.
5. Passo a passo.
6. Validação.
7. Troubleshooting.
8. Limpeza dos recursos.
9. Aprendizados.

## 👨‍💻 Autor

**Lucas Edson do Sacramento Marins**

Profissional de Service Desk em desenvolvimento contínuo
nas áreas de infraestrutura, Cloud Computing, Linux,
automação e DevOps.

---

**Cloud & DevOps Homelab**

*Aprendizado contínuo por meio da prática, automação
e documentação.*