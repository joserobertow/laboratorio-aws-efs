# Laboratório AWS — Introdução ao Amazon Elastic File System (EFS)

Projeto de aprendizado prático sobre **armazenamento de arquivos compartilhado na AWS** com o **Amazon EFS**. O laboratório cria um sistema de arquivos NFS gerenciado, configura o acesso de rede com security groups e mount targets, monta o volume em uma instância **EC2 Linux** e observa o comportamento de desempenho com **fio** e métricas no **Amazon CloudWatch**.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ID de conta, IP real ou ARN é publicado aqui.

## Objetivos

- Criar um security group para permitir tráfego NFS (TCP 2049) ao EFS.
- Criar um sistema de arquivos EFS com mount targets em sub-redes privadas.
- Conectar a uma instância EC2 Linux por Session Manager.
- Instalar o utilitário `amazon-efs-utils` e montar o EFS no sistema.
- Validar o ponto de montagem e o espaço disponível.
- Executar um teste de escrita com `fio` para observar desempenho.
- Consultar métricas do EFS no Amazon CloudWatch (como `PermittedThroughput`).

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Amazon EFS** | Sistema de arquivos NFS gerenciado, elástico e compartilhável |
| **Mount target** | Ponto de montagem por zona de disponibilidade dentro da VPC |
| **NFSv4.1** | Protocolo usado para montar o sistema de arquivos na instância |
| **Security group** | Controle de acesso à porta TCP 2049 (NFS) entre cliente e EFS |
| **amazon-efs-utils** | Pacote com o helper de montagem do EFS (`mount -t efs`) |
| **fio** | Ferramenta de teste de I/O para avaliar escrita no volume |
| **CloudWatch** | Visualização de métricas de desempenho do sistema de arquivos |

## Cenário

Uma aplicação distribuída precisa de um diretório compartilhado acessível por mais de uma instância EC2. Em vez de copiar arquivos manualmente entre servidores, o EFS oferece um sistema de arquivos de rede que pode ser montado por clientes na mesma VPC, com crescimento automático conforme os dados são gravados.

## Arquitetura

![Arquitetura do laboratório Amazon EFS](images/arquitetura-efs.svg)

Fluxo resumido:

- A **instância EC2** (cliente EFS) acessa o **mount target** do EFS na sub-rede privada.
- O **security group** do mount target permite entrada NFS (TCP 2049) a partir do security group do cliente.
- O **EFS** disponibiliza o sistema de arquivos montado no diretório da instância (ex.: `~/efs`).
- O teste com **fio** gera escrita no volume.
- O **CloudWatch** exibe métricas do sistema de arquivos, como throughput permitido.

## Pré-requisitos

- Conta AWS com permissões para EC2, EFS, VPC e CloudWatch.
- VPC com sub-redes privadas para os mount targets.
- Instância EC2 Linux com acesso via Session Manager e cliente NFS disponível.
- Security group da instância cliente identificado para liberar a origem no EFS.

> Em ambiente de laboratório, a VPC e a instância podem já existir. Em conta própria, valide rede, permissões e custos.

## Passo a passo (resumo da prática)

### 1) Criar o security group do mount target

1. No console do **EC2**, criar um security group na VPC do laboratório.
2. Adicionar regra de entrada:
   - Tipo: **NFS**
   - Protocolo: **TCP**
   - Porta: **2049**
   - Origem: **security group da instância cliente** (não abrir para toda a internet)
3. Salvar o grupo.

Essa regra garante que apenas recursos autorizados montem o sistema de arquivos.

### 2) Criar o sistema de arquivos EFS

1. No console do **EFS**, criar um file system com configuração personalizada.
2. Definir nome (ex.: `My First EFS File System`) e manter o modo de desempenho adequado ao caso (geralmente *General Purpose*).
3. Na etapa de rede, selecionar a VPC correta.
4. Criar mount targets nas sub-redes privadas (uma por AZ usada no lab).
5. Em cada mount target, remover o security group padrão e associar o security group de NFS criado.
6. Concluir a criação e aguardar o status **Available**.

### 3) Conectar à instância EC2

1. Abrir a sessão da instância pelo **AWS Systems Manager Session Manager** (URL ou console).
2. Confirmar que o terminal está pronto para executar comandos.

### 4) Instalar utilitários e montar o EFS

1. Instalar o pacote do cliente EFS:

```bash
sudo dnf install -y amazon-efs-utils
```

2. Criar o diretório de montagem:

```bash
sudo mkdir -p efs
```

3. Instalar dependências necessárias pelo ambiente (quando aplicável) e aguardar a conclusão.
4. No console do EFS, usar a opção **Attach** e copiar o comando de montagem via DNS com o helper:

```bash
sudo mount -t efs -o tls fs-<ID_DO_FILE_SYSTEM>:/ efs
```

5. Confirmar a montagem:

```bash
sudo df -hT
```

O sistema de arquivos EFS deve aparecer montado no diretório escolhido.

### 5) Avaliar desempenho com fio

1. Instalar o `fio`:

```bash
sudo dnf install -y fio
```

2. Executar um teste de escrita no caminho montado (exemplo do tipo de teste realizado no lab):

```bash
sudo fio --name=fio-efs --filesize=2G --filename=./efs/fio-efs-test.img \
  --bs=1M --nrfiles=1 --direct=1 --sync=0 --rw=write --iodepth=200 --ioengine=libaio
```

3. Observar o resultado (throughput/IOPS/latência) ao final da execução.

O teste gera carga de I/O no EFS para permitir análise de comportamento.

### 6) Monitorar no CloudWatch

1. No console do **CloudWatch**, abrir **Metrics**.
2. Selecionar o namespace **EFS** e as métricas por file system.
3. Marcar a métrica `PermittedThroughput` (ou outras disponíveis) para o sistema de arquivos criado.
4. Aguardar alguns minutos para atualização e analisar o gráfico.

O throughput do EFS escala conforme o tamanho e o modo do sistema de arquivos, e o valor permitido pode ser comparado com a carga observada.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Security group | Regra NFS TCP 2049 permitida apenas para o SG do cliente |
| File system | Status `Available` |
| Mount targets | Um por AZ configurada, em sub-rede privada, com SG correto |
| Montagem | `df -hT` mostra o EFS montado no diretório |
| Teste fio | Execução concluída com métricas de escrita |
| CloudWatch | Métricas do EFS visíveis (ex.: `PermittedThroughput`) |

## Boas práticas

- Restringir a origem do NFS ao security group do cliente, não a `0.0.0.0/0`.
- Criar mount targets em sub-redes privadas e nas AZs onde as instâncias rodam.
- Usar TLS na montagem quando suportado (`-o tls`).
- Validar DNS/resolução e rotas da VPC ao diagnosticar falhas de montagem.
- Monitorar métricas do EFS no CloudWatch para entender throughput e padrões de uso.
- Evitar deixar testes de carga rodando sem necessidade.
- Remover recursos de laboratório ao final para evitar custos.

## Limpeza

1. Desmontar o EFS na instância (`sudo umount ~/efs`, se aplicável).
2. Remover arquivos de teste criados no volume.
3. Excluir os mount targets e o sistema de arquivos EFS.
4. Remover o security group criado para o mount target, se não for mais usado.
5. Encerrar a instância de teste, caso tenha sido criada apenas para o lab.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-efs.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referência conceitual consultada: documentação oficial do Amazon EFS (AWS), disponível em https://docs.aws.amazon.com/efs/.

---

**Data da atividade:** 20 de outubro de 2026.
