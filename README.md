<img width="1200" height="630" alt="image" src="https://github.com/user-attachments/assets/5d35a7ed-2a9a-441f-8523-855b2de4cd77" />

# Projeto de Validação de Número PAN

## Limpeza e Validação de Dados

### Objetivo

Você tem a tarefa de limpar e validar um conjunto de dados contendo os Números de Conta Permanente (PAN) de cidadãos indianos. O objetivo é garantir que cada número PAN siga o formato oficial e seja categorizado como Válido ou Inválido.
O conjunto de dados é fornecido em um arquivo Excel separado.

### Instruções
 1. Limpeza e Pré-processamento de Dados:

  *  Identificar e tratar dados ausentes: Os números PAN podem ter valores ausentes. Esses valores ausentes precisam ser tratados adequadamente, seja removendo linhas ou imputando valores (dependendo do contexto).
  *  Verificar duplicatas: Garanta que não haja números PAN duplicados. Se existirem duplicatas, remova-as.
  *  Tratar espaços no início/fim: Os números PAN podem ter espaços extras antes ou depois do número real. Remova quaisquer desses espaços.
  *  Corrigir maiúsculas/minúsculas: Garanta que os números PAN estejam em letras maiúsculas (se houver letras minúsculas presentes).


 2. Validação do Formato PAN: Um número PAN válido segue o formato:
*  Tem exatamente 10 caracteres de comprimento.
*  O formato é o seguinte: AAAAA1234A
    - Os primeiros cinco caracteres devem ser alfabéticos (letras maiúsculas).
      1. Caracteres adjacentes (alfabéticos) não podem ser iguais (como AABCD é inválido; AXBCD é válido)
        2. Todos os cinco caracteres não podem formar uma sequência (como: ABCDE, BCDEF é inválido; ABCDX é válido)
    - Os próximos quatro caracteres devem ser numéricos (dígitos).
        1. Caracteres adjacentes (dígitos) não podem ser iguais (como 1123 é inválido; 1923 é válido)
        2. Todos os quatro caracteres não podem formar uma sequência (como: 1234, 2345)
    - O último caractere deve ser alfabético (letra maiúscula).


Exemplo de um PAN válido: AHGVE1276F


3. Categorização:
*  PAN Válido: Se o número PAN corresponder ao formato acima.
*  PAN Inválido: Se o número PAN não corresponder ao formato correto, estiver incompleto ou contiver quaisquer caracteres não alfanuméricos.


 4. Tarefas:
*  Valide os números PAN com base no formato mencionado acima.
*  Crie duas categorias separadas:
    - PAN Válido
    - PAN Inválido
* Crie um relatório resumido que forneça o seguinte:
    - Ο Total de registros processados
    - Ο Total de PANs válidos
    - Ο Total de PANs inválidos
    - Ο Total de PANs ausentes ou incompletos (se aplicável)



Observação: Sinta-se à vontade para usar either SQL ou Python para concluir esta limpeza de dados e  projeto de validação.


Desafio proposto no canal do Youtube [@techTFQ](https://www.youtube.com/@techTFQ) (proposto em inglês - Tradução Livre)
