# hubmarketplace
Um hub de marketplaces.
# 📋 **Documentação Técnica do Projeto: Hub de Marketplace Multitenant**

## 📌 **Sumário Executivo**

### **Especificações Técnicas**
```
✅ PHP: 8.4 (strict_types=1)
✅ Yii2 Framework: 2.0.53
✅ Banco de Dados: MariaDB 10.11+ (Multitenant)
✅ Arquitetura: Schema-per-tenant com tabelas globais
✅ Auditoria: Sistema completo de rastreamento
✅ Error Handling: Logs centralizados com tratamento
✅ Suporte: Sistema integrado de comunicação
```

### **Princípios de Design**
1. **Isolamento Total**: Nenhuma empresa acessa dados de outra
2. **Auditoria Completa**: Todas as ações são registradas
3. **Tipagem Forte**: PHP 8.4 com tipos explícitos
4. **Resiliência**: Tratamento de erros em todas as operações
5. **Manutenibilidade**: Código documentado e padronizado

---

## **1. ESTRUTURA DO BANCO DE DADOS**

### **1.1 Modelo de Dados Multitenant**

#### **Banco de Dados Global (`global_db`)**
```
📂 GLOBAL_DB (Banco compartilhado)
├── 📄 tbempresas              # Registro de todas as empresas
├── 📄 tbusuarios              # Usuários globais (login único)
├── 📄 tbauditoria             # Logs de auditoria de todas empresas
├── 📄 tberros                 # Erros de todas empresas
├── 📄 tbsuporte_tickets       # Tickets de suporte
├── 📄 tbplanos                # Planos disponíveis
└── 📄 tbconfiguracoes_sistema # Configurações gerais
```

#### **Esquema por Empresa (`empresa_{uuid}`)**
```
📂 EMPRESA_ABC123 (Schema isolado)
├── 📄 tbprodutos              # Produtos da empresa
├── 📄 tbvariacoes             # Variações de produtos
├── 📄 tbmarketplaces          # Configurações de marketplaces
├── 📄 tbanuncios              # Anúncios publicados
├── 📄 tbpedidos               # Pedidos recebidos
├── 📄 tbestoque_movimentacoes # Movimentações de estoque
├── 📄 tbcategorias            # Categorias da empresa
├── 📄 tbmapeamento_categorias # Mapeamento de categorias
├── 📄 tbmapeamento_atributos  # Mapeamento de atributos
├── 📄 tbintegracao_logs       # Logs de integração
├── 📄 tbfretes_config         # Configurações de frete
└── 📄 tbwebhooks              # Webhooks registrados
```

### **1.2 Convenções de Nomenclatura**

#### **Para Tabelas:**
```sql
-- Padrão: tb{nome_da_entidade_no_plural}
tbprodutos        -- ✅ Correto
tb_productos      -- ❌ Incorreto (inglês)
produtos          -- ❌ Incorreto (falta prefixo)
tb_produto        -- ❌ Incorreto (singular)
```

#### **Para Colunas:**
```sql
-- Chave Primária
id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT

-- Chave Estrangeira
id_empresa BIGINT UNSIGNED NOT NULL
id_produto BIGINT UNSIGNED NOT NULL
id_marketplace BIGINT UNSIGNED NOT NULL

-- Timestamps padrão
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
deleted_at TIMESTAMP NULL

-- Usuário que realizou a ação
created_by BIGINT UNSIGNED NULL
updated_by BIGINT UNSIGNED NULL
```

### **1.3 Esquema Detalhado das Tabelas**

#### **Tabela Global: `tbempresas`**
```sql
COLUNAS PRINCIPAIS:
• id (PK)
• uuid (CHAR(36), UNIQUE)                -- Identificador único universal
• cnpj (VARCHAR(18), UNIQUE)             -- CNPJ da empresa
• razao_social (VARCHAR(255))
• nome_fantasia (VARCHAR(255))
• email_contato (VARCHAR(255))
• telefone (VARCHAR(20))
• status ENUM('ativo','inativo','suspenso','pendente')
• id_plano (FK para tbplanos)
• data_cadastro (DATETIME)
• data_renovacao (DATETIME)
• limites_json JSON                      -- Limites do plano
• config_json JSON                       -- Configurações específicas
• created_at, updated_at, deleted_at
```

#### **Tabela Global: `tbauditoria`**
```sql
COLUNAS PRINCIPAIS:
• id (PK)
• id_empresa (FK para tbempresas)       -- Empresa que realizou a ação
• id_usuario (FK para tbusuarios)       -- Usuário que realizou a ação
• tipo_acao ENUM('login','logout','create','read','update','delete','access','error','system')
• modulo VARCHAR(50)                     -- Módulo do sistema
• entidade VARCHAR(50)                   -- Tabela/entidade afetada
• id_entidade BIGINT UNSIGNED            -- ID do registro afetado
• ip_address VARCHAR(45)
• user_agent TEXT
• dados_antes JSON                      -- Estado anterior (para updates)
• dados_depois JSON                     -- Estado posterior (para updates)
• mensagem TEXT                         -- Descrição da ação
• nivel_severidade ENUM('info','warning','error','critical')
• created_at
```

#### **Tabela por Tenant: `tbprodutos`**
```sql
COLUNAS PRINCIPAIS:
• id (PK)
• id_empresa (FK para tbempresas)       -- Vinculação com empresa
• sku VARCHAR(100) UNIQUE               -- SKU único por empresa
• nome VARCHAR(255)
• descricao TEXT
• status ENUM('ativo','inativo','rascunho')
• peso DECIMAL(10,3)
• dimensoes JSON                        -- {comprimento, largura, altura}
• preco_custo DECIMAL(15,2)
• preco_venda DECIMAL(15,2)
• estoque_atual INT
• estoque_minimo INT
• tags JSON
• atributos JSON                        -- Atributos específicos do produto
• imagens JSON                          -- Array de URLs de imagens
• id_categoria BIGINT UNSIGNED
• created_at, updated_at, deleted_at
• created_by, updated_by
```

#### **Tabela por Tenant: `tbmarketplaces`**
```sql
COLUNAS PRINCIPAIS:
• id (PK)
• id_empresa (FK para tbempresas)
• codigo VARCHAR(50)                    -- 'mercadolivre', 'shopee', etc.
• nome VARCHAR(100)
• status ENUM('ativo','inativo','pendente','erro')
• config_api JSON                       -- Credenciais criptografadas
• config_anuncio JSON                   -- Configurações de anúncio
• limite_diario INT                     -- Limite de requisições/dia
• webhook_url VARCHAR(500)              -- URL para webhooks
• ultima_sincronizacao DATETIME
• proxima_sincronizacao DATETIME
• created_at, updated_at, deleted_at
• created_by
```

---

## **2. ARQUITETURA DO SISTEMA**

### **2.1 Diagrama de Componentes**

```
┌─────────────────────────────────────────────────────────────┐
│                     CAMADA DE APRESENTAÇÃO                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Yii2 Application (v2.0.53)              │  │
│  │  • Bootstrap Multitenant                           │  │
│  │  • Tenant Resolver (Subdomínio/Header)             │  │
│  │  • Contexto do Tenant                              │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                     CAMADA DE APLICAÇÃO                     │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐  │
│  │ Controllers│ │   Models  │ │  Services │ │ Components │  │
│  │ Tenant-Aware│ TenantScope│ │Business   │ │Reusable   │  │
│  │            │ │           │ │ Logic     │ │           │  │
│  └───────────┘ └───────────┘ └───────────┘ └───────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                     CAMADA DE DOMÍNIO                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                 Domain Entities                      │  │
│  │  • Produto                                        │  │
│  │  • Anuncio                                        │  │
│  │  • Marketplace                                    │  │
│  │  • Pedido                                         │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                     CAMADA DE INFRAESTRUTURA                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │
│  │  MariaDB │ │  Redis   │ │ RabbitMQ │ │   APIs   │    │
│  │ Global + │ │   Cache  │ │  Queues  │ │External  │    │
│  │  Tenant  │ │          │ │          │ │          │    │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### **2.2 Estrutura de Diretórios**

```
📁 yii2-marketplace-hub/
├── 📁 backend/                          # Aplicação principal
│   ├── 📁 config/                       # Configurações
│   │   ├── 📄 main.php                  # Config global
│   │   ├── 📄 db.php                    # Conexões DB (global + tenant)
│   │   ├── 📄 params.php                # Parâmetros do sistema
│   │   ├── 📄 components.php            # Componentes registrados
│   │   └── 📁 tenant/                   # Configs por tenant
│   │       └── 📄 default.php           # Config padrão por tenant
│   ├── 📁 components/                   # Componentes reutilizáveis
│   │   ├── 📄 TenantManager.php         # Gerenciador de tenants
│   │   ├── 📄 Auditor.php               # Sistema de auditoria
│   │   ├── 📄 ErrorHandler.php          # Tratamento de erros
│   │   ├── 📄 SupportSystem.php         # Sistema de suporte
│   │   ├── 📄 ApiClient.php             # Cliente para APIs externas
│   │   └── 📁 marketplace/              # Adaptadores de marketplace
│   │       ├── 📄 MercadoLivreAdapter.php
│   │       ├── 📄 ShopeeAdapter.php
│   │       └── 📄 BaseMarketplaceAdapter.php
│   ├── 📁 models/                       # Modelos de dados
│   │   ├── 📁 global/                   # Models globais
│   │   │   ├── 📄 Empresa.php
│   │   │   ├── 📄 Usuario.php
│   │   │   ├── 📄 Auditoria.php
│   │   │   ├── 📄 Erro.php
│   │   │   └── 📄 SuporteTicket.php
│   │   └── 📁 tenant/                   # Models por tenant
│   │       ├── 📄 Produto.php
│   │       ├── 📄 Variacao.php
│   │       ├── 📄 Marketplace.php
│   │       ├── 📄 Anuncio.php
│   │       ├── 📄 Pedido.php
│   │       └── 📄 BaseModel.php         # Model base com auditoria
│   ├── 📁 controllers/                  # Controladores
│   │   ├── 📁 tenant/                   # Controladores por tenant
│   │   │   ├── 📄 SiteController.php    # Dashboard
│   │   │   ├── 📄 ProdutoController.php
│   │   │   ├── 📄 AnuncioController.php
│   │   │   ├── 📄 MarketplaceController.php
│   │   │   └── 📄 PedidoController.php
│   │   └── 📁 global/                   # Controladores globais
│   │       ├── 📄 EmpresaController.php
│   │       ├── 📄 SuporteController.php
│   │       └── 📄 ErroController.php    # Para equipe de devs
│   ├── 📁 services/                     # Serviços de negócio
│   │   ├── 📄 ProdutoService.php
│   │   ├── 📄 EstoqueService.php
│   │   ├── 📄 IntegracaoService.php
│   │   ├── 📄 SincronizacaoService.php
│   │   └── 📄 FreteService.php
│   ├── 📁 behaviors/                    # Behaviors do Yii2
│   │   ├── 📄 AuditarBehavior.php       # Behavior de auditoria automática
│   │   ├── 📄 TenantScopeBehavior.php   # Scope automático por tenant
│   │   └── 📄 SoftDeleteBehavior.php    # Soft delete
│   ├── 📁 traits/                       # Traits reutilizáveis
│   │   ├── 📄 ErrorHandlerTrait.php     # Tratamento de erros padronizado
│   │   ├── 📄 AuditoriaTrait.php        # Métodos de auditoria
│   │   └── 📄 TenantTrait.php           # Métodos relacionados a tenant
│   └── 📁 views/                        # Views da aplicação
├── 📁 console/                          # Comandos CLI
│   ├── 📁 migrations/                   # Migrations do banco
│   │   ├── 📁 global/                   # Migrations globais
│   │   └── 📁 tenant/                   # Migrations por tenant (template)
│   └── 📁 controllers/                  # Controladores CLI
│       ├── 📄 TenantController.php      # Gerenciamento de tenants
│       ├── 📄 SincronizacaoController.php
│       └── 📄 ManutencaoController.php
├── 📁 web/                              # Assets e entry point
│   ├── 📁 assets/                       # CSS, JS, imagens
│   ├── 📁 uploads/                      # Uploads por tenant
│   └── 📄 index.php                     # Entry point
├── 📁 runtime/                          # Runtime files
│   ├── 📁 logs/                         # Logs por tenant
│   ├── 📁 cache/                        # Cache por tenant
│   └── 📁 sessions/                     # Sessões
├── 📁 tests/                            # Testes
│   ├── 📁 unit/                         # Testes unitários
│   ├── 📁 functional/                   # Testes funcionais
│   └── 📁 acceptance/                   # Testes de aceitação
├── 📁 vendor/                           # Dependências do Composer
├── 📄 .env.example                      # Variáveis de ambiente
├── 📄 docker-compose.yml                # Configuração Docker
├── 📄 composer.json                     # Dependências PHP
├── 📄 yii                               # Executável Yii2
└── 📄 README.md                         # Documentação do projeto
```

### **2.3 Fluxo de Identificação do Tenant**

```
1. REQUISIÇÃO CHEGA
   ↓
2. DETECTAR TENANT
   • Por subdomínio: empresa.dominio.com
   • Por header: X-Tenant-ID: {uuid}
   • Por parâmetro: ?tenant={uuid}
   ↓
3. VALIDAR TENANT
   • Verificar se existe em tbempresas
   • Verificar se status = 'ativo'
   • Verificar plano/limites
   ↓
4. CONFIGURAR CONTEXTO
   • Definir conexão DB do tenant
   • Configurar paths de upload
   • Inicializar componentes específicos
   ↓
5. PROCESSAR REQUISIÇÃO
   • Aplicar TenantScope automaticamente
   • Registrar auditoria
   • Tratar erros
```

---

## **3. SISTEMA DE AUDITORIA**

### **3.1 O Que é Auditado**

#### **Eventos de Autenticação:**
- Login bem-sucedido/falho
- Logout
- Alteração de senha
- Token de acesso gerado/revogado

#### **Eventos de Acesso:**
- Acesso a qualquer tela/módulo
- Tentativa de acesso não autorizado
- Download de relatórios/arquivos

#### **Eventos de Dados:**
- CREATE: Criação de qualquer registro
- READ: Acesso a dados sensíveis
- UPDATE: Alteração de qualquer campo (com antes/depois)
- DELETE: Exclusões (soft/hard)
- RESTORE: Restauração de registros

#### **Eventos do Sistema:**
- Erros e exceções
- Sincronizações com marketplaces
- Processamentos em fila
- Webhooks recebidos

### **3.2 Estrutura do Registro de Auditoria**

```sql
EXEMPLO DE REGISTRO:
id: 12345
id_empresa: 100
id_usuario: 500
tipo_acao: 'update'
modulo: 'produtos'
entidade: 'tbprodutos'
id_entidade: 789
ip_address: '192.168.1.100'
user_agent: 'Mozilla/5.0...'
dados_antes: {"preco_venda": "99.90", "estoque": 50}
dados_depois: {"preco_venda": "109.90", "estoque": 45}
mensagem: 'Produto XYZ atualizado'
nivel_severidade: 'info'
created_at: '2024-01-15 14:30:25'
```

### **3.3 Regras de Retenção**
- **Logs de autenticação**: 1 ano
- **Logs de operações**: 6 meses
- **Logs de sistema/erros**: 2 anos
- **Backups completos**: Mensais por 7 anos

---

## **4. TRATAMENTO DE ERROS**

### **4.1 Estratégia de Tratamento**

#### **Nível 1: Try-Catch em Todos os Métodos Públicos**
```php
// EXEMPLO DE PADRÃO
public function criarProduto(array $dados): array
{
    try {
        // Validações
        // Lógica de negócio
        // Persistência
        // Auditoria
        
        return ['success' => true, 'data' => $produto];
        
    } catch (ValidacaoException $e) {
        // Erro de validação (retornar ao usuário)
        return ['success' => false, 'error' => $e->getMensagemUsuario()];
        
    } catch (\Throwable $e) {
        // Erro não esperado (logar e notificar)
        $this->logErro($e, __METHOD__, $dados);
        return ['success' => false, 'error' => 'Erro interno. Suporte notificado.'];
    }
}
```

#### **Nível 2: ErrorHandler Global**
- Captura todos os erros não tratados
- Registra em `tberros` com contexto completo
- Envia notificação para equipe de devs
- Exibe mensagem amigável ao usuário

#### **Nível 3: Monitoramento Proativo**
- Dashboard de erros em tempo real
- Alertas por email/telegram para erros críticos
- Estatísticas de erros por módulo/empresa
- SLA de resolução (24h para críticos, 72h para médios)

### **4.2 Estrutura da Tabela `tberros`**

```sql
COLUNAS DE CONTEXTO:
• contexto JSON: {
    "url": "/produtos/criar",
    "method": "POST",
    "params": {...},
    "session": {...},
    "user_id": 123,
    "tenant_id": "abc-123",
    "memory_usage": "128MB",
    "execution_time": "0.45s"
  }

• trace_completo JSON: Stack trace completo
• codigo_erro: "VALIDACAO_001", "INTEGRACAO_ML_500"
• tipo_erro: "validacao", "integracao", "banco_dados", "sistema"

ESTADOS DO ERRO:
• pendente: Erro não analisado
• em_analise: Equipe analisando
• resolvido: Corrigido e testado
• ignorado: Erro conhecido/não crítico

PRIORIDADES:
• critica: Sistema inoperante
• alta: Funcionalidade principal afetada
• media: Funcionalidade secundária afetada
• baixa: Pequenos inconvenientes
```

### **4.3 Mensagens para Usuários vs Logs Técnicos**

| Tipo de Erro | Mensagem para Usuário | Log Técnico |
|--------------|----------------------|-------------|
| **Validação** | "Preço deve ser maior que zero" | `VALIDATION: price <= 0 in Produto::validatePrice()` |
| **Integração API** | "Mercado Livre temporariamente indisponível" | `ML_API_500: Connection timeout after 30s to https://api.mercadolibre.com` |
| **Banco de Dados** | "Sistema temporariamente indisponível" | `DB_CONNECTION: Lost connection to MySQL server at 'reading initial communication packet'` |
| **Permissão** | "Você não tem permissão para esta ação" | `AUTH_DENIED: User 123 lacks permission 'produto.create'` |

---

## **5. SISTEMA DE SUPORTE INTEGRADO**

### **5.1 Arquitetura do Suporte**

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENTE (USUÁRIO)                    │
│  • Botão "Preciso de Ajuda" em todas as telas         │
│  • Modal de criação de ticket                         │
│  • Anexos de screenshots/logs                         │
│  • Histórico de tickets anteriores                    │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                    SISTEMA DE TICKETS                   │
│  ┌─────────────────────────────────────────────────┐  │
│  │          tbsuporte_tickets (Global)             │  │
│  │  • Vinculado a empresa/usuário                 │  │
│  │  • Categorização automática por módulo         │  │
│  │  • Anexos                                      │  │
│  │  • Histórico de mensagens                      │  │
│  │  • Status (aberto, em atendimento, resolvido)  │  │
│  └─────────────────────────────────────────────────┘  │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                    EQUIPE DE SUPORTE                    │
│  • Dashboard de tickets por prioridade                │
│  • Atribuição automática/manual                       │
│  • Templates de resposta                              │
│  • Integração com logs de erro (tberros)              │
│  • Notificações em tempo real                         │
└─────────────────────────────────────────────────────────┘
```

### **5.2 Tabela `tbsuporte_tickets`**

```sql
COLUNAS PRINCIPAIS:
• id (PK)
• id_empresa (FK para tbempresas)
• id_usuario (FK para tbusuarios)        -- Usuário que abriu
• numero_ticket VARCHAR(20) UNIQUE        -- TKT-2024-001-100
• assunto VARCHAR(255)
• descricao TEXT
• modulo VARCHAR(50)                      -- 'produtos', 'anuncios', etc.
• categoria VARCHAR(50)                   -- 'bug', 'duvida', 'melhoria'
• prioridade ENUM('baixa','media','alta','urgente')
• status ENUM('aberto','em_atendimento','aguardando','resolvido','fechado')
• id_atendente (FK para tbusuarios)      -- Atendente designado
• id_erro_relacionado (FK para tberros)  -- Se relacionado a erro do sistema
• tags JSON
• data_abertura DATETIME
• data_ultima_resposta DATETIME
• data_fechamento DATETIME
• satisfacao ENUM('muito_ruim','ruim','regular','bom','excelente')
• created_at, updated_at
```

### **5.3 Tabela `tbsuporte_mensagens`**

```sql
COLUNAS PRINCIPAIS:
• id (PK)
• id_ticket (FK para tbsuporte_tickets)
• id_remetente (FK para tbusuarios)      -- Usuário ou atendente
• tipo_remetente ENUM('usuario','suporte')
• mensagem TEXT
• anexos JSON                           -- [{nome: , url: , tipo: }]
• lido BOOLEAN DEFAULT FALSE
• data_leitura DATETIME
• created_at
```

### **5.4 Fluxo de Atendimento**

```
1. USUÁRIO RELATA PROBLEMA
   ↓
2. TICKET CRIADO AUTOMATICAMENTE
   • Categoria determinada por IA/regras
   • Prioridade calculada (crítico = erro em produção)
   • Vinculado a logs de erro relacionados
   ↓
3. NOTIFICAÇÃO À EQUIPE
   • Canal: Email + Telegram + Dashboard
   • SLA: Urgente (1h), Alta (4h), Média (24h)
   ↓
4. ATENDIMENTO
   • Atribuição manual/automática
   • Consulta a logs relacionados
   • Comunicação via mensagens
   • Acompanhamento de tempo
   ↓
5. RESOLUÇÃO
   • Patch aplicado (se bug)
   • Documentação atualizada
   • Usuário notificado
   • Pesquisa de satisfação
   ↓
6. ANÁLISE PÓS-RESOLUÇÃO
   • Identificação de causas raiz
   • Prevenção de recorrência
   • Melhorias no sistema
```

---

## **6. SEQUÊNCIA DE DESENVOLVIMENTO**

### **Fase 1: Ambiente e Infraestrutura (2 semanas)**
```
SEMANA 1.1: Ambiente de Desenvolvimento
• Docker-compose com PHP 8.4, MariaDB, Redis, RabbitMQ
• Configuração do Yii2 2.0.53
• Estrutura de diretórios inicial
• Scripts de build e deployment

SEMANA 1.2: Banco de Dados Global
• Criar schema global_db
• Implementar tbempresas, tbusuarios, tbauditoria, tberros
• Migrations e seeders básicos
• Backup/restore automatizado
```

### **Fase 2: Sistema Multitenant (3 semanas)**
```
SEMANA 2.1: Tenant Management
• Componente TenantManager
• Tenant Resolver (subdomínio/header)
• Criação automática de schemas
• Isolamento de conexões

SEMANA 2.2: Auditoria Base
• Componente Auditor
• Tabela tbauditoria
• Integração com todos os models
• Behavior de auditoria automática

SEMANA 2.3: Error Handling Base
• ErrorHandler customizado
• Tabela tberros
• Logging centralizado
• Notificações para devs
```

### **Fase 3: Módulo de Produtos (3 semanas)**
```
SEMANA 3.1: Schema do Tenant
• Criar schema tenant_{uuid}
• Tabelas: tbprodutos, tbvariacoes, tbcategorias
• Migrations template para novos tenants

SEMANA 3.2: CRUD de Produtos
• Model Produto com todos os campos
• Controller com try-catch completo
• Views com validações
• Upload de imagens (S3/local)

SEMANA 3.3: Variações e Atributos
• Model Variacao
• Sistema de atributos dinâmicos
• Gestão de estoque por variação
• Preços diferenciados
```

### **Fase 4: Sistema de Suporte (2 semanas)**
```
SEMANA 4.1: Tickets de Suporte
• Tabelas tbsuporte_tickets, tbsuporte_mensagens
• Interface do usuário (botão de ajuda)
• Dashboard do suporte
• Notificações em tempo real

SEMANA 4.2: Integração com Erros
• Vinculação automática tickets-erros
• Categorização por IA/regras
• Templates de resposta
• Métricas de SLA
```

### **Fase 5: Marketplaces - Mercado Livre (3 semanas)**
```
SEMANA 5.1: Integração Base
• Tabela tbmarketplaces
• Sistema de credenciais criptografadas
• OAuth 2.0 para Mercado Livre
• Refresh token automático

SEMANA 5.2: Sincronização de Produtos
• Adaptador MercadoLivreAdapter
• Publicação de produtos
• Atualização de estoque
• Tratamento de erros específicos

SEMANA 5.3: Recebimento de Pedidos
• Webhooks do Mercado Livre
• Processamento de pedidos
• Atualização de estoque
• Logs de integração
```

### **Fase 6: Controle de Estoque (2 semanas)**
```
SEMANA 6.1: Sistema de Estoque
• Tabela tbestoque_movimentacoes
• Reservas automáticas
• Sincronização em tempo real
• Alertas de estoque baixo

SEMANA 6.2: Dashboard e Relatórios
• Dashboard principal por tenant
• Métricas de vendas
• Relatórios de estoque
• Exportação de dados
```

### **Fases 7-10: Outras Integrações (8 semanas)**
```
• Shopee (2 semanas)
• Magalu (1 semana)
• Amazon (2 semanas)
• Americanas/Submarino (1 semana)
• OLX (1 semana)
• Shein (1 semana)
```

### **Fase 11: Sistema de Fretes (2 semanas)**
```
SEMANA 11.1: Integração com Transportadoras
• Tabela tbfretes_config
• APIs: Correios, Jadlog, Total Express
• Cálculo de frete em tempo real
• Geração de etiquetas

SEMANA 11.2: Otimização e Performance
• Cache Redis
• Filas RabbitMQ
• Otimização de queries
• Load testing
```

### **Fase 12: Polimento e Entrega (3 semanas)**
```
SEMANA 12.1: Testes e QA
• Testes unitários
• Testes de integração
• Testes de carga
• Correção de bugs

SEMANA 12.2: Documentação
• Documentação técnica
• Manual do usuário
• API documentation
• Deployment guide

SEMANA 12.3: Go-Live
• Ambiente de produção
• Migração de dados
• Monitoramento
• Suporte pós-implantação
```

---

## **7. PADRÕES DE CODIFICAÇÃO**

### **7.1 Tipagem Forte (PHP 8.4)**
```php
// ✅ CORRETO
public function criarProduto(array $dados): array
{
    // Código com tipos definidos
}

public function atualizarEstoque(int $produtoId, int $quantidade): void
{
    // Método sem retorno
}

// ❌ INCORRETO
function criarProduto($dados)
{
    // Sem tipagem
}
```

### **7.2 Tratamento de Erros Padronizado**
```php
class ProdutoController extends Controller
{
    use ErrorHandlerTrait;
    
    public function actionCriar(): string
    {
        return $this->executarComTratamento(function() {
            // Lógica do controller
            return $this->render('criar');
        }, 'ProdutoController::actionCriar');
    }
}
```

### **7.3 Documentação de Métodos**
```php
/**
 * Cria um novo produto no sistema
 * 
 * @param array $dados Dados do produto
 * @param int $usuarioId ID do usuário que está criando
 * @return array Resultado da operação
 * @throws ValidacaoException Se dados inválidos
 * @throws DatabaseException Se erro no banco
 */
public function criarProduto(array $dados, int $usuarioId): array
{
    // Implementação
}
```

---

## **8. MONITORAMENTO E METRICS**

### **8.1 KPIs do Sistema**
- **Uptime**: 99.9%
- **Tempo de resposta**: < 2s (p95)
- **Erros em produção**: < 0.1% das requisições
- **Tickets de suporte**: Resolução em < 24h (90%)

### **8.2 Dashboard de Monitoramento**
```
📊 DASHBOARD ADMIN (Global)
├── 📈 Status do Sistema
│   ├── Uptime: 99.95%
│   ├── Requisições/min: 1,250
│   └── Tempo resposta médio: 1.2s
├── 🚨 Alertas Ativos
│   ├── Erros críticos: 2
│   ├── Tickets abertos: 15
│   └── Tenants com problemas: 1
├── 👥 Tenants Ativos
│   ├── Total: 85
│   ├── Novos (7d): 12
│   └── Churn rate: 2.3%
└── 🔧 Sistema de Suporte
    ├── Tickets abertos: 15
    ├── Média resposta: 3.2h
    └── Satisfação: 4.5/5
```

---

## **9. EQUIPE E RESPONSABILIDADES**

### **9.1 Composição da Equipe**
```
👨‍💻 Tech Lead (1)
├── Arquitetura do sistema
├── Code reviews
├── Decisões técnicas
└── Coordenação da equipe

👨‍💻 Desenvolvedores Backend (2)
├── Desenvolvimento Yii2
├── Integrações com APIs
├── Banco de dados
└── Sistema de filas

👨‍💻 Desenvolvedor Frontend (1)
├── Interface do usuário
├── Dashboard e relatórios
├── Experiência do usuário
└── Performance frontend

👨‍💻 QA/Testador (1)
├── Testes automatizados
├── Garantia de qualidade
├── Documentação
└── Validação de funcionalidades

👨‍💻 DevOps (0.5 - compartilhado)
├── Infraestrutura
├── Deployments
├── Monitoramento
└── Backup/Recovery

👨‍💻 Product Owner (1)
├── Requisitos do negócio
├── Priorização
├── Comunicação com clientes
└── Validação de funcionalidades
```

### **9.2 Cronograma de Entregas**
```
MÊS 1-2: MVP (Fases 1-3)
• Sistema multitenant funcionando
• Cadastro de produtos básico
• Auditoria e logs
• Suporte básico

MÊS 3-4: Integrações (Fases 4-6)
• Mercado Livre completo
• Controle de estoque
• Dashboard inicial
• Sistema de suporte avançado

MÊS 5-6: Expansão (Fases 7-9)
• 4 novas integrações
• Sistema de fretes
• Otimizações de performance
• Testes completos

MÊS 7-8: Polimento (Fases 10-12)
• Restante das integrações
• Documentação
• Treinamento
• Go-live
```

---

## **10. RISCOS E MITIGAÇÕES**

### **Risco 1: Performance com Múltiplos Tenants**
- **Risco**: Degradação com 100+ tenants ativos
- **Mitigação**: 
  - Cache Redis agressivo
  - Indexação cuidadosa no banco
  - Connection pooling
  - Monitoramento proativo

### **Risco 2: Isolamento de Dados**
- **Risco**: Vazamento de dados entre empresas
- **Mitigação**:
  - Testes automatizados de isolamento
  - TenantScope em todas as queries
  - Revisões de código focadas em segurança
  - Pentests regulares

### **Risco 3: APIs de Marketplace Instáveis**
- **Risco**: Falhas frequentes nas integrações
- **Mitigação**:
  - Circuit breaker pattern
  - Retry com backoff exponencial
  - Cache de respostas
  - Modo offline para operações críticas

### **Risco 4: Volume de Logs de Auditoria**
- **Risco**: Banco de dados muito grande
- **Mitigação**:
  - Retenção por camadas (quente, morno, frio)
  - Arquitetura de logs distribuídos
  - Compressão de dados antigos
  - Políticas de retenção claras

---

## **11. PRÓXIMOS PASSOS IMEDIATOS**

### **Para Iniciar o Desenvolvimento:**

1. **Setup do Ambiente**
   ```
   git clone [repositorio]
   cp .env.example .env
   docker-compose up -d
   composer install
   ./yii migrate/up
   ```

2. **Criar Primeira Empresa (Tenant)**
   ```
   ./yii tenant/create "Minha Empresa" "00.000.000/0001-00"
   ```

3. **Implementar Componente Base**
   - TenantManager
   - Auditor
   - ErrorHandler
   - BaseModel com behaviors

4. **Criar Primeiro Model Tenant**
   - Produto com todos os campos
   - Com behaviors de auditoria
   - Com tratamento de erros

5. **Implementar Dashboard Básico**
   - Login multitenant
   - Dashboard por empresa
   - Menu de navegação

---

## **12. CHECKLIST DE QUALIDADE**

### **Para Cada Funcionalidade:**
- [ ] Tipagem forte em todos os métodos
- [ ] Try-catch com tratamento adequado
- [ ] Auditoria registrada
- [ ] Logs de erro centralizados
- [ ] Testes unitários
- [ ] Documentação do método
- [ ] Validações de entrada
- [ ] Sanitização de saída
- [ ] Verificação de permissões
- [ ] Isolamento por tenant

### **Para Cada Release:**
- [ ] Backup completo do banco
- [ ] Rollback plan testado
- [ ] Performance testing
- [ ] Security scanning
- [ ] User acceptance testing
- [ ] Documentation updated
- [ ] Support team trained
- [ ] Monitoring alerts configured

---

**📅 Data da Documentação**: Janeiro 2024  
**🔄 Próxima Revisão**: A cada 2 semanas durante desenvolvimento  
**📊 Status**: Documentação Técnica Completa  
**🎯 Objetivo**: Guia completo para desenvolvimento do sistema

---

## **ANEXOS**

### **A. Referências Técnicas**
- Documentação Yii2 2.0.53
- PHP 8.4 Migration Guide
- MariaDB 10.11 Best Practices
- OAuth 2.0 Implementation Guide
- Multitenant Architecture Patterns

### **B. APIs dos Marketplaces**
- Mercado Livre Developers
- Shopee Open Platform
- Amazon SP-API
- Magalu Developers
- Integrações Americanas/Submarino

### **C. Ferramentas Recomendadas**
- **Monitoramento**: New Relic / DataDog
- **Logs**: ELK Stack / Graylog
- **APM**: Blackfire / Tideways
- **Security**: SonarQube / Snyk
- **Testing**: PHPUnit / Codeception

### **D. Templates Disponíveis**
- Migration template para novas tabelas
- Model template com auditoria
- Controller template com error handling
- Service template com business logic
- Test template para unit tests

---

*Esta documentação fornece a base completa para desenvolvimento do sistema Hub de Marketplace Multitenant. Todos os componentes estão especificados com detalhes suficientes para início imediato do desenvolvimento.*
