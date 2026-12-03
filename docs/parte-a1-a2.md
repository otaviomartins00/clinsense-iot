# Parte A.1 e A.2 — ClinSense (Caminho B)

## A.1 — CAP / PACELC: endpoint, gateway e cache local

### A.1.a) AP ou CP?
A decisão é AP (disponibilidade acima de consistência). A partição relevante é entre o endpoint (pulseira) e o gateway (roteador Wi-Fi doméstico), e não entre réplicas de dados. Quando o Wi-Fi cai, a pulseira continua medindo BPM e SpO2 e guarda as leituras em cache local, em vez de parar de coletar. Quando a conexão volta, ela sincroniza o que acumulou. Isso aceita que a central fique temporariamente sem ver os dados mais recentes (consistência eventual). A alternativa CP seria a pulseira recusar leituras sem confirmação da central, o que perderia dados clínicos justamente nos períodos de instabilidade.

### A.1.b) PACELC
- (i) Sob partição (P): a pulseira escolhe A. Continua coletando e cacheia localmente; a consistência com a nuvem é recuperada na sincronização.
- (ii) Sem partição (E): a pulseira escolhe L (latência). Publica via MQTT sem esperar confirmação síncrona de armazenamento, o que ajuda a cumprir a meta de alerta em menos de 30 s, ao custo de consistência apenas eventual.

Classificação: PA/EL.

## A.2 — Ingestão streaming + armazenamento dual-tier

### A.2.a) Matriz dos três modelos de ingestão

| | Kinesis Data Streams | Firehose (buffer gerenciado) | Kafka (MSK ou próprio) |
|---|---|---|---|
| Cobrança básica | Por shard-hora + dados (ou on-demand) | Por GB ingerido | MSK: por broker-hora; próprio: custo da infra |
| Retenção/replay | 24h por padrão, estendível | Não retém: entrega e descarta (replay vem do object store) | Configurável, replay completo |
| Precisa consumidor próprio? | Sim (Lambda ou KCL) | Não, entrega gerenciada | Sim |
| Free Tier ou local? | Sem Free Tier | Roda local no LocalStack (Caminho B) | Local só com container próprio |

### A.2.b) Escolha
Escolhemos o Firehose gravando JSON cru no object store. Com 10 pulseiras publicando a cada 5 s, o volume é pequeno e não justifica shards ou brokers ligados 24h. O Firehose dispensa consumidor próprio e roda local no LocalStack. O trade-off é que ele não tem replay nativo: o JSON no MinIO faz o papel de log imutável. Se o detector mudar, reprocessamos os 6 meses lendo os arquivos do object store. Trocamos replay "pronto" por custo muito menor.

### A.2.c) Divisão quente/frio
- (i) TTL do quente: 24h na tabela `clinsense_quente` (DynamoDB, leitura pontual por `patient_id`), suficiente para o dashboard de "últimos 15 min".
- (ii) Gatilho para o frio: não há migração. Toda leitura vai em paralelo para o Firehose, que grava no object store ao fechar o buffer (por tempo ou tamanho), particionado por `year/month/day/hour`. O quente expira pelo TTL e o frio já tem tudo.
- (iii) Por que não unificar: os padrões de leitura são opostos. Leitura pontual por chave é o ponto forte do NoSQL; varredura por período para auditoria seria lenta e cara no DynamoDB. Guardar 24 meses no NoSQL custa muito mais que no object store.
