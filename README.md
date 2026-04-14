# Banco-de-Dados-na-plataforma-Oracle-OCI
Processo de configuração de uma instância de Banco de Dados na plataforma Oracle OCI.
# Como Criar um Banco de Dados Free na OCI (Oracle Cloud Infrastructure)

Este guia descreve, de forma detalhada, como criar um banco de dados gratuito (Always Free) na Oracle Cloud Infrastructure utilizando o serviço **Autonomous Database**.

---

## 1. Pré-requisitos

Antes de iniciar, você precisa ter:

- Uma conta na Oracle Cloud (Free Tier ou paga)
- Acesso ao painel da OCI
- Um navegador atualizado

Acesse o portal oficial:
https://cloud.oracle.com

---

## 2. Acessar a Oracle Cloud (OCI)

1. Entre no site da Oracle Cloud
2. Faça login com sua conta
3. Após o login, você será direcionado ao painel principal (Console da OCI)

---

## 3. Navegar até o Autonomous Database

No menu lateral do console:

1. Clique no ícone de menu (☰)
2. Acesse:
   **Oracle Database → Autonomous Database**
3. Clique em:
   **Create Autonomous Database**

---

## 4. Configuração do Banco de Dados

Nesta etapa você irá definir as informações principais do banco.

### 4.1 Informações básicas

- **Display Name**: Nome exibido no painel (ex: `meu_db_free`)
- **Database Name**: Pode ser gerado automaticamente ou definido manualmente
- **Compartment**: Selecione o compartimento desejado (geralmente o padrão já está correto)

---

### 4.2 Tipo de workload

Escolha o tipo de uso do banco:

- **ATP (Autonomous Transaction Processing)**  
  Indicado para aplicações transacionais, APIs e sistemas web

- **ADW (Autonomous Data Warehouse)**  
  Indicado para análise de dados e BI

Recomendação geral:
- Use **ATP** na maioria dos casos

---

## 5. Selecionar a camada gratuita (Always Free)

Durante a criação:

1. Localize a opção de camada de serviço
2. Marque:
   - **Always Free** (ou “Free Tier”, dependendo da interface)

Isso garante que o banco será criado dentro dos limites gratuitos da Oracle.

---

## 6. Configuração de credenciais

Você precisará definir as credenciais de acesso:

- Usuário padrão: `ADMIN`
- Defina uma senha forte
- Guarde essa senha em local seguro

Recomendações:
- Use pelo menos 12 caracteres
- Inclua letras, números e símbolos

---

## 7. Configurações avançadas (opcional)

Você pode manter as configurações padrão, especialmente para ambientes de teste.

### Recursos comuns:

- **CPU**: limitada automaticamente pelo plano Free
- **Storage**: limitado conforme o Free Tier
- **Auto Scaling**: pode permanecer habilitado, se disponível
- **Encryption**: ativado por padrão

Não é necessário alterar essas opções para uso básico.

---

## 8. Criar o banco de dados

Após revisar todas as configurações:

1. Clique em **Create Autonomous Database**
2. Aguarde o provisionamento

Tempo médio de criação:
- Entre 3 e 10 minutos

---

## 9. Acessar o banco de dados

Quando o status estiver como **AVAILABLE**:

1. Clique no banco criado
2. Acesse a opção:
   **Database Actions**

O Database Actions é uma interface web da Oracle que permite:

- Executar queries SQL
- Gerenciar tabelas
- Importar e exportar dados
- Monitorar o banco

---

## 10. Dicas importantes

- O modo Free possui limitações de CPU e armazenamento
- O banco pode ser parado automaticamente em períodos de inatividade
- Sempre verifique o compartimento correto ao criar recursos
- Utilize senhas seguras para o usuário ADMIN

---

## 11. Possíveis problemas

### Banco não aparece como "Always Free"
Verifique se:
- Sua conta é elegível ao Free Tier
- Você não excedeu o limite de recursos gratuitos

### Erro ao criar o banco
- Confirme se o compartment está correto
- Verifique permissões da conta

### Acesso ao Database Actions não funciona
- Aguarde o status ficar como AVAILABLE
- Verifique se o banco foi totalmente provisionado

---

## 12. Conclusão

A Oracle Cloud permite criar bancos de dados gratuitos com alta disponibilidade e fácil gerenciamento. O serviço Autonomous Database reduz a necessidade de configuração manual e facilita o uso em projetos de estudo, testes e aplicações pequenas.

---
