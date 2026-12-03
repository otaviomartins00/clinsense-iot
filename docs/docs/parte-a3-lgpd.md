# Parte A.3 — LGPD aplicada ao oferente SaudePlan

Cidade da unidade: São Caetano · Oferente: SaudePlan (operadora, Lei 9.656/98) · Caminho B

## A.3.a) Teste de anonimização (Art. 12 + Sweeney)
A SaudePlan leva média semanal de BPM e SpO2, idade e CEP. Com apenas 40 pacientes em bairros pequenos do ABC, a combinação idade+CEP é quase única. Sweeney (2002) mostrou que ZIP+data de nascimento+sexo reidentifica 87% da população, e o mesmo raciocínio vale aqui. A reidentificação exigiria esforço razoável, e o parágrafo único do Art. 12 diz que dado revertível com esforços razoáveis não é anonimizado. O pagamento é por paciente (R$ 50/paciente/mês), então os dados são na prática individuais. Isso é pseudonimização (Art. 13 § 4º), não anonimização. O dado continua sendo dado pessoal sensível de saúde (Art. 5º II), e o Art. 11 continua valendo.

## A.3.b) § 4º ou § 5º
O § 5º resolve o caso. Ele veda às operadoras de planos de saúde o tratamento de dado de saúde, para seleção de risco. A finalidade declarada, "ajuste atuarial", é cálculo de risco sobre a carteira de beneficiários, e seleção de risco é justamente isso. Basta olhar a finalidade, sem entrar na discussão de anonimização. O § 4º reforça: a ClinSense presta serviço de saúde e a SaudePlan custeia, não presta assistência (STJ, REsp 1.568.244/RJ). A comunicação entre controladores por vantagem econômica (R$ 50/paciente) não cabe nas exceções do § 4º. Conclusão: a transação deve ser recusada.

## A.3.c) Controlador × operador + medida técnica
A SaudePlan seria controladora autônoma, e não operadora da ClinSense: define a própria finalidade (atuarial) e não trata dados em nome da clínica. A operação é, portanto, uma comunicação entre controladores, que cai no § 4º.

Medida técnica (Caminho B): criptografia em repouso no MinIO e bucket policy que nega acesso ao bucket da telemetria a qualquer usuário fora da ClinSense. O usuário do LocalStack usado no lab não tem acesso administrativo, e o `patient_id` é P###, nunca CPF ou nome.
