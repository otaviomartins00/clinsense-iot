# ClinSense — Telemonitoramento IoT (AF34)

Disciplina: Arquiteturas de Computação para IoT e Big Data (04803-80) · Turma 493-02AN
Caminho escolhido: **B — LocalStack + Docker Compose**

Pipeline: simulador MQTT → Mosquitto → Firehose → MinIO (frio) e Lambda detector → DynamoDB (quente) → SNS (alerta).

## Nota de autoria (uso de IA)
Usamos o Claude (Anthropic) como apoio nestas partes do trabalho:
- leitura e resumo do enunciado e organização do plano de trabalho;
- rascunho das respostas da Parte A (A.1, A.2 e A.3), que o grupo revisou antes de commitar;
- rascunho do README e do ADR-001;
- orientação passo a passo de uso do Git e do GitHub;
- verificação de que a imagem `localstack/localstack:latest` passou a exigir conta e token em março de 2026, o que motivou fixar a versão 4.14.

Os integrantes commitaram os arquivos na própria conta do GitHub. As escolhas de cidade, oferente e caminho foram aceitas pelo grupo a partir de sugestões do Claude.

## Log imutável para replay
O componente que faz o papel de log imutável é o object store (MinIO), que guarda o JSON cru da telemetria particionado por `year/month/day/hour`. Se o detector mudar e for preciso recalcular 6 meses, reprocessamos esses arquivos e reenviamos ao detector. O DynamoDB Streams sozinho não serve, porque retém só 24h; o object store guarda todo o histórico.
