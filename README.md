# SmartFarm — Firmware da estação de coleta

Firmware da estação de sensoriamento do projeto **SmartFarm**, Trabalho de Conclusão de Curso de
Engenharia de Computação do Centro Universitário do Instituto Mauá de Tecnologia (2026). A estação
mede umidade e temperatura do ar, umidade do solo, luminosidade e nível de bateria, grava as
leituras em cartão SD e as transmite via LoRa.

Os demais repositórios do projeto estão em
[github.com/orgs/TCC-SmartFarm](https://github.com/orgs/TCC-SmartFarm/repositories).

Este README complementa a seção de Hardware e Firmware do artigo com os detalhes que não couberam
nele.

---

## Componentes de hardware

Os componentes totalizam cerca de R$ 350,00. Durante a prototipagem também foram usados
protoboard, *jumpers* e botões.

| Componente | Modelo / especificação | Justificativa |
| --- | --- | --- |
| Microcontrolador | ESP32 DevKit V1 (30 pinos) | Alta disponibilidade de pinos GPIO e conectividade nativa, baixo custo e amplo uso. |
| Sensor de umidade e temperatura do ar | DHT22 (*single-bus*) | Amplo uso documentado e custo acessível. |
| Sensor de umidade do solo | Higrômetro de garfo resistivo YL-69 | Baixo custo para detecção de umidade em substratos. |
| Sensor de luminosidade | LDR | Baixo custo para monitoração de intensidade luminosa. |
| Conversor analógico-digital | ADS1115 | Baixo custo, 4 canais disponíveis, resolução de 16 bits e faixa de operação de 0 a 5 V. |
| Painel solar | Painel solar 6 V, 1 W | Baixo custo, dimensões reduzidas e entrega adequada de potência. |
| Controlador de carga | CN3065 | Baixo custo e redução da complexidade para gerenciar a carga da bateria. |
| Regulador de tensão para 3,3 V | HT7833 | Baixa corrente quiescente. |
| Bateria | Bateria recarregável 18650, 4,2 V | Baixo custo, recarregável, tensão nominal próxima de 3,3 V e alta autonomia. |
| Armazenamento | Módulo de cartão micro SD (interface SPI) e cartão micro SD de 4 GB | Permite o registro local (*data logging*) das leituras. |
| Gabinete | Caixa Patola PBR-160 com 2 prensa-cabos | Proteção contra intempéries e tamanho adequado. |
| Comunicação sem fio | Módulo LoRa SX1276, 915 MHz | Transmissão de longo alcance com baixo consumo energético. |

---

## Organização do código

O firmware usa o ESP-IDF (com FreeRTOS) e é escrito em C. A lógica da aplicação fica em
[`main/main.c`](main/main.c); cada periférico é um componente com sua própria interface, agrupado
por domínio em *controllers*:

| Diretório | Conteúdo |
| --- | --- |
| [`components/sensor_controller`](components/sensor_controller) | Sensores do ar (DHT22), do solo (YL-69), de luz (LDR) e nível de bateria. |
| [`components/storage_controller`](components/storage_controller) | Cartão SD: montar, escrever, ler e desmontar o sistema de arquivos. |
| [`components/transmission_controller`](components/transmission_controller) | Configuração LoRaWAN e formatação do *payload*. |
| [`components/bus_controller`](components/bus_controller) | Barramentos I2C e SPI. |
| [`components/device_config`](components/device_config) | Parâmetros de configuração da estação. |
| [`components/portal_controller`](components/portal_controller) | Portal Wi-Fi de configuração. |
| [`components/cli_controller`](components/cli_controller) | Interface de linha de comando pela serial. |

## Compilação

Requer o [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) instalado (o projeto também traz
um `.devcontainer`).

```bash
idf.py build
idf.py -p <porta-serial> flash monitor
```
