# Candidatos à Refatoração (Clean Code)
## Classe/concern `OwnershipAuthentication` no Prezento
1. Refatorar métodos `check_repository_ownership` e `check_project_ownership`,
abstraindo o aspecto em um ponto comum

2. Refatorar métodos `kalibro_configuration_owner?`, `kalibro_configuration_owner?` e `reading_group_owner`,
abstraindo o aspecto em um ponto comum

## Classe/controller `MetricResultsController`, `TreeMetricResultsController` e `HotspotTreeMetricResultsController`
3. Analisar se uma refatoração é possível nos métodos `set_metric_result`

# Cenários
## Método Grande
1. `base_metric_configurations_controller#set_metric!` (prezento)

## Método com muitas bifurcações/fluxos
2. `repositories_controller#notify_push` (prezento)

## Método com muitos parâmetros
Não presente

## Classe com muitos parâmetros
Não presente

## Método invejoso
Não presente

## Método dispersamente acoplado
Não presente

## Classe pouco coesa
Não presente

# Issues Planejadas
1. Nav bar changes suggestions (#366) - Prezento (Leonardo e Jonnatas)
2. Nav bar changes suggestions (#390) - Prezento (Leonardo e Jonnatas)
3. Replace webrick by puma (#383) - Prezento (Matheus e Wilton)
4. Clean Code (set_metric_configuration e set_kalibro_range da Classe KalibroRangesController (Módulo KalibroConfigurations)) (Matheus e Wilton)

# MR's submetidos
[1, 2, 3, 4]