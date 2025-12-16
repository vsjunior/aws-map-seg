# Melhores Práticas de Segurança da AWS - Tradução Resumida em Português

## Introdução
A plataforma de nuvem AWS oferece benefícios como flexibilidade, elasticidade, cobrança por uso e redução do tempo para o mercado. Ela fornece uma gama de serviços e recursos de segurança para gerenciar a segurança de ativos e dados na AWS. Embora a AWS forneça uma excelente camada de gerenciamento de serviços em torno de infraestrutura ou serviços de plataforma, as empresas ainda são responsáveis por proteger a confidencialidade, integridade e disponibilidade de seus dados na nuvem, e por atender aos requisitos específicos de proteção de informações.

## Modelo de Responsabilidade Compartilhada
A AWS gerencia a segurança da nuvem (infraestrutura física, rede, etc.), enquanto os clientes gerenciam a segurança na nuvem (dados, aplicações, sistemas operacionais). Isso inclui controle de acesso, criptografia e conformidade.

## Recursos de Segurança da AWS
- **IAM (Identity and Access Management)**: Controle de acesso baseado em usuários, grupos e roles.
- **VPC (Virtual Private Cloud)**: Redes isoladas e seguras.
- **CloudTrail**: Auditoria de ações na conta AWS.
- **KMS (Key Management Service)**: Gerenciamento de chaves de criptografia.
- **Outros**: S3, EC2 com recursos de segurança integrados.

## Gerenciamento de Identidade e Acesso
- Use princípios de menor privilégio.
- Implemente autenticação multifator (MFA).
- Gerencie credenciais com IAM.
- Integre com diretórios existentes (Active Directory).
- Monitore acesso com CloudTrail.

## Proteção de Dados
- Criptografe dados em trânsito e em repouso.
- Use S3 com criptografia do lado do cliente/servidor.
- Faça backups regulares e teste restaurações.
- Gerencie chaves com KMS ou CloudHSM.
- Proteja dados sensíveis conforme leis (PCI DSS, HIPAA).

## Segurança de Rede
- Use VPC para isolamento.
- Configure security groups e NACLs.
- Implemente VPN ou Direct Connect para conexões seguras.
- Monitore tráfego com VPC Flow Logs.

## Proteção contra Ameaças
- Implante firewalls, IDS/IPS.
- Use WAF para aplicações web.
- Monitore ameaças com GuardDuty.
- Proteja contra malware e intrusões.

## Teste de Segurança
- Realize avaliações de vulnerabilidade externa.
- Faça testes de penetração com permissão da AWS.
- Revise aplicações internamente.
- Siga a Política de Uso Aceitável da AWS.

## Métricas e Melhoria
- Meça eficácia dos controles.
- Faça revisões regulares de risco.
- Audite internamente e externamente.
- Melhore processos com base em incidentes.

## Mitigação de Ataques DoS/DDoS
- Use firewalls, rate limiting.
- Absorva ataques com elasticidade (Auto Scaling, ELB).
- Proteja com CloudFront e WAF.
- Monitore baselines e alerte anomalias.

## Monitoramento, Alertas, Auditoria e Resposta a Incidentes
- Colete logs de sistemas, aplicações e rede.
- Centralize logs para análise.
- Proteja logs contra tampering.
- Responda a incidentes com planos definidos.
- Use ferramentas como CloudWatch para alertas.

## Conclusão
Conceitos convencionais de segurança ainda se aplicam na nuvem. Use as melhores práticas descritas para construir políticas e processos de segurança, permitindo implantar aplicações e dados de forma rápida e segura na AWS.

**Contribuintes:** Dob Todorov, Yinal Ozkan

**Leituras Adicionais:** Documentos da AWS sobre segurança, risco e conformidade.