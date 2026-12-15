# Projeto de Banco de Dados de Obras e Construtoras

> 🎓 **Projeto acadêmico**

## Descrição do Projeto
Este projeto cria e gerencia um banco de dados para armazenar informações sobre **construtoras**, **obras**, **trabalhadores** e **equipamentos** utilizados na construção civil. O sistema permite controlar relacionamentos entre essas entidades e realizar consultas complexas para gestão eficiente de recursos no setor.

**Propósito principal**: Facilitar o controle e consulta de dados relacionados à construção civil através de uma estrutura relacional bem definida.

## Tecnologias Utilizadas
- **Linguagem**: SQL
- **Banco de Dados**: Qualquer SGBD relacional compatível (Oracle, MySQL, PostgreSQL, etc.)
- **Ferramentas**: 
  - Oracle SQL Developer
  - MySQL Workbench
  - psql (PostgreSQL)
  - Qualquer cliente SQL

## Como Instalar e Rodar o Projeto

### Pré-requisitos
- Banco de dados relacional instalado
- Ferramenta para execução de scripts SQL

### Passo a Passo:
1. **Criar as tabelas**:
   ```bash
   sqlplus usuario/senha@database @criacaoDeTabelas.sql
   ```
   (Substitua pelo comando adequado para seu SGBD)

2. **Popular as tabelas com dados iniciais**:
   ```bash
   sqlplus usuario/senha@database @populacaoDeTabelas.sql
   ```

3. **Executar consultas de exemplo**:
   ```bash
   sqlplus usuario/senha@database @exConsultas.sql
   ```

## Como Usar o Projeto
O banco de dados permite realizar diversas operações úteis:

### Funcionalidades Principais
- **Cadastrar construtoras** com múltiplos telefones
- **Registrar obras** vinculadas às construtoras
- **Gerenciar trabalhadores** alocados em obras específicas
- **Controlar equipamentos** e suas alocações temporais em obras
- **Consultar relacionamentos** entre entidades

### Exemplos de Consultas:
1. Listar obras e construtoras responsáveis:
```sql
SELECT o.nome AS obra, c.nome AS construtora 
FROM Obra o 
JOIN Construtora c ON o.construtora_codigo = c.codigo;
```

2. Buscar equipamentos alocados em uma obra:
```sql
SELECT e.nome, a.data_inicio, a.data_fim 
FROM AlocacaoEquipamento a
JOIN Equipamento e ON a.equipamento_codigo = e.codigo
WHERE a.obra_codigo = 1;
```

## Estrutura do Projeto
```
📂 dados-construtora/
├── README.md               # Documentação do projeto
├── criacaoDeTabelas.sql    # Script de criação das tabelas
├── populacaoDeTabelas.sql  # Script para popular tabelas
├── exConsultas.sql         # Exemplos de consultas SQL
└── exemplo-documento.json  # Exemplo de dados em formato JSON
```

### Detalhamento dos Arquivos:
1. **`criacaoDeTabelas.sql`**  
   Cria a estrutura do banco com 7 tabelas:
   - Construtora
   - Obra
   - Trabalhador
   - Categoria
   - Equipamento
   - AlocacaoEquipamento
   - TelefoneConstrutora

2. **`populacaoDeTabelas.sql`**  
   Insere dados iniciais para testes:
   - 1 construtora com 2 telefones
   - 2 obras
   - 10 trabalhadores
   - 4 categorias de equipamentos
   - 4 equipamentos
   - 4 alocações de equipamentos

3. **`exConsultas.sql`**  
   Contém 4 consultas de exemplo para extração de informações

4. **`exemplo-documento.json`**  
   Exemplo de estrutura de dados em formato JSON (não executável)

## Suporte
Projeto compatível com qualquer banco de dados relacional que siga o padrão SQL. Podem ser necessários pequenos ajustes de sintaxe dependendo do SGBD utilizado.