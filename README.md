# IBCT Eventos

![Flutter](https://img.shields.io/badge/Flutter-000000?style=flat-square&logo=flutter&logoColor=54C5F8)
![Firebase](https://img.shields.io/badge/Firebase-000000?style=flat-square&logo=firebase&logoColor=FFCA28)
![Android](https://img.shields.io/badge/Android-000000?style=flat-square&logo=android&logoColor=3DDC84)

Aplicativo de gerenciamento de eventos da Igreja Batista Central de Taguatinga (IBCT), com controle de participantes, ponto de venda (PDV), check-in por QR Code e análise de dados.

> Este é o repositório público de distribuição do aplicativo. O APK mais recente fica na aba **Releases**. O código-fonte do aplicativo não está neste repositório.

## Recursos

### Gestão de eventos

- Criação, edição e arquivamento de eventos
- Dashboard administrativo com busca e filtros
- Painel web para gestão de eventos, vendas e métricas
- Editor de eventos web e suporte a instalação como PWA

### Participantes

- Importação em massa por planilha CSV, arquivo CSV/Excel e Google Forms
- Editor de dados em grade
- Exportação de dados
- Geração de QR Codes para check-in

### Loja e ponto de venda

- Gestão de produtos e estoque por evento
- Processamento de vendas e histórico de transações
- Leitura de QR Code para identificar participantes durante a compra

### Monitoramento e feedback

- Coleta de feedbacks e pesquisas de satisfação
- Gráficos e relatórios de desempenho dos eventos
- Monitoramento de erros com Firebase Crashlytics
- Atualização do aplicativo com progresso em tempo real e opção de download manual

## Tecnologias

- **Flutter** — aplicativo
- **Flutter Riverpod** — gerenciamento de estado
- **GoRouter** — roteamento declarativo
- **Firebase Auth e Firestore** — autenticação e banco de dados
- **Firebase Crashlytics** — monitoramento de erros
- **Google Fonts (Outfit)** — tipografia

## Arquitetura

O aplicativo segue **Clean Architecture**, em três camadas:

- **Domain** — entidades de negócio, interfaces de repositórios e casos de uso
- **Data** — implementações de repositórios, fontes de dados externas e DTOs
- **Presentation** — interface do usuário e gerenciamento de estado com Riverpod

## Estrutura deste repositório

```text
.
├── CHANGELOG.md      # Histórico de versões
├── DISTRIBUTION.md   # Nota de distribuição pública
└── README.md         # Este documento
```

## Status

Versão mais recente registrada no [histórico de versões](CHANGELOG.md): **v1.0.20+21**, de 18/07/2026.
