Projeto: Calculadora de Notas de Atletas
Este projeto é uma solução para um desafio de programação que calcula a média de notas de atletas de ginástica artística com base em uma regra de negócio específica.


Descrição
Em uma competição de ginástica, cada atleta recebe cinco notas de um júri. Para calcular a pontuação final, a nota mais alta e a nota mais baixa são descartadas. A "Média Válida" é então calculada usando as três notas restantes.
Este script JavaScript recebe uma matriz de objetos atletas e imprime no console o nome de cada atleta, a lista de suas notas originais e a Média Válida calculada.


Funcionalidades
Entrada:
Uma matriz de objetos, onde cada objeto contém nome (string) e notas (um array de 5 números).

Processamento:
Ordena as notas numericamente.
Descarta a primeira (menor) e a última (maior) nota.
Soma as três notas centrais.
Divide a soma por 3 para obter a média.

Saída:
Imprime os resultados formatados no console para cada atleta.


Como Executar
Para executar este projeto, você precisará ter o Node.js instalado em sua máquina.
Clone este repositório (ou apenas baixe o arquivo notas-atletas.js).
Abra seu terminal ou prompt de comando.
Navegue até a pasta onde o arquivo notas-atletas.js está localizado.
Execute o seguinte comando:
node notas-atletas.js


Saída Esperada
Você verá no seu terminal uma saída parecida com esta:

Atleta: Cesar Abascal
Notas Obtidas: 10,10,7.88,8.42,9.34
Média Válida: 9.253333333333334

Atleta: Fernando Puntel
Notas Obtidas: 10,10,7,8,9.33
Média Válida: 9.11

Atleta: Daiane Jelinsky
Notas Obtidas: 10,7,8,9.5,9.5
Média Válida: 9

Atleta: Bruno Castro
Notas Obtidas: 10,10,10,9,9.5
Média Válida: 9.833333333333334
