[//]: # (LINK ÚTIL: http://williamdurand.fr/2013/07/30/from-stupid-to-solid-code/)

# Candidatos à Refatoração (Princípios SOLID)

## Princípio da Responsabilidade Única

1) Em relação ao arquivo "seeds.rb", do kalibro_configurations, seria possível criar uma classe para cada uma das configurações a terem informações enviadas ao banco (Ruby Configuration, Python Configuration, etc.). Cada classe teria as variáveis inerentes às persistências e posteriormente, haveria chamada no arquivo "seeds.rb" de tudo que foi definido nas classes. Dessa maneira, haverá classes com responsabilidade única e haverá maior modularização quanto à inserção de registros default no banco de dados.

## Princípio do Aberto Fechado

## Príncipio da Substituição de Liskov

## Princípio da Segregação de Interfaces

## Princípio da Inversão de Dependências