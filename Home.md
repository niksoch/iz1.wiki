# Автономный автобус
![image](https://github.com/user-attachments/assets/3e0a7ed6-8d44-48cf-8ec9-bd9146564eb3)


## Краткое описание назначения и применения продукта:

Продукт - автономный автобус с бесконтактной оплатой проезда на основе биометрии.
Автобус сканирует лицо пассажира на входе и проводит оплату после идентификации.

Роли пользователей:

* Оператор системы - вводит информацию о маршрутах

* Сотрудник депо - проверяет системы автобуса перед выходом на маршрут

* Пассажиры - перемещаются в автобусе согласно маршруту.


## Ключевые ценности, ущербы, неприемлемые события

| Ценность | Негативное событие | Оценка ущерба | Комментарий |
| :--- | --- | --- | ---: |
| Люди | из-за успешной атаки автобус попал в аварию и пострадали пассажиры    | Высокий    | Может привести к причинению вреда здоровью или смерти     |
| Автобус | из-за атаки была нарушена штатная работа автобуса     | Средний    | Автобус можно починить     |
| Персональные данные | Неавторизованный доступ к ПДн пассажиров    | Высокий    | Влечет за собой штрафы     |
| Деньги, баланс | При реализаии атаки не произойдет списания баланса со счета клиента | Средний    | Потеря прибыли компании    |

## Контекст

![1 drawio](https://github.com/user-attachments/assets/c7a13317-7d2d-4425-8f3e-bf0e1e1ce0da)

## Функциональные сценарии

![image](https://github.com/user-attachments/assets/2288b58b-52b1-426f-bfab-062690c0a1a5)


## Высокоуровневая архитектура


![2 drawio](https://github.com/user-attachments/assets/8d5b969e-f2f3-4bc9-974c-98b8c5bd6851)


## Описание подсистем

| Название | Назначение |
| :--- | ---: |
| Камеры | Предназначены для считывания лица и наблюдения за окружающей обстановкой |
| Система распознавания лица | Предназначена для принятия видео-потока, распознавания лица и кодирования его в определенный формат  |
| Система контроля оплаты | Формирует запрос к бд в сеть оператора, и получает ответ. Контролирует Турникет |
| Турникет | Предназначен для реализации пропускного контроля |
| Система управления | Самый главный модуль, отвечающий за функционирование всего автобуса |
| Система навигации | Модуль, отвечающий за навигацию в пространстве |
| Система ручного управления | Предоставляет функциональные возможности для взятия ручного управления оператором, при необходимости |
| Сетевой модуль + VPN | Предназначен для защищенной коммуникации с сетью оператора |
| ИС оператора | система для оператора |
| ИСПДн | система, предназначенная для обработки, хранения, проверки персональных данных  |


## Расширенные диаграммы функциональных сценариев

![image](https://github.com/user-attachments/assets/c4ce7337-730f-4298-999e-1c8819451a31)
![image](https://github.com/user-attachments/assets/4b14089e-36e0-4eca-8c12-7a0d1ce62d17)

## Цели и предположения безопасности

1) Обслуживание только авторизованных пользователей
2) Движение только по аутентичным маршрутам
3) Данные клиентов конфиденциальны и целостны
4) Автобус прекращает работу в случае серьезной неисправности
5) Только авторизованный автобус(транспорт) может получать политики безопасности для локального монитора безопасности

## Предположения безопасности
1) Точность алгоритма распознавания лиц считается достаточной для целей идентификации
2) ИС Оператора по умолчанию защищена
3) Оператор - доверенное лицо
4) Сетевой модуль передает данные только по защищенному каналу

## Таблица соотнесения ценностей, неприемлемых событий и целей безопасности

| Ценность | Негативное событие | Оценка ущерба | Цель безопасности |
| :--- | --- | --- | ---: |
| люди | В следствии компрометации ИС оператора и перехода на ручное управление, автобус попал в аварию, пострадали люди | Высокий | Цель 2 |
| Автобус | Автобус неисправен, что привело к возгаранию | Высокий | Цель 4 |
| Персональные данные | Кража базы данных клиентов | Высокий | Цель 3 |
| Деньги, баланс | Пассажир получает услугу не оплатив проезд | Средний | Цель 1 |

## Негативные сценарии

![xLTFJpjL5DtFfxZvkT459loM9ZN4k1OI4ZR6HQ5LcqXBschYhgKHCIMWXaJ30aGsBilGiKE7cNw5-xwHv-JDz7NU568CAvNaqVbptxdtt7lkk-rMhr_lzhy-_2ge7_GxNT4RdPYX6Uf4_zJO388Zl6uTj8xgxRwyqIiyVzB837JoHkez-QZLyInkDSR-Our](https://github.com/user-attachments/assets/d17a01ea-28fe-4b44-b6ee-b8e523cac4d3)

![hLPFQpjL5DtFftZyVXkxg93wMmafHLnhGUX6NCGcQj0cQH85TqsgLebKb81IiBNw1U8qpqmpcSbNkFEDFETs_lTLfRYOD3EzzxnpxZdlJGv6uzPm_Fd9PrxhUDmV6hcHHJ999hAGloH8phm1_jqzxWvQlR5v8LTulX6RdCdYXMcDp5lTVgtYLWBqJyMYRc5](https://github.com/user-attachments/assets/f4b30cab-f923-452e-b91a-7d8fc6c47bc0)

## Политика архитектуры

![2 drawio](https://github.com/user-attachments/assets/f4311b56-b4c4-47ff-8418-c52485daddc5)


## Таблица доменов безопасности системы

| Домен безопасности | Уровень доверия | Оценка сложности и размера домена | Обоснование |
| :--- | --- | --- | ---: |
| Камеры | Недоверенный | SS | Напрямую цели нарушены быть не могут |
| Система распознавания лица | Доверенный | MM | Компрометация приводит к нарушению цели 1 и 3, так как в этом модуле циркулируют ПДн в виде биометрии |
| Система контроля оплаты | Доверенный | SM | Компрометация приводит к нарушению цели 1, так как можно перехватить и отправить чужой биометрический идентификатор |
| Система управления | Доверенный | CL | Компрометация приводит к нарушению целей 1, 2, 4, потому как это главный модуль, влияние на который отразится на всю систему, единственное, не смогут получить биометрические данные, так как не будет доступа к этому модулю напрямую. |
| Турникет | Недоверенный | SS | Компрометация не приведет к нарушению целей, так как турникет работает за счет внутренних сигналов от Системы контроля оплаты, и не предназначен для принятия внешних сигналов |
| Система диагностики | Доверенный | SS | Компрометация приводит к нарушению цели 4, так как не сможет провести диагностику штатно |
| Система навигации | Повышающий доверие  | SM | Компрометация приводит к нарушению цели 2 |
| Система ручного управления | Доверенный | ML | Компрометация приводит к нарушению целей 2 и 4 |
| Сетевой модуль + VPN | Повышающий доверие | MS | Компрометация приводит к нарушению цели 3 и 1, так как в случае кражи ключей можно перехватывать био-идентификаторы а потом выдавать себя за другого, а в случае 1 цели можно вывести канал из строя, тем самым проверки не будут проходить и пассажиры не смогут пройти через турникет |
| ИС Оператора | Доверенный | CXL | Компрометация нарушает все цели |
| ИСПДн | Доверенный | ML | Компрометация нарушает цели 3 и 1 |
| БД клиентов | Доверенный | SM | Компрометация нарушает цели 3 и 1 |

## Добавление монитора безопасности
### Описание
Когда автобус запускается, вместе с ним автоматически запускается локальный Монитор Безопасности. В первую очередь он формирует запрос в Информационную систему Оператора для получения актуальных политик безопасности. В запрос включается уникальный токен автобуса. Получив запрос, ИС Оператора проверяет, содержится ли указанный токен в списке доверенных. Если токен подтверждён, доступ разрешается, и начинается передача политик. Таким образом, каждый автобус получает централизованные политики безопасности, которые затем применяются локально через встроенный Монитор Безопасности.

## Описание политик для ИС Оператора
1) Сетевой модуль может посылать данные с операцией download_politics к модулю мониторинга безопасности, если содержит корректный токен.
2) Информационная система Оператора (Operator_IS) может устанавливать соединение с сетевым модулем, выполняя операцию connect_to_bus.
3) ИС Оператора может отправлять запрос с операцией user_identification в ИСПДн, чтобы инициировать процедуру идентификации пользователя.
4) ИСПДн может выполнять операции connect, read, write, delete с базой данных клиента (Client_DB)`, осуществляя доступ к данным пользователя.
5) Сетевой модуль может отправлять любые сообщения в сторону ИС Оператора (например, уведомления, обратные сигналы и т.п.).
6) Ответные операции разрешены, если они являются откликом на одну из следующих ранее разрешённых операций

## Код политики ИС Оператора
<pre>
import base64
VERIFIER_SEAL = 'verifier_seal'


token_bus = {
    'bus_1' : 'aaa-bbb-ccc-ddd',
}

def check_operation(id, details):
    authorized = False
    print(f"[info] checking policies for event {id},"
          f" {details['source']}->{details['deliver_to']}: {details['operation']}")
    src = details['source']
    dst = details['deliver_to']
    operation = details['operation']
    token = details.get('token_bus', '')
    # Нужна для получения локальных политик автобуса
    if src == 'network_module' and dst == 'security_monitor' and operation == 'download_politics':
        if token in token_bus.values():
            authorized = True
    # Оператор должен иметь возможность подключаться к автобусу
    if src == 'Operator_IS' and dst == 'network_module' and operation in ['connect_to_bus']:
        authorized = True
    # Для прохождения запроса к ИСПДн на идентификацию и списание
    if src == 'Operator_IS' and dst == 'ISPDN' and operation in ['user_identification']:
        authorized = True
    # Операции с СУБД
    if src == 'ISPDN' and dst == 'Client_DB' and operation in ['connect', 'read', 'write', 'delete']:
        authorized = True
    # Правило пропускает запросы от автобусов
    if src == 'network_module' and dst == 'Operator_IS':
        authorized = True
    if src == 'Operator_IS' and dst == 'network_module':
        authorized = True

    # Правила для ответов
    if operation.endswith('_response'):
        reverse_operation = operation.replace('_response', '')
        if dst == 'network_module' and src == 'security_monitor' and reverse_operation == 'download_politics':
            authorized = True
        elif dst == 'Operator_IS' and src == 'network_module' and reverse_operation in ['connect_to_bus']:
            authorized = True
        elif dst == 'Operator_IS' and src == 'ISPDN' and reverse_operation in ['user_identification']:
            authorized = True
        elif dst == 'ISPDN' and src == 'Client_DB' and reverse_operation in ['connect', 'read', 'write', 'delete']:
            authorized = True

    return authorized


def check_payload_seal(payload):
    try:
        p = base64.b64decode(payload).decode()
        if p.endswith(VERIFIER_SEAL):
            print('[info] payload seal is valid')
            return True
    except Exception as e:
        print(f'[error] seal check error: {e}')
        return False` </pre>

## Описание политик для автобуса
1) face_recognition_system может отправлять данные с операцией face_id модулю control_system
2) control_system может отправлять данные с операцией send_id модулю network_module.
3) network_module может подключаться с операцией connect_bus к модулю manual_control_system
4) manual_control_system может выполнять операции get_info и stop на модуле navigation_system
5) manual_control_system может выполнять операцию send_command на модуле system
6) system может отправлять данные на модули: control_system, network_module, navigation_system, manual_control_system.
7) Ответные операции разрешены, если они являются откликом на одну из следующих ранее разрешённых операций

## Код политики
<pre>
'''
1) Система распознавания лица - face_recognition_system
2) Система контроля - control_system
3) Сетевой модуль - network_module
4) Система навигации - navigation_system
5) Система управления - system
6) Система ручного управления - manual_control_system
'''

import base64
VERIFIER_SEAL = 'verifier_seal'


def check_operation(id, details):
    authorized = False
    print(f"[info] checking policies for event {id},"
          f" {details['source']}->{details['deliver_to']}: {details['operation']}")
    src = details['source']
    dst = details['deliver_to']
    operation = details['operation']
    
    #Отправка ID
    if src == 'face_recognition_system' and dst == 'control_system' and operation == 'face_id':
        authorized = True
    if src == 'control_system' and dst == 'network_module' and operation == 'send_id':
        authorized = True

    # Принятие подключения ручного управления
    if src == 'network_module' and dst == 'manual_control_system' and operation == 'connect_bus':
        authorized = True

    # Необходимые операции при ручном управлении
    if src == 'manual_control_system' and dst == 'navigation_system' and operation in ['get_info', 'stop']:
        authorized = True
    if src == 'manual_control_system' and dst == 'system' and operation == 'send_command':
        authorized = True

    if src == 'system' and dst in ['control_system', 'network_module', 'navigation_system', 'manual_control_system']:
        authorized = True

    if operation.endswith('_response'):
        reverse_operation = operation.replace('_response', '')
        if dst == 'face_recognition_system' and src == 'control_system' and operation == 'face_id':
            authorized = True
        elif dst == 'control_system' and src == 'network_module' and operation == 'send_id':
            authorized = True
        elif dst == 'network_module' and src == 'manual_control_system' and operation == 'connect_bus':
            authorized = True
        elif dst == 'manual_control_system' and src == 'navigation_system' and operation in ['get_info', 'stop']:
            authorized = True
        elif dst == 'manual_control_system' and src == 'system' and operation == 'send_command':
            authorized = True

    return authorized


def check_payload_seal(payload):
    try:
        p = base64.b64decode(payload).decode()
        if p.endswith(VERIFIER_SEAL):
            print('[info] payload seal is valid')
            return True
    except Exception as e:
        print(f'[error] seal check error: {e}')
        return False
</pre>

## Функциональный сценарий
![монитор_безопасности](https://github.com/user-attachments/assets/10ccb93b-5149-46da-a880-e0cd6a9cefde)

## Политика архитектуры
![монитор](https://github.com/user-attachments/assets/7fa0b968-59ac-4396-80fe-9701dd7493eb)
