# Fundamentos de Segurança da Informação

Base de conhecimento para o DIO Agent apoiar análises defensivas, revisão de código e avaliação de risco em laboratório.

## Conceitos Essenciais

### Vulnerabilidade
Fraqueza ou falha de design, código, configuração ou processo que pode ser explorada por uma ameaça (ex.: consulta SQL montada por concatenação de strings).

### Ameaça
Qualquer circunstância, evento ou agente (humano ou automatizado) capaz de explorar uma vulnerabilidade e causar dano. Exemplos de atores: cibercriminosos, *insiders*, grupos hacktivistas ou *nation-states*.

### Risco
Combinação entre a **probabilidade** de uma ameaça explorar uma vulnerabilidade e o **impacto** resultante no negócio ou nos ativos.

## Princípios de Segurança (Tríade CIA)

### Confidencialidade
Garantir que apenas pessoas, processos ou sistemas autorizados tenham acesso a dados e recursos.

### Integridade
Garantir que informações e sistemas não sejam alterados, corrompidos ou destruídos indevidamente.

### Disponibilidade
Garantir que sistemas, serviços e dados continuem acessíveis e operacionais quando necessário.

## Boas Práticas

- **Aplicações (AppSec):** usar consultas parametrizadas, validar entradas, evitar segredos hardcoded e tratar erros sem vazar detalhes internos.
- **Identidade e acesso:** aplicar *Zero Trust*, princípio do privilégio mínimo (*least privilege*), MFA e gestão de acessos privilegiados (PAM).
- **Infraestrutura e rede:** manter sistemas atualizados, fechar portas desnecessárias, usar firewall/*egress filtering* e desabilitar login direto de `root` via SSH quando aplicável.
- **Resiliência e resposta:** manter backups offline/testados, registrar logs de auditoria e isolar testes em ambientes de laboratório autorizados.