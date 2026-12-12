# Neural Network Lab Log

## SUB-001. Базовая MLP

Первый сабмит [base_mlp.csv](data/submissions/base_mlp.csv). Два скрытых слоя на 128 и 64 нейрона, ReLU, Adam с шагом 0.001, батч 256. Лучший результат на holdout получился на 40-й эпохе. Её веса использовал для сабмита.

| Holdout macro F1 | Public macro F1 |
|---:|---:|
| 0.7576 | **0.74356** |

## SUB-002. Финальная MLP

Сабмит [krutoy_mlp.csv](data/submissions/krutoy_mlp.csv). Четыре скрытых слоя по 128 нейронов, tanh, Dropout 0.3, Adam с шагом 0.003, батч 32. Использовал веса 60-й эпохи.

| Holdout macro F1 | Public macro F1 |
|---:|---:|
| 0.7812 | **0.78487** |

На Public прибавили 0.04131 к SUB-001.

## SUB-003. Чекпоинт 68-й эпохи

Сабмит [krutoy_mlp_100.csv](data/submissions/krutoy_mlp_100.csv). Обучил конфигурацию SUB-002 до 100 эпох и взял веса 68-й эпохи.

| Holdout macro F1 | Public macro F1 |
|---:|---:|
| 0.79262 | **0.77827** |

На Public разница к SUB-002 составила -0.00660.
