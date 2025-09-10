# scripts-aws-python

Scripts Python prontos para serem executados como funções Lambda na AWS.

---
# Tecnologias!

![VSCode](https://img.shields.io/badge/Visual_Studio_Code-0078D4?style=for-the-badge&logo=visual%20studio%20code&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)

---

## Índice

- [Pré-requisitos](#pré-requisitos)
- [Como rodar cada script em uma Lambda AWS](#como-rodar-cada-script-em-uma-lambda-aws)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Dicas e Boas Práticas](#dicas-e-boas-práticas)
- [Referências](#referências)

---

## Pré-requisitos

- Conta AWS com permissões para criar e editar funções Lambda.
- AWS CLI configurado (opcional, mas recomendado).
- Python 3.8+ instalado localmente (para empacotar dependências, se necessário).
- ZIP dos scripts e dependências (caso use bibliotecas externas).

---

## Como rodar cada script em uma Lambda AWS

### 1. Faça upload do script

1. Acesse o [AWS Lambda Console](https://console.aws.amazon.com/lambda/).
2. Clique em **Criar função**.
3. Escolha **Autor do zero**.
4. Dê um nome para a função e selecione o runtime Python compatível (ex: Python 3.8).
5. Clique em **Criar função**.


### 2. Adicione o código

- Se o script não possui dependências externas:
  - Cole o código diretamente no editor da Lambda.
- Se possui dependências externas:
  - Crie uma pasta local, coloque o script e instale as dependências com:
    ```
    pip install -r requirements.txt -t .
    ```
  - Compacte tudo em um ZIP:
    ```
    zip -r lambda_function.zip .
    ```
  - Faça upload do ZIP na Lambda (em "Carregar a partir de um arquivo .zip").

### 3. Configure o handler

- O handler deve ser `nome_do_arquivo.nome_da_função` (ex: `meuscript.lambda_handler`).

### 4. Configure variáveis de ambiente (se necessário)

- No console da Lambda, vá em **Configurações > Variáveis de ambiente**.
- Adicione as variáveis conforme o tópico de cada script abaixo.

### 5. Teste a função

- Clique em **Testar** e crie um evento de teste.
- Execute e verifique o resultado.

---

## Scripts e Variáveis de Ambiente

### craete_instance_ec2.py

#### O que faz?
Este script, cria uma instância EC2 na AWS.

#### Variáveis de ambiente necessárias

| Nome           | Descrição                | Exemplo             |
|----------------|--------------------------|---------------------|
| AMI            | informe o AMI            | `seu-ami`           |
|----------------|--------------------------|---------------------|
| INSTANCE_TYPE  | informe o INSTANCE_TYPE  | `seu-instance-type` |
|----------------|--------------------------|---------------------|
| KEY_NAME       | informe o KEY_NAME       | `seu-key-name`      |
|----------------|--------------------------|---------------------|
| SUBNET_ID      | informe o SUBNET_ID      | `seu-subnet-id`     |

#### Exemplo de configuração

1. No console da Lambda, vá em **Configurações > Variáveis de ambiente**.
2. Adicione:
   - `AMI = seu-ami`
   - `INSTANCE_TYPE = seu-instance-type`
   - `KEY_NAME = seu-key-name`
   - `SUBNET_ID = seu-subnet-id`

---

### backup_instance_ec2.py

#### O que faz?
Este script, tem como objetivo, gerar um backup das instancias EC2.

---

### on_instance_ec2.py and off_instance_ec2.py

#### O que faz?
Estes scripts, tem como objetivo, ligar ou desligar uma instancia EC2 com horário programado.

---

### reduce_image_size.py

<img src="https://cdn-icons-png.flaticon.com/512/5968/5968705.png" width="60" alt="S3 Icon"/>

#### O que faz?
Este script, tem como objetivo monitorar um bucket S3 origem e assim que é postado uma imagem, o script gera uma copia da imagem com um tamanho menor e salva no bckut s3 destino.

#### Variáveis de ambiente necessárias

| Nome           | Descrição                | Exemplo           |
|----------------|--------------------------|-------------------|
| DEST_BUCKET    | Nome do bucket de destino| `meu-bucket-s3`   |

#### Exemplo de configuração

1. No console da Lambda, vá em **Configurações > Variáveis de ambiente**.
2. Adicione:
   - `DEST_BUCKET = meu-bucket-s3`

---

### backup_table_dynamodb.py

<img src="https://cdn-icons-png.flaticon.com/512/5968/5968706.png" width="60" alt="DynamoDB Icon"/>

#### O que faz?
Este script, tem como objetivo, gerar um backup da tabela do DynamoDB.

---

## Roles (Permissões) das Lambdas

Cada função Lambda precisa de uma role IAM com permissões específicas para acessar os serviços AWS necessários.  
Crie uma role para cada Lambda e associe as permissões conforme o serviço utilizado pelo script.

### Exemplo de roles para os scripts:

#### create_instance_ec2.py

Permissões mínimas necessárias:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Action": [
        "ec2:RunInstances"
      ],
      "Effect": "Allow",
      "Resource": "*"
    }
  ]
}
```

#### reduce_image_size.py

Permissões mínimas necessárias:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::bucket/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::bucket/*"
    }
  ]
}
```

#### backup_instance_ec3.py

Permissões mínimas necessárias:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshot",
        "ec2:CreateTags",
        "ec2:DeleteSnapshot",
        "ec2:Describe*",
        "ec2:ModifySnapshotAttribute",
        "ec2:ResetSnapshotAttribute"
      ],
      "Resource": "*"
    }
  ]
}
```

#### off_instance_ec3.py and on_instance_ec3.py

Permissões mínimas necessárias:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeRegions",
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "*"
    }
  ]
}
```

#### backup_table_dynamodb.py

Permissões mínimas necessárias:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Action": [
        "dynamodb:CreateBackup",
        "dynamodb:DeleteBackup",
        "dynamodb:ListBackups"
      ],
      "Effect": "Allow",
      "Resource": "*"
    }
  ]
}
```

> **Dica:**  
> Sempre ajuste o nome do bucket, tabela e região conforme seu ambiente.  
> Para adicionar a role, vá em **Configurações > Permissões** na Lambda e selecione ou crie uma nova role IAM.

---

## Dicas e Boas Práticas

- Sempre defina variáveis de ambiente sensíveis (tokens, chaves) via console, nunca no código.
- Use roles IAM com permissões mínimas necessárias.
- Teste localmente antes de subir para a Lambda.
- Use logs (`print` ou `logging`) para facilitar o debug.

---

## Referências

- [Documentação AWS Lambda](https://docs.aws.amazon.com/pt_br/lambda/latest/dg/welcome.html)
- [Empacotando dependências Python para Lambda](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
