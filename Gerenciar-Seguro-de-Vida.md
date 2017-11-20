# Diagrama de Caso de uso
![](https://github.com/DanielBarbosaDeLima/MeuEmpregadoP/blob/master/WebContent/doc/Caso%20de%20Uso.jpg)
# CS09 – Contratar Seguro de Vida
Descrição: O sistema deve apresentar ao usuário a opção de contratar ao seu novo contratado um seguro de vida no tempo que que durar o contrato.

Ator: Empregador
### Pré-condições:
* Sistema deve estar devidamente conectado à internet.
* O sistema deve estar conectado com o banco de dados.
### Fluxo Principal
1.	Quando for fazer o contrato o empregador tem a opção de contratar um seguro de vida.
2.	O sistema ativa o CS09 – Contratar seguro de vida.
3.	O sistema apresenta uma lista de pacotes de seguros.
4.	O empregador escolhe o pacote que deseja.
5.	Faz a contratação do seguro.
6.	O empregador aceita os termos e condições do contrato.
7.	O sistema salva o contrato.
8.	O sistema retorna ao caso de uso Contratar Empregado.

**Fluxo Alternativo (4) Empregador não aceita os valores propostos**

a) O empregador clicar em Cancelar.

b) O sistema retorna ao caso de uso Contratar Empregado.

**Fluxo Alternativo (7) Empregador não aceita as condições do contrato**

a) O empregador clicar em Cancelar.

b) O sistema retorna ao caso de uso Contratar Empregado.

# CS10 – Consultar Contratos de Seguro
Descrição: O sistema deve apresentar ao usuário uma lista de contratos de seguro realizados pelo sistema.

Ator: Seguradora
### Pré-condições:
* Sistema deve estar devidamente conectado à internet.
* O sistema deve estar conectado com o banco de dados.
### Fluxo Principal
1.	O usuário seleciona a opção lista de contratos.
2.	Sistema o redireciona para o CS10-Consultar contratos de seguro.
3.	Sistema apresenta os contratos realizados.
# CS11 – Rescindir Contrato de Seguro
Descrição: O sistema deve permitir a realização do cancelamento do contrato de seguro.

Ator: Seguradora
### Pré-condições:
* Sistema deve estar devidamente conectado à internet.
* O sistema deve estar conectado com o banco de dados.
### Fluxo Principal
1.	O usuário seleciona o contrato a ser rescindido.
2.	Sistema o redireciona para o CS11 – Rescindir Contrato de Seguro.
3.	Sistema apresenta os dados do contrato.
4.	O usuário confere os dados.
5.	O usuário clica em Rescindir.
6.	Sistema anula o contrato.
# CS12 – Consultar Planos de Seguro
Descrição: O sistema deve apresentar ao usuário uma lista de planos de seguro disponíveis no sistema.

Ator: Seguradora
### Pré-condições:
* Sistema deve estar devidamente conectado à internet.
* O sistema deve estar conectado com o banco de dados.
### Fluxo Principal
1.	O usuário seleciona a opção lista de planos de seguro.
2.	Sistema o redireciona para o CS12 - Consultar planos de seguro.
3.	Sistema apresenta os planos cadastrados.
# CS13 – Alterar Planos de Seguro
Descrição: O sistema deve permitir a alteração dos planos de seguro.

Ator: Seguradora
### Pré-condições:
* Sistema deve estar devidamente conectado à internet.
* O sistema deve estar conectado com o banco de dados.
### Fluxo Principal
1.	O usuário seleciona o plano a ser alterado.
2.	Sistema o redireciona para o CS13 – Alterar Planos de Seguro.
3.	Sistema apresenta os dados do plano.
4.	O usuário altera os dados necessários.
5.	O usuário clica em Alterar.
6.	Sistema salva as alterações.

# Validações e Restrições
1.	O empregador não pode realizar a contratação sem escolher um dos pacotes de seguro
2.	O sistema deve validar o cadastro do contratado
# Protótipo
![](https://github.com/DanielBarbosaDeLima/MeuEmpregadoP/blob/master/WebContent/doc/Prototipo.jpg)
# Diagrama de Classe
![](https://github.com/DanielBarbosaDeLima/MeuEmpregadoP/blob/master/WebContent/doc/Diagrama%20de%20Classe.jpg)
# DER
![](https://github.com/DanielBarbosaDeLima/MeuEmpregadoP/blob/master/WebContent/doc/DER.png)