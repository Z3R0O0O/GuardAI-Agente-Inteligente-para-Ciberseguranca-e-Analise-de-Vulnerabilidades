# Security Basics

## 1. Introdução à Segurança da Informação

A segurança da informação tem como objetivo proteger dados, sistemas e recursos contra acessos não autorizados, alterações indevidas e indisponibilidade.

Uma avaliação de segurança deve considerar os riscos existentes, as ameaças envolvidas e as vulnerabilidades que podem comprometer um ambiente.

## 2. Conceitos fundamentais

### Vulnerabilidade

Falha em um sistema, aplicação, processo ou configuração que pode ser explorada e causar impactos à segurança.

Exemplos:
- SQL Injection.
- Cross-Site Scripting.
- Controle de acesso inadequado.
- Exposição de informações sensíveis.
- Configurações inseguras.

### Ameaça

Evento, agente ou circunstância com potencial de causar danos a sistemas e informações.

### Risco

Possibilidade de uma ameaça explorar uma vulnerabilidade e provocar consequências negativas.

Sua avaliação considera probabilidade, impacto e controles existentes.

### Exploração

Aproveitamento de uma vulnerabilidade para obter acesso, executar ações não autorizadas ou comprometer recursos.

## 3. Tríade CIA

### Confidencialidade

Garante que informações sejam acessadas somente por entidades autorizadas.

### Integridade

Garante que informações permaneçam corretas e protegidas contra modificações não autorizadas.

### Disponibilidade

Garante que sistemas e informações estejam acessíveis quando necessário.

Toda análise de vulnerabilidade deve considerar quais desses princípios podem ser afetados.

## 4. Avaliação de riscos

### Impacto

Representa as consequências de uma possível exploração.

Pode envolver:
- Vazamento de informações.
- Alteração de dados.
- Interrupção de serviços.
- Prejuízos financeiros.
- Danos à reputação.

### Probabilidade

Representa a possibilidade de exploração da vulnerabilidade.

Deve considerar:
- Exposição do sistema.
- Facilidade de exploração.
- Privilégios necessários.
- Complexidade técnica.
- Controles de segurança existentes.

### Severidade

Representa a classificação geral do risco.

Escala utilizada:

- Crítica: risco muito elevado.
- Alta: risco significativo.
- Média: risco moderado.
- Baixa: risco limitado.
- Informativa: observação relevante para segurança.

A classificação deve ser justificada com base no contexto.

## 5. Vulnerabilidades comuns

### SQL Injection

Ocorre quando entradas fornecidas pelo usuário são incorporadas de forma insegura a comandos SQL.

Prevenção:
- Consultas parametrizadas.
- Validação de entradas.
- Privilégios mínimos no banco de dados.
- Tratamento seguro de erros.

Referência: CWE-89.

### Cross-Site Scripting (XSS)

Permite que conteúdos maliciosos sejam executados no navegador de outros usuários por meio de aplicações vulneráveis.

Prevenção:
- Codificação de saída.
- Sanitização adequada.
- Validação de entradas.
- Content Security Policy.

### Broken Access Control

Ocorre quando usuários conseguem acessar recursos ou executar operações além das permissões concedidas.

Prevenção:
- Verificação de autorização no servidor.
- Princípio do menor privilégio.
- Controle de acesso por função.
- Testes de autorização.

### Exposição de informações sensíveis

Acontece quando dados confidenciais são armazenados, transmitidos ou disponibilizados de maneira inadequada.

Prevenção:
- Criptografia.
- Gerenciamento seguro de segredos.
- Controle de acesso.
- Proteção de logs.

## 6. Boas práticas de desenvolvimento seguro

- Utilizar consultas parametrizadas.
- Validar dados recebidos de usuários.
- Aplicar autenticação e autorização adequadas.
- Armazenar senhas utilizando funções apropriadas de hash.
- Manter dependências atualizadas.
- Evitar exposição de informações sensíveis.
- Implementar tratamento seguro de erros.
- Utilizar o princípio do menor privilégio.
- Realizar revisões periódicas de código.
- Aplicar testes de segurança antes da publicação.

## 7. Referências de segurança

### CWE

Base de conhecimento que classifica fraquezas comuns em software e hardware.

https://cwe.mitre.org/

### OWASP

Organização que disponibiliza materiais, projetos e orientações para segurança de aplicações.

https://owasp.org/

### MITRE ATT&CK

Base de conhecimento sobre táticas e técnicas utilizadas por adversários.

https://attack.mitre.org/

### NIST

Instituto que publica padrões e orientações relacionadas à segurança cibernética.

https://www.nist.gov/cyberframework

## 8. Orientações para análise

Durante uma avaliação de segurança, considerar:

1. O contexto e o objetivo da análise.
2. Os ativos envolvidos.
3. As vulnerabilidades identificadas.
4. Os possíveis impactos.
5. A probabilidade de exploração.
6. Os controles existentes.
7. As recomendações de correção.
8. A validação das medidas implementadas.

As análises devem ser realizadas em ambientes autorizados, priorizando a proteção das informações e a continuidade dos serviços.