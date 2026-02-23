# Sistema TempAlert IoT

## Indicação Visual Baseada em Temperatura

### Arquitetura e Requisitos do Sistema

---

**Curso:** Residência Tecnológica em Desenvolvimento de Software Embarcado Automotivo
**Disciplina:** SWT3 — Modelagem de Software e Geração Automática de Código
**Professor:** Alberto Yassushi Shimahara
**Aluno:** Renato Silva Fagundes
**Data:** 23 de fevereiro de 2026

---

*Documento de Especificação Técnica*

---

## Sumário

- [Resumo Executivo](#resumo-executivo)
- [Parte 1: Arquitetura do Sistema](#parte-1-arquitetura-do-sistema)
  - [Visão Geral da Arquitetura](#visão-geral-da-arquitetura)
  - [Diagrama de Arquitetura](#diagrama-de-arquitetura)
  - [Descrição dos Componentes](#descrição-dos-componentes)
  - [Fluxo de Dados do Sistema](#fluxo-de-dados-do-sistema)
- [Parte 2: Requisitos do Sistema](#parte-2-requisitos-do-sistema)
  - [Requisitos Funcionais](#requisitos-funcionais)
  - [Requisitos Não-Funcionais](#requisitos-não-funcionais)
  - [Matriz de Rastreabilidade](#matriz-de-rastreabilidade)
- [Conclusão](#conclusão)

---

## Resumo Executivo

Este documento apresenta a especificação completa do sistema **TempAlert IoT**, um dispositivo de baixo custo baseado em ESP32 para monitoramento de temperatura com indicação visual. O sistema foi projetado para atender aos seguintes objetivos:

- Monitoramento contínuo de temperatura usando sensores de baixo custo
- Indicação visual imediata através de LEDs quando a temperatura ultrapassa 37°C
- Conectividade via Bluetooth Low Energy (BLE) para configuração local
- Integração com IoT através de Wi-Fi e protocolo MQTT
- Operação autônoma e confiável com baixo consumo energético

O documento está estruturado em duas partes principais: a **Arquitetura do Sistema**, que descreve os componentes e suas interações, e os **Requisitos do Sistema**, detalhados em funcionais e não-funcionais com seus respectivos diagramas.

---

## Parte 1: Arquitetura do Sistema

### Visão Geral da Arquitetura

O sistema TempAlert IoT adota uma arquitetura modular em camadas, projetada para maximizar a reutilização de código, facilitar a manutenção e permitir evoluções futuras. A arquitetura é composta por três camadas principais:

- **Camada de Hardware**: Componentes físicos do sistema
- **Camada de Controle**: Lógica de processamento e decisão
- **Camada de Comunicação**: Interfaces com o mundo externo

### Diagrama de Arquitetura

```mermaid
graph TB
    subgraph HARDWARE["🔧 CAMADA DE HARDWARE"]
        SENSOR["🌡️ Sensor de Temperatura<br/>LM35 / DHT22 / DS18B20"]
        MCU["⚙️ <b>Microcontrolador ESP32</b><br/>Leitura e Processamento"]
        LED["💡 Atuador Visual<br/>LED / Matriz de LEDs"]
        POWER["🔋 Fonte de Alimentação<br/>5V USB / Bateria"]
    end

    subgraph COMM["📡 CAMADA DE COMUNICAÇÃO"]
        BLE["📶 Bluetooth Low Energy<br/>Configuração Local"]
        WIFI["🌐 Wi-Fi<br/>Conexão Internet"]
    end

    subgraph APP["☁️ CAMADA DE APLICAÇÃO"]
        MOBILE["📱 Aplicativo Mobile<br/>Config. e Monitoramento"]
        MQTT["📨 Broker MQTT<br/>Pub/Sub"]
        CLOUD["📊 Dashboard IoT<br/>Visualização Remota"]
    end

    SENSOR --> MCU
    MCU --> LED
    POWER --> SENSOR
    POWER --> MCU
    POWER --> LED
    MCU --> BLE
    MCU --> WIFI
    BLE -.-> MOBILE
    WIFI -.-> MQTT
    MQTT -.-> CLOUD

    style HARDWARE fill:#FFF3E0,stroke:#E65100,stroke-width:2px
    style COMM fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style APP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style MCU fill:#FFEBEE,stroke:#C62828,stroke-width:3px
```

*Figura 1: Arquitetura em Camadas do Sistema TempAlert IoT*

### Descrição dos Componentes

#### Camada de Hardware

| Componente | Descrição |
|---|---|
| **Sensor de Temperatura** | Responsável pela aquisição da temperatura ambiente. Opções de baixo custo incluem LM35 (analógico), DHT22 (digital com umidade) e DS18B20 (digital vedado). A escolha depende dos requisitos específicos de precisão e ambiente de aplicação. |
| **ESP32** | Microcontrolador principal que executa a lógica do sistema. Possui conectividade Wi-Fi e Bluetooth integradas, baixo consumo e amplo suporte na comunidade. Realiza a leitura do sensor, processamento dos dados, controle do atuador e gerenciamento das comunicações. |
| **LED/Matriz de LEDs** | Atuador visual que fornece feedback ao usuário. Pode ser implementado como LED único (simples), LED RGB (múltiplas cores) ou matriz de LEDs (informações mais ricas). O acionamento é feito através de portas GPIO do ESP32. |
| **Fonte de Alimentação** | Fornece energia para todos os componentes. Pode ser via USB durante prototipagem ou bateria (Li-Po 18650) para aplicações portáteis. Inclui circuitos de regulação de tensão quando necessário. |

#### Camada de Comunicação

| Componente | Descrição |
|---|---|
| **Bluetooth Low Energy (BLE)** | Interface para comunicação local com dispositivos móveis. Permite configuração do dispositivo (alteração do limiar de temperatura) e leitura em tempo real sem necessidade de infraestrutura de rede. Implementa perfil GATT com serviços personalizados. |
| **Wi-Fi** | Interface para conexão com a internet. Permite integração com plataformas IoT e acesso remoto aos dados. Utiliza protocolos padrão 802.11 b/g/n e suporta WPA2 para segurança. |
| **Protocolo MQTT** | Protocolo de mensagens leve e eficiente para IoT. Utiliza modelo publish/subscribe, ideal para dispositivos com recursos limitados. Opera sobre TCP/IP e pode ser usado com ou sem TLS. |

#### Camada de Aplicação

| Componente | Descrição |
|---|---|
| **Aplicativo Mobile** | Interface para usuários configurarem e monitorarem o dispositivo localmente via BLE. Desenvolvido para Android/iOS, permite alterar limiares, visualizar histórico e receber notificações. |
| **Dashboard IoT** | Plataforma web para visualização remota dos dados. Pode ser implementada com soluções como Node-RED, ThingsBoard ou serviços em nuvem (AWS IoT, Azure IoT Hub). |

### Fluxo de Dados do Sistema

```mermaid
flowchart TD
    INICIO([🟢 Início]) --> INIT["Inicialização do Sistema"]
    INIT --> CONFIG["Configura GPIOs<br/>Inicia Comunicações"]
    CONFIG --> LOOP["🔄 <b>Loop Principal</b>"]
    LOOP --> LEITURA["🌡️ Lê Sensor de Temperatura<br/>A cada 1s"]
    LEITURA --> CONVERTE["Converte para °C"]
    CONVERTE --> COMPARA{"Compara com Limiar"}

    COMPARA -->|"T > Limiar"| ALERTA["🔴 Estado: ALERTA"]
    COMPARA -->|"T ≤ Limiar"| NORMAL["🟢 Estado: NORMAL"]

    ALERTA --> LEDV["💡 Acende LED Vermelho"]
    NORMAL --> LEDG["💡 Acende LED Verde"]

    LEDV --> PUBLICA["📤 Publica Dados"]
    LEDG --> PUBLICA

    PUBLICA --> BLEC{"📶 Cliente BLE<br/>Conectado?"}
    PUBLICA --> WIFIC{"🌐 Wi-Fi<br/>Conectado?"}

    BLEC -->|Sim| ENVIA_BLE["Notifica App Mobile"]
    BLEC -->|Não| LOOP

    WIFIC -->|Sim| MQTT_PUB["Publica via MQTT"]
    WIFIC -->|Não| LOOP

    ENVIA_BLE --> LOOP
    MQTT_PUB --> DASHBOARD["📊 Atualiza Dashboard"]
    DASHBOARD --> LOOP

    style ALERTA fill:#FFCDD2,stroke:#C62828
    style NORMAL fill:#C8E6C9,stroke:#2E7D32
    style LOOP fill:#BBDEFB,stroke:#1565C0,stroke-width:3px
    style COMPARA fill:#FFF9C4,stroke:#F9A825
```

*Figura 2: Fluxo de Dados do Sistema*

---

## Parte 2: Requisitos do Sistema

### Introdução aos Requisitos

Os requisitos do sistema TempAlert IoT foram organizados em duas categorias principais:

- **Requisitos Funcionais (RF)**: Descrevem as funcionalidades que o sistema deve implementar, ou seja, o que o sistema deve fazer.
- **Requisitos Não-Funcionais (RNF)**: Descrevem as características de qualidade do sistema, ou seja, como o sistema deve se comportar.

Cada requisito é apresentado com sua descrição, prioridade e um diagrama ilustrativo para melhor compreensão.

---

### Requisitos Funcionais

#### RF01 — Aquisição de Temperatura

| Campo | Valor |
|---|---|
| **ID** | RF01 |
| **Nome** | Aquisição de Temperatura |
| **Descrição** | O sistema deve ser capaz de ler a temperatura de um sensor conectado a uma porta GPIO do ESP32 em intervalos regulares de 1 segundo |
| **Prioridade** | Alta |
| **Fonte** | Sensor de Temperatura |

```mermaid
stateDiagram-v2
    [*] --> ConfigurarGPIO
    ConfigurarGPIO --> IniciarProtocolo
    IniciarProtocolo --> Aguardar1s

    state "🔄 Ciclo de Leitura" as ciclo {
        Aguardar1s --> LerSensor
        LerSensor --> ConverterParaC : Dados brutos
        ConverterParaC --> ValidarLeitura

        state ValidarLeitura <<choice>>
        ValidarLeitura --> FaixaOK : Válido (0°C a 100°C)
        ValidarLeitura --> Erro : Inválido (fora da faixa)

        FaixaOK --> ArmazenarValor
        Erro --> RegistrarErro

        ArmazenarValor --> Aguardar1s
        RegistrarErro --> Aguardar1s
    }
```

*Figura 3: Diagrama de Estados — Aquisição de Temperatura*

---

#### RF02 — Lógica de Controle com Limiar

| Campo | Valor |
|---|---|
| **ID** | RF02 |
| **Nome** | Lógica de Controle com Limiar |
| **Descrição** | O sistema deve comparar a temperatura lida com um limiar configurável (default = 37.0°C) e permitir a alteração deste limiar via BLE ou MQTT |
| **Prioridade** | Alta |
| **Fonte** | Microcontrolador ESP32 |

```mermaid
flowchart TD
    subgraph CONFIG["⚙️ Configuração do Limiar"]
        BLE_W["📶 BLE: Escrita<br/>Característica"] --> ATUALIZA["Atualizar Variável L"]
        MQTT_W["📨 MQTT: Tópico<br/>limiar/set"] --> ATUALIZA
        ATUALIZA --> PERSISTE["💾 Persistir em<br/>Preferences/NVS"]
    end

    subgraph PROC["🔄 Processamento Principal"]
        TEMP["🌡️ Temperatura Atual<br/>T °C"] --> COMPARA{"Comparar<br/>T > L ?"}
        LIMIAR["📏 Limiar L °C<br/>Default: 37°C"] --> COMPARA
        COMPARA -->|"Sim"| ALERTA["🔴 Estado: ALERTA"]
        COMPARA -->|"Não"| NORMAL["🟢 Estado: NORMAL"]
        ALERTA --> LEDV["💡 Comando: LED Vermelho"]
        NORMAL --> LEDG["💡 Comando: LED Verde"]
    end

    PERSISTE -.->|"Atualiza"| LIMIAR

    style CONFIG fill:#E3F2FD,stroke:#1565C0
    style PROC fill:#FFF3E0,stroke:#E65100
    style ALERTA fill:#FFCDD2,stroke:#C62828
    style NORMAL fill:#C8E6C9,stroke:#2E7D32
    style COMPARA fill:#FFF9C4,stroke:#F9A825
```

*Figura 4: Diagrama de Fluxo — Lógica de Controle*

---

#### RF03 — Atuação Visual

| Campo | Valor |
|---|---|
| **ID** | RF03 |
| **Nome** | Atuação Visual |
| **Descrição** | O sistema deve acionar LEDs para indicar visualmente o estado da temperatura, com diferentes padrões para diferentes faixas |
| **Prioridade** | Alta |
| **Fonte** | LED / Matriz de LEDs |

```mermaid
flowchart TD
    FAIXAS["🌡️ <b>Faixas de Temperatura</b>"] --> F1["T < 35°C"]
    FAIXAS --> F2["35°C ≤ T ≤ 37°C"]
    FAIXAS --> F3["37°C < T ≤ 40°C"]
    FAIXAS --> F4["T > 40°C"]

    F1 --> A1["🟢 LED Verde<br/>Aceso Contínuo<br/>GPIO 2 = HIGH"]
    F2 --> A2["🟡 LED Amarelo<br/>Aceso Contínuo<br/>GPIO 4 = HIGH"]
    F3 --> A3["🔴 LED Vermelho<br/>Piscando 1Hz<br/>GPIO 5 = PWM"]
    F4 --> A4["🔴 LED Vermelho<br/>Piscando 5Hz<br/>GPIO 5 = PWM"]

    style F1 fill:#C8E6C9,stroke:#2E7D32
    style F2 fill:#FFF9C4,stroke:#F9A825
    style F3 fill:#FFCDD2,stroke:#C62828
    style F4 fill:#EF9A9A,stroke:#B71C1C
    style A1 fill:#A5D6A7,stroke:#1B5E20
    style A2 fill:#FFF176,stroke:#F57F17
    style A3 fill:#EF9A9A,stroke:#C62828
    style A4 fill:#E57373,stroke:#B71C1C
```

**Tabela Verdade — Acionamento dos LEDs:**

| Estado | GPIO2 (Verde) | GPIO4 (Amarelo) | GPIO5 (Vermelho) |
|---|:---:|:---:|:---:|
| Normal | 1 | 0 | 0 |
| Atenção | 0 | 1 | 0 |
| Alerta | 0 | 0 | 1 (1Hz) |
| Crítico | 0 | 0 | 1 (5Hz) |

*Figura 5: Diagrama de Atuação Visual Multi-Estado*

---

#### RF04 — Interface Bluetooth Low Energy

| Campo | Valor |
|---|---|
| **ID** | RF04 |
| **Nome** | Interface Bluetooth Low Energy |
| **Descrição** | O sistema deve implementar um servidor BLE GATT para permitir configuração local e monitoramento via aplicativo mobile |
| **Prioridade** | Média |
| **Fonte** | Comunicação BLE |

```mermaid
flowchart LR
    subgraph DEVICE["📟 Servidor BLE — TempAlert"]
        SERVICE["Serviço: TempAlert<br/>UUID: 1234-5678-90AB-CDEF"]
        C1["📖 Temperatura<br/>UUID: 1111<br/>READ, NOTIFY"]
        C2["✏️ Limiar<br/>UUID: 2222<br/>READ, WRITE"]
        C3["ℹ️ Status<br/>UUID: 3333<br/>READ"]
        SERVICE --> C1
        SERVICE --> C2
        SERVICE --> C3
    end

    subgraph MOBILE["📱 Aplicativo Mobile"]
        SCAN["Escaneia dispositivos"]
        CONNECT["Conecta ao TempAlert"]
        SUBS["Assina notificações"]
        READ["Lê temperatura atual"]
        WRITE["Escreve novo limiar"]
        SCAN --> CONNECT --> SUBS --> READ --> WRITE
    end

    SERVICE <=="📶 BLE GATT"==> SCAN

    style DEVICE fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style MOBILE fill:#FFF3E0,stroke:#E65100,stroke-width:2px
```

*Figura 6: Diagrama — Interface Bluetooth Low Energy*

---

#### RF05 — Integração MQTT

| Campo | Valor |
|---|---|
| **ID** | RF05 |
| **Nome** | Integração MQTT |
| **Descrição** | O sistema deve publicar dados de temperatura e receber comandos via protocolo MQTT quando conectado ao Wi-Fi |
| **Prioridade** | Média |
| **Fonte** | Comunicação Wi-Fi |

```mermaid
flowchart TD
    TOPICOS["📨 <b>Tópicos MQTT</b>"] --> T1["tempalert/+/temperatura<br/>📤 Publicação de leituras"]
    TOPICOS --> T2["tempalert/+/status<br/>📤 Publicação de estado"]
    TOPICOS --> T3["tempalert/+/limiar/set<br/>📥 Assinatura para comandos"]
    T3 --> T4["tempalert/+/limiar/confirm<br/>📤 Confirmação de alteração"]

    T1 -.-> P1["<code>{<br/>  device_id: tempalert_01,<br/>  temperatura: 36.5,<br/>  unidade: C,<br/>  timestamp: 123456789<br/>}</code>"]

    T3 -.-> P2["<code>{<br/>  comando: set_limiar,<br/>  valor: 38.0<br/>}</code>"]

    style TOPICOS fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style T1 fill:#C8E6C9,stroke:#2E7D32
    style T2 fill:#C8E6C9,stroke:#2E7D32
    style T3 fill:#FFCDD2,stroke:#C62828
    style T4 fill:#C8E6C9,stroke:#2E7D32
    style P1 fill:#F5F5F5,stroke:#9E9E9E
    style P2 fill:#F5F5F5,stroke:#9E9E9E
```

*Figura 7: Diagrama de Tópicos e Mensagens MQTT*

---

### Requisitos Não-Funcionais

#### RNF01 — Desempenho

| Campo | Valor |
|---|---|
| **ID** | RNF01 |
| **Nome** | Desempenho do Sistema |
| **Descrição** | O sistema deve garantir tempos de resposta adequados e uso eficiente de recursos |
| **Prioridade** | Alta |

```mermaid
pie title Distribuição Temporal do Ciclo de Processamento
    "Leitura do Sensor (50%)" : 50
    "Processamento (30%)" : 30
    "Comunicação (20%)" : 20
```

**Métricas de Desempenho:**

| Métrica | Valor Máximo |
|---|---|
| Tempo de leitura do sensor | < 50ms |
| Processamento da lógica | < 10ms |
| Latência de publicação MQTT | < 200ms |
| Ciclo completo | < 1000ms |

*Figura 8: Distribuição de Recursos e Métricas de Desempenho*

---

#### RNF02 — Confiabilidade

| Campo | Valor |
|---|---|
| **ID** | RNF02 |
| **Nome** | Confiabilidade |
| **Descrição** | O sistema deve operar de forma contínua e se recuperar automaticamente de falhas |
| **Prioridade** | Alta |

```mermaid
stateDiagram-v2
    [*] --> OperacaoNormal

    state "🟢 Operação Normal" as OperacaoNormal

    state "⚠️ Falha Wi-Fi" as FalhaWiFi {
        TentativasReconexao --> ModoOffline : 3 tentativas falhas
        ModoOffline : Operação Local
    }

    state "⚠️ Falha Sensor" as FalhaSensor {
        ResetSensor --> ModoSeguro : Reset falhou
        ModoSeguro : Usa último valor válido
    }

    state "🔴 Watchdog" as Watchdog {
        MonitoraTimeout : Timeout 10s
        MonitoraTimeout --> ReiniciaSistema
    }

    OperacaoNormal --> FalhaWiFi : WiFi Offline
    OperacaoNormal --> FalhaSensor : Leitura Inválida
    OperacaoNormal --> Watchdog : Sem resposta

    FalhaWiFi --> OperacaoNormal : WiFi Restaurado
    FalhaSensor --> OperacaoNormal : Sensor OK
    Watchdog --> OperacaoNormal : Sistema reiniciado
```

*Figura 9: Máquina de Estados — Tratamento de Falhas*

---

#### RNF03 — Consumo de Energia

| Campo | Valor |
|---|---|
| **ID** | RNF03 |
| **Nome** | Consumo de Energia |
| **Descrição** | O sistema deve ser otimizado para baixo consumo quando operando com bateria |
| **Prioridade** | Média |

```mermaid
flowchart TD
    subgraph MODOS["⚡ Modos de Operação do ESP32"]
        ATIVO["🔴 Modo Ativo<br/>≈ 80mA<br/>Leitura + WiFi"]
        LIGHT["🟡 Light Sleep<br/>≈ 10mA<br/>BLE ativo"]
        DEEP["🟢 Deep Sleep<br/>≈ 150µA<br/>Apenas RTC"]
    end

    subgraph CICLO["🔄 Ciclo Otimizado de Energia"]
        DS["💤 Deep Sleep<br/>10s"] --> WAKE["⏰ Wake-up<br/>Leitura Rápida"]
        WAKE --> ALERTA_CHECK{"Alerta?"}
        ALERTA_CHECK -->|"Sim"| LED_ON["💡 LED Alerta<br/>5s"]
        ALERTA_CHECK -->|"Não"| WIFI_ON["🌐 Wi-Fi ON<br/>Envia dados"]
        LED_ON --> WIFI_ON
        WIFI_ON --> DS
    end

    subgraph AUTONOMIA["🔋 Estimativa de Autonomia"]
        CALC["Consumo médio: ≈ 5mA<br/>Bateria 2000mAh: ≈ 400h ≈ <b>16 dias</b>"]
    end

    style MODOS fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style CICLO fill:#FFF3E0,stroke:#E65100,stroke-width:2px
    style AUTONOMIA fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
    style ATIVO fill:#FFCDD2,stroke:#C62828
    style LIGHT fill:#FFF9C4,stroke:#F9A825
    style DEEP fill:#C8E6C9,stroke:#2E7D32
```

*Figura 10: Estratégia de Gerenciamento de Energia*

---

#### RNF04 — Manutenibilidade

| Campo | Valor |
|---|---|
| **ID** | RNF04 |
| **Nome** | Manutenibilidade |
| **Descrição** | O firmware deve ser desenvolvido de forma modular, bem documentado e fácil de manter |
| **Prioridade** | Média |

```mermaid
flowchart TD
    ROOT["📁 projeto_tempalert/"] --> SRC["📂 src/"]
    ROOT --> LIB["📂 lib/"]
    ROOT --> TEST["📂 test/"]
    ROOT --> README["📄 README.md"]

    SRC --> MAIN["📄 main.cpp"]
    SRC --> SENSOR_DIR["📂 sensor/"]
    SRC --> LED_DIR["📂 led/"]
    SRC --> BLE_DIR["📂 ble/"]
    SRC --> MQTT_DIR["📂 mqtt/"]
    SRC --> CONFIG_DIR["📂 config/"]

    SENSOR_DIR --> SH["sensor.h"]
    SENSOR_DIR --> SC["sensor.cpp"]

    LED_DIR --> LH["led.h"]
    LED_DIR --> LC["led.cpp"]

    BLE_DIR --> BH["ble_service.h"]
    BLE_DIR --> BC["ble_service.cpp"]

    MQTT_DIR --> MH["mqtt_client.h"]
    MQTT_DIR --> MC["mqtt_client.cpp"]

    CONFIG_DIR --> CH["config.h"]
    CONFIG_DIR --> CC["config.cpp"]

    style ROOT fill:#BBDEFB,stroke:#1565C0,stroke-width:2px
    style SRC fill:#C8E6C9,stroke:#2E7D32
    style LIB fill:#FFF9C4,stroke:#F9A825
    style TEST fill:#E1BEE7,stroke:#7B1FA2
```

*Figura 11: Estrutura Organizacional do Código*

---

#### RNF05 — Segurança

| Campo | Valor |
|---|---|
| **ID** | RNF05 |
| **Nome** | Segurança |
| **Descrição** | O sistema deve proteger credenciais e comunicações contra acessos não autorizados |
| **Prioridade** | Média |

```mermaid
flowchart TD
    subgraph STORAGE["🔒 Armazenamento Seguro"]
        WIFI_CRED["Wi-Fi<br/>SSID/Senha"]
        MQTT_CRED["MQTT<br/>User/Password"]
        CERTS["Certificados<br/>TLS"]
    end

    subgraph PROTECT["🛡️ Métodos de Proteção"]
        PREF["Preferences<br/>NVS"]
        FLASH["Flash<br/>Encryption"]
        BOOT["Secure<br/>Boot"]
    end

    subgraph COMM["📡 Comunicação Segura"]
        WPA2["Wi-Fi<br/>WPA2"]
        TLS["MQTT<br/>over TLS"]
    end

    WIFI_CRED --> PREF
    MQTT_CRED --> FLASH
    CERTS --> BOOT

    PREF --> WPA2
    FLASH --> TLS
    BOOT --> TLS

    style STORAGE fill:#E3F2FD,stroke:#1565C0,stroke-width:2px
    style PROTECT fill:#FFF3E0,stroke:#E65100,stroke-width:2px
    style COMM fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px
```

*Figura 12: Arquitetura de Segurança do Sistema*

---

### Matriz de Rastreabilidade

A matriz abaixo relaciona cada requisito com os componentes do sistema que são impactados:

| Requisito | Sensor | ESP32 | LED | BLE | Wi-Fi |
|---|:---:|:---:|:---:|:---:|:---:|
| RF01 — Aquisição | ✅ | ✅ | | | |
| RF02 — Lógica | | ✅ | | | |
| RF03 — Atuação | | ✅ | ✅ | | |
| RF04 — BLE | | ✅ | | ✅ | |
| RF05 — MQTT | | ✅ | | | ✅ |
| RNF01 — Desempenho | ✅ | ✅ | ✅ | ✅ | ✅ |
| RNF02 — Confiabilidade | ✅ | ✅ | ✅ | ✅ | ✅ |
| RNF03 — Consumo | ✅ | ✅ | ✅ | ✅ | ✅ |
| RNF04 — Código | ✅ | ✅ | ✅ | ✅ | ✅ |
| RNF05 — Segurança | | ✅ | | ✅ | ✅ |

---

## Conclusão

O sistema TempAlert IoT apresentado neste documento atende plenamente aos objetivos propostos:

- **Arquitetura modular e escalável** que permite desde uma implementação básica até uma solução completa com conectividade IoT
- **Requisitos funcionais bem definidos** cobrindo aquisição, processamento, atuação e comunicação
- **Requisitos não-funcionais abrangentes** garantindo desempenho, confiabilidade e segurança
- **Implementação viável em ESP32** com componentes de baixo custo e amplamente disponíveis

O sistema foi projetado considerando as melhores práticas de engenharia de software embarcado e IoT, resultando em uma solução robusta, de fácil manutenção e com grande potencial de evolução.

---

*Recife/PE, 21 de fevereiro de 2026*
