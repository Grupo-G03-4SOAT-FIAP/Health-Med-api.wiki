# Título: Decisão de Arquitetura para o MVP da Health&Med

_Data: 2024-07-21_\
_Status: `Proposta`_

## Contexto

> "Você não deve iniciar um novo projeto com microsserviços, mesmo se tiver certeza de que seu aplicativo será grande o suficiente para valer a pena." — [Martin Fowler](https://martinfowler.com/bliki/MonolithFirst.html#:~:text=you%20shouldn%27t%20start%20a%20new%20project%20with%20microservices%2C%20even%20if%20you%27re%20sure%20your%20application%20will%20be%20big%20enough%20to%20make%20it%20worthwhile.)

*No contexto da Health&Med, neste primeiro momento onde a startup está dando início ao desenvolvendo de um novo mínimo produto viável, entendemos que partir diretamente para uma arquitetura de microsserviços não seria o ideal. Ao optar por um monolito modular temos o melhor dos dois mundos: A simplicidade e facilidade de gerenciamento de um monolito aliada a modularidade, flexibilidade e baixo acoplamento dos microsserviços. Ao optar por um monolito modular a aplicação é dividida internamente em módulos desacoplados que podem ser facilmente decompostos em microsserviços no futuro, quando a empresa crescer e a equipe aumentar de tamanho.*

*Leia mais sobre Monolitos Modulares em https://martinfowler.com/bliki/MonolithFirst.html*