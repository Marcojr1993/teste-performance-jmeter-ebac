# Exercicio EBAC - Modulo 18

Teste de performance com JMeter fazendo busca no YouTube.

## Como rodar

1. Baixar o Apache JMeter no site oficial (binaries, arquivo .zip) e extrair.
2. Abrir o JMeter pelo arquivo `bin/jmeter.bat`.
3. Abrir o arquivo `teste-performance.jmx` desta pasta.
4. Clicar no botao verde de play para rodar o teste.

O teste usa 20 usuarios, ramp-up de 60 segundos e duracao de 3 minutos.
As palavras da busca ficam no arquivo `dados.csv`, entao ele precisa ficar na mesma pasta do script.

## Onde ver o resultado

No Summary Report da pra ver a quantidade de requisicoes, media de tempo, erros e throughput.
No View Results Tree da pra ver cada requisicao separada.
