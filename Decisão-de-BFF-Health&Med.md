# Título: Decisão de BFF Health&Med

_Data: 2024-07-26_\
_Status: `Aceita`_

## Contexto

A Health&Med, uma startup inovadora no setor de saúde, está desenvolvendo um novo sistema que irá revolucionar a Telemedicina no país. Atualmente, a startup oferece a possibilidade de agendamento de consultas e realização de consultas online (Telemedicina) por meio de sistemas terceiros como Google Agenda e Google Meetings.
Recentemente, a empresa recebeu um aporte e decidiu investir no desenvolvimento de um sistema proprietário, visando proporcionar um serviço de maior qualidade, segurança dos dados dos pacientes e redução de custos. O objetivo é criar um sistema robusto, escalável e seguro que permita o gerenciamento eficiente desses agendamentos e consultas.
Além de conter as funcionalidades de agendamento e realização de consultas online, o sistema terá o diferencial de uma nova funcionalidade: o Prontuário Eletrônico. O Prontuário Eletrônico permitirá o armazenamento e compartilhamento de documentos, exames, cartão de vacinas, e outros registros médicos entre as partes envolvidas, garantindo maior assertividade nos diagnósticos.

## Decisão

Escolher o API Gateway da AWS como a solução de Backend for Frontend (BFF) para o novo sistema proprietário da Health&Med.

**Opções Consideradas**
1.	API Gateway da AWS como BFF
2.	Implementar um BFF customizado
3.	Usar um outro gateway de API (Kong, Apigee, NGINX) como BFF

**API Gateway da AWS como BFF** foi escolhido por uma combinação de fatores que se alinham com as necessidades e objetivos do projeto:

1.	**Integração com Serviços AWS:** O API Gateway da AWS se integra perfeitamente com outros serviços AWS, como Lambda, DynamoDB, S3, e RDS. Essa integração facilita a orquestração e o gerenciamento das diferentes funcionalidades do sistema em um único ponto de entrada.
2.	**Simplificação da Arquitetura:** Usar o API Gateway como BFF simplifica a arquitetura, eliminando a necessidade de desenvolver e manter um BFF customizado. Isso permite que a equipe de desenvolvimento se concentre em entregar funcionalidades de valor ao usuário.
3.	**Gerenciamento Centralizado:** O API Gateway oferece uma maneira centralizada de gerenciar, autenticar e autorizar as solicitações das diferentes interfaces de usuário (web, mobile, etc.), garantindo que as políticas de segurança sejam aplicadas de forma consistente.
4.	**Desempenho e Escalabilidade:** O API Gateway da AWS é um serviço gerenciado que oferece escalabilidade automática e alta disponibilidade. Isso é crucial para garantir que o sistema possa lidar com um grande número de solicitações simultâneas sem comprometer a performance.
5.	**Segurança:** Com suporte a autenticação e autorização através de AWS IAM, políticas de segurança detalhadas, e integração com AWS WAF, o API Gateway proporciona um alto nível de segurança para proteger dados sensíveis de pacientes.
6.	**Monitoramento e Logs:** A integração com Amazon CloudWatch permite um monitoramento detalhado das solicitações, facilitando a detecção de problemas e o ajuste de desempenho, além de fornecer logs abrangentes para auditoria e compliance.

## Consequências

* Integração perfeita e simplificação da arquitetura geral do sistema.
* Gerenciamento centralizado de autenticação e autorização.
* Alta escalabilidade e disponibilidade, essenciais para a plataforma de telemedicina.
* Segurança robusta, protegendo dados sensíveis dos pacientes.
* Monitoramento e logs detalhados, facilitando manutenção e otimização contínua.
* Dependência da infraestrutura AWS, limitando a flexibilidade de mudança futura para outras plataformas de nuvem.

**Ações a Serem Tomadas**
* Configurar o API Gateway da AWS como o ponto de entrada principal para todas as solicitações das interfaces de usuário.
* Implementar políticas de segurança e autenticação para proteger as APIs e os dados dos pacientes.
* Integrar o API Gateway com Amazon CloudWatch para monitoramento e logs.
* Estabelecer um plano de revisão e otimização contínua das APIs e configurações do API Gateway.
