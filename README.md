[![arckhe-apipxinter — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-apipxinter/public/)

# 🏦 Simulador de API Pix - Banco Inter

Ambiente de simulação completo que reproduz o comportamento da **API Pix do Banco Inter** sem necessidade de conta bancária real.

## 🎯 Características

- ✅ Simulação completa da API Pix do Banco Inter
- ✅ Criação de cobranças Pix dinâmicas com QR Code
- ✅ Geração de payload EMV (Copia e Cola)
- ✅ Sistema de webhook para notificações
- ✅ Interface web amigável
- ✅ Banco de dados SQLite local
- ✅ Simulação de pagamento
- ✅ Liberação de link após pagamento

## 📋 Requisitos

- Node.js 18.x ou superior
- npm ou yarn

## 🚀 Instalação e Uso

### 1. Instalar Dependências

```bash
npm install
```

### 2. Iniciar o Servidor

```bash
npm start
```

O servidor estará disponível em: **http://localhost:3000**

### 3. Acessar a Interface Web

Abra seu navegador e acesse:

```
http://localhost:3000
```

## 🖥️ Interface Web

A interface web permite:

1. **Criar Cobrança** - Preencher formulário com dados da cobrança
2. **Visualizar QR Code** - Ver o QR Code gerado e código copia-e-cola
3. **Simular Pagamento** - Testar o fluxo de pagamento
4. **Link Liberado** - Ver o link final após confirmação

### Fluxo de Uso

1. Preencha o formulário com:
   - ID da Transação (txid)
   - Valor
   - Descrição (opcional)
   - Nome do Pagador (opcional)
   - CPF/CNPJ (opcional)
   - Expiração em segundos (padrão: 3600)
   - Link final para liberação (opcional)

2. Clique em "Criar Cobrança"

3. Será exibido:
   - QR Code gerado
   - Código PIX Copia e Cola
   - Status da cobrança (ATIVA)

4. Clique em "Simular Pagamento"

5. Aguarde processamento e veja:
   - Confirmação de pagamento
   - Link final liberado (se informado)

## 🔌 API Endpoints

### Autenticação

#### `POST /auth/token`
Gera token de acesso (mock)

**Response:**
```json
{
  "access_token": "mock_token_123456",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

### Cobranças

#### `PUT /pix/v2/cob?txid={txid}`
Criar cobrança Pix

**Request:**
```json
{
  "calendario": {
    "expiracao": 3600
  },
  "devedor": {
    "nome": "João Silva",
    "cpf": "12345678900"
  },
  "valor": {
    "original": "29.90"
  },
  "infoAdicionais": [
    {
      "nome": "Descrição",
      "valor": "Pagamento de produto"
    }
  ],
  "link_final": "https://exemplo.com/sucesso"
}
```

**Response:**
```json
{
  "txid": "pedido123",
  "status": "ATIVA",
  "location": "http://localhost:3000/pix/v2/loc/uuid-123",
  "pixCopiaECola": "00020126...",
  "qrCodeImage": "data:image/png;base64,iVBORw0K...",
  "link_final": "https://exemplo.com/sucesso"
}
```

#### `GET /pix/v2/cob/:txid`
Consultar cobrança por txid

#### `GET /pix/v2/loc/:id`
Consultar cobrança por location ID

#### `GET /pix/v2/cob`
Listar todas as cobranças

### Simulação

#### `POST /internal/simulate-pay`
Simular pagamento de uma cobrança

**Request:**
```json
{
  "txid": "pedido123",
  "valor_pago": "29.90"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Pagamento simulado com sucesso",
  "txid": "pedido123",
  "status": "PAGA",
  "valor_pago": "29.90",
  "paid_at": "2025-11-12T11:06:13.000Z",
  "link_final": "https://exemplo.com/sucesso",
  "webhook_triggered": true
}
```

#### `POST /internal/simulate-cancel`
Simular cancelamento de cobrança

**Request:**
```json
{
  "txid": "pedido123"
}
```

### Webhook

#### `POST /webhook/pix`
Receber notificações de webhook

#### `GET /webhook/pix/history`
Ver histórico de webhooks recebidos

## 📁 Estrutura do Projeto

```
apipixinter/
├── data/                      # Banco de dados SQLite
│   └── cobrancas.db
├── doc/                       # Documentação
│   └── Relatorio_Simulador_Pix_BancoInter.md
├── public/                    # Frontend
│   ├── index.html            # Interface web
│   ├── styles.css            # Estilos
│   └── app.js                # Lógica do frontend
├── src/                       # Backend
│   ├── database/
│   │   └── db.js             # Configuração do banco
│   ├── routes/
│   │   ├── pixRoutes.js      # Rotas da API Pix
│   │   └── simulatorRoutes.js # Rotas de simulação
│   ├── services/
│   │   └── pixService.js     # Serviços Pix (QR, payload)
│   └── server.js             # Servidor Express
├── package.json
└── README.md
```

## 🗄️ Banco de Dados

O sistema usa SQLite com a seguinte estrutura:

### Tabela: `cobrancas`

| Campo          | Tipo      | Descrição                    |
|----------------|-----------|------------------------------|
| id             | TEXT      | UUID único                   |
| txid           | TEXT      | ID da transação (único)      |
| valor          | REAL      | Valor da cobrança            |
| status         | TEXT      | ATIVA, PAGA, CANCELADA       |
| descricao      | TEXT      | Descrição da cobrança        |
| nome_pagador   | TEXT      | Nome do pagador              |
| cpf_cnpj       | TEXT      | CPF ou CNPJ                  |
| expiracao      | INTEGER   | Tempo de expiração (seg)     |
| pixCopiaECola  | TEXT      | Payload EMV                  |
| qrCodeBase64   | TEXT      | QR Code em base64            |
| location       | TEXT      | URL da location              |
| link_final     | TEXT      | Link liberado após pagamento |
| created_at     | INTEGER   | Timestamp de criação         |
| paid_at        | INTEGER   | Timestamp de pagamento       |
| updated_at     | INTEGER   | Timestamp de atualização     |

## 🧪 Testando com cURL

### Criar uma cobrança

```bash
curl -X PUT "http://localhost:3000/pix/v2/cob?txid=teste123" \
  -H "Content-Type: application/json" \
  -d '{
    "valor": {"original": "29.90"},
    "calendario": {"expiracao": 3600},
    "devedor": {"nome": "João Silva", "cpf": "12345678900"},
    "infoAdicionais": [{"nome": "Descrição", "valor": "Teste"}],
    "link_final": "https://exemplo.com/sucesso"
  }'
```

### Consultar cobrança

```bash
curl http://localhost:3000/pix/v2/cob/teste123
```

### Simular pagamento

```bash
curl -X POST http://localhost:3000/internal/simulate-pay \
  -H "Content-Type: application/json" \
  -d '{"txid": "teste123", "valor_pago": "29.90"}'
```

## 🔒 Segurança

Este é um **ambiente de simulação** para testes. Recomendações:

- ⚠️ NÃO usar credenciais reais
- ⚠️ NÃO processar pagamentos reais
- ⚠️ Usar valores pequenos para testes (ex: R$ 0,01)
- ⚠️ Proteger com senha se publicado
- ⚠️ Não expor em produção

## 🔄 Migração para API Real

Para usar a API oficial do Banco Inter:

1. Criar conta PJ no Banco Inter
2. Gerar `client_id`, `client_secret` e certificado digital
3. Substituir endpoints mock pelos reais:
   - `https://cdpj.partners.bancointer.com.br`
4. Implementar autenticação OAuth2
5. Configurar webhook real
6. Manter a estrutura de dados existente

## 📝 Status de Cobrança

- **ATIVA** - Cobrança criada e aguardando pagamento
- **PAGA** - Pagamento confirmado
- **CANCELADA** - Cobrança cancelada

## 🎨 Interface

A interface web possui:

- Design responsivo
- Formulário de cadastro intuitivo
- Exibição clara do QR Code
- Código copia-e-cola funcional
- Feedback visual de status
- Notificações toast
- Animações suaves

## 🐛 Debug

Ver logs do servidor:
```bash
npm start
```

Logs incluem:
- Requisições HTTP
- Criação de cobranças
- Simulação de pagamentos
- Disparos de webhook

## 📊 Funcionalidades Implementadas

- [x] Endpoint `/pix/v2/cob?txid=` criado
- [x] Geração de `pixCopiaECola` e QR Base64
- [x] Simulação de pagamento `/internal/simulate-pay`
- [x] Webhook funcional `/webhook/pix`
- [x] Atualização automática de status
- [x] Liberação de `link_final`
- [x] Interface web completa
- [x] Banco de dados SQLite
- [x] Consulta de cobranças
- [x] Histórico de webhooks

## 🤝 Contribuição

Este é um projeto de simulação para testes. Sinta-se livre para:

- Reportar bugs
- Sugerir melhorias
- Fazer fork do projeto
- Adaptar para suas necessidades

## 📄 Licença

ISC

## 👨‍💻 Autor

Projeto criado para simular a API Pix do Banco Inter para fins de desenvolvimento e testes.

---

**⚠️ IMPORTANTE:** Este é um simulador para fins educacionais e de teste. Não processar transações reais.
