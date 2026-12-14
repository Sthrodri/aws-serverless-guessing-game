# aws-serverless-guessing-game

Aplicação web serverless na AWS para execução de um jogo de adivinhação numérica (intervalo `1..10`), composta por hospedagem estática no Amazon S3, exposição via Amazon API Gateway (HTTP API) e processamento back-end em AWS Lambda (Python 3.13).

## Arquitetura

```mermaid
flowchart LR
    Client[Browser] -->|GET /index.html| S3[Amazon S3\nStatic Website]
    Client -->|GET /prod/jogo| APIGW[Amazon API Gateway\nHTTP API + CORS]
    APIGW -->|Proxy Integration| Lambda[AWS Lambda\nPython 3.13]
    Lambda -->|JSON Response| APIGW
    APIGW -->|HTTP 200| Client
```

### Componentes

* **Amazon S3 (`s3-website-sthefanyrodrigues`):** Hospedagem de site estático (`index.html`) com *Block Public Access* desabilitado para políticas e acesso público de leitura restrito via *Bucket Policy* (`s3:GetObject`).
* **Amazon API Gateway (`Api-sthefanyrodrigues`):** HTTP API com rota `GET /jogo` publicada no stage `prod` (*auto-deploy* habilitado) e CORS configurado (`Access-Control-Allow-Origin: *`, `Access-Control-Allow-Methods: GET`, `Access-Control-Allow-Headers: content-type`).
* **AWS Lambda (`LambdaGame-sthefanyrodrigues`):** Runtime `python3.13` com pacote `.zip` contendo a lógica de sorteio/comparação e retorno do payload JSON.

## Estrutura do Repositório

```text
.
├── README.md
├── index.html                # Frontend estático (Fetch API -> endpoint /prod/jogo)
├── lambda_function.py        # Handler Lambda (Python 3.13)
├── s3-bucket-policy.json     # IAM Bucket Policy (s3:GetObject público)
└── docs/
    └── prints/               # Evidências de configuração e execução
        ├── 01-lambda.png
        ├── 02-api-gateway.png
        ├── 03-s3-bucket.png
        ├── 04-jogo-tela-inicial.png
        └── 05-jogo-acerto.png
```

## Evidências de Configuração e Execução

### AWS Lambda (`python3.13`)
Função `LambdaGame-sthefanyrodrigues` provisionada com pacote `.zip`:

![AWS Lambda](docs/prints/01-lambda.png)

### Amazon API Gateway (HTTP API)
API `Api-sthefanyrodrigues` configurada com stage `prod`, *auto-deploy* ativo e integração Lambda:

![API Gateway](docs/prints/02-api-gateway.png)

### Amazon S3 (Static Website Hosting)
Bucket `s3-website-sthefanyrodrigues` com `index.html` publicado e acesso público controlado via `s3-bucket-policy.json`:

![Amazon S3](docs/prints/03-s3-bucket.png)

### Testes End-to-End (S3 -> API Gateway -> Lambda)
Renderização do frontend via endpoint HTTP do S3:

![Frontend S3](docs/prints/04-jogo-tela-inicial.png)

Retorno da requisição `GET /prod/jogo` processada pelo Lambda:

![Execução End-to-End](docs/prints/05-jogo-acerto.png)

---

> **Nota:** Ambiente provisionado para validação técnica e os recursos AWS foram encerrados após os testes para evitar custos recorrentes.
