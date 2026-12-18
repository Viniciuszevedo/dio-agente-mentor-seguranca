# Fundamentos de Segurança

## Conceitos essenciais
- **Vulnerabilidade:** falha em código, configuração, arquitetura ou dependência que pode ser explorada.
- **Ameaça:** agente, evento ou circunstância capaz de explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação entre a probabilidade de uma ameaça explorar uma vulnerabilidade e o impacto resultante.

## Tríade CIA
- **Confidencialidade:** garantir que apenas pessoas ou sistemas autorizados acedam à informação.
- **Integridade:** assegurar que os dados e sistemas não sejam alterados de forma indevida ou não autorizada.
- **Disponibilidade:** manter sistemas, serviços e dados acessíveis quando necessários.

## Boas práticas defensivas
- Utilizar consultas parametrizadas (prepared statements) para evitar SQL Injection.
- Aplicar o princípio do menor privilégio em contas, serviços e bases de dados.
- Validar e sanitizar todas as entradas vindas do utilizador.
- Registar eventos de segurança (logs), monitorizar e validar sempre a correção após mitigar uma falha.
