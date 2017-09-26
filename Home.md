## Diagrama de Caso de uso
![](https://github.com/AdrianoDufekMazurek/MeuEmpregado/blob/master/MeuEmpregado/img/Seguro%20de%20vida.jpg)
## CS09 – Contratar Seguro de Vida
Descrição: O sistema deve apresentar ao usuário a opção de contratar ao seu novo contratado um seguro de vida no tempo que que durar o contrato.

Ator: Empregador
### Pré-condições:
* Sistema deve estar devidamente conectado à internet.
* O sistema deve estar conectado com o banco de dados.
* O empregador deve estar logado no sistema.
### Fluxo Principal
1. Quando for fazer o contrato o empregador tem a opção de contratar um seguro de vida.
1. O sistema ativa o CS09 – Contratar seguro de vida.
1. O sistema apresenta uma lista de pacotes de seguros.
1. O empregador escolhe o pacote que deseja.
1. Faz a contratação do seguro.
1. O sistema gera o contrato.
1. O empregador aceita os termos e condições do contrato.
1. O sistema salva o contrato.
1. O sistema retorna ao caso de uso Contratar Empregado.

**Fluxo Alternativo (4) Empregador não aceita os valores propostos**

a)	O empregador clicar em Cancelar.

b)	O sistema retorna ao caso de uso Contratar Empregado.

**Fluxo Alternativo (7) Empregador não aceita as condições do contrato**

a)	O empregador clicar em Cancelar.

b)	O sistema retorna ao caso de uso Contratar Empregado.
## Validações e Restrições
1)	O empregador não pode realizar a contratação sem escolher um dos pacotes de seguro
2)	O sistema deve validar o cadastro do contratado

## Protótipo
![](https://github.com/AdrianoDufekMazurek/MeuEmpregado/blob/master/MeuEmpregado/img/Prototipo.jpg)
## Diagrama de Classe
![](https://github.com/AdrianoDufekMazurek/MeuEmpregado/blob/master/MeuEmpregado/img/Diagrama%20de%20Classe2.jpg)
## DER
![](https://github.com/AdrianoDufekMazurek/MeuEmpregado/blob/master/MeuEmpregado/img/Der.png)