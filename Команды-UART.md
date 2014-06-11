### Входящие

     SL - Set Location новая GPS позиция
     ST - Set Time время GPS
     SD - Set Date дата GPS
     SS - Set Satelites количество видимых спутников GPS
     SM[user_id][group_id][magic_id][value][time] - Send magic отправить магию на [user_id][group_id], заклинание [magic_id] с силой [value] (если 0 то сила по умолчанию) и время действия [time]
     GO - Get Offset запрос часового пояса
     GUP - Get User Params запрос параметров пользователя
     GU[0-9] - Get User Parameter[0-9] запрос определенного параметра
     GI - Get Identification запрос идентификации для отображения IR
     TS[group_id][id] - Target Set установить цель [group_id][id]
     MA(0-7) - Modul Active Активация модуля (0-7)
          0 - основной
          1 - GPS
          2 - отображение уровня жизни
          3 - звуковой
          4 - IR
          5 - илюминация
          6 - електростимулятор
          7 - SD карты
     MD(0-7) - Modul Deactive Дезактивация модуля (0-7)
     AI[side][user_id][magic_id] - Action Impact эффект заклинания [magic_id] пришедшего по IR каналу от [user_id]. [side] это номер датчика который подвергся атаке
     !(0-7)[data] - Modul Error ошибка модуля [0-7] данные ошибки [data]
     !AM [data] - Audio Modul Error ошибка аудио модуля данные ошибки [data]
     !GPS [data] - GPS Modul Error ошибка GPS модуля данные ошибки [data]
     >[data] - передать [data] как исходящие
     D[data] - считанные данные из файла

### Исходящие

     SP[0-9][0-100] - Set user param[0-9] отправляем значение параметра пользователя в процентах относительно максимального значения
     Sp(0-9)(0-100) - Set user param(0-9) отправляем значение параметра пользователя в процентах относительно максимального значения только числами а не байтами
     SO[0-12] - Set Offset отправить временную поправку Ответ на GO
     SV[0-100] - Set Volume level установить громкость [0-100]
     SI[group_id][player_id] - Set Identification установить свою идентификацию [group_id] и [player_id] если [0][0] то выключена
     Si(group_id)(player_id) - Set Identification установить свою идентификацию (group_id) и (player_id) если [0][0] то выключена
     SB[delay][group_id][magic_id] - Set Blink установить IR излучатель [delay] интервал излучения в с. [group_id] группа на которую направленно [magic_id] магическое воздействие
     SF[group_id][magic_id] - Set Flash произвести IR вспышку. [group_id] группа на которую направленно [magic_id] магическое воздействие
     AI[user_id][magic_id][value][distance] - Action Impact в нас попало заклинание
     AE[magic_id][param][el][damage] - Action Effect мы ощущаем длительное заклинание
     AM[0-255] - Action Magic [0-255] эфект от магического воздействия которое на нас наложили
     AS[0-255] - Action Self [0-255] эфект при кастовании магического воздействия
     AV[0-255] - Action Vibro задействовать вибрацию [0-255]*4 ms
     AW[seconds] - Action Wait время для возможности снова кастовать
     GP - Get Position получить коорднаты GPS (если GPS активен)
     GS - Get Satelites получить количество спутников  GPS
     P[data] - Play проигрывает звук по данным [data]:
          p_2 - проиграть файл p_2.wav
          p_2|p_3 - проиграть файл p_2.wav а затем p_3.wav
          *102 - сказать "сто два"
          *102|p_3 - сказать "сто два" а затем проиграть p_3.wav
     P> - Play last проигрывает последнюю звуковую комбинацию из последнего P[data]
     MCA - Module Check проверка модулей
     MC(0-7) - Module Check проверка модуля (0-7)
     IS[0-255][0-255][0-255] - Illumination show показать статическую иллюминацию по цветам[R][G][B]
     IB[0-255][0-255][0-255] - Illumination blink  показать мигающую иллюминацию по цветам[R][G][B]
     IF[0-255][0-255][0-255] - Illumination flash показать вспышку по цветам[R][G][B]
     IO - Illumination off выключить иллюминацию
     <[data] - записать в лог файл
     R[0-255][0-0xFFFFFFFF][0-0xFFFF] - Read прочитать из файла [file] данные от [старт] длинной [size]
     W[0-255][0-0xFFFFFFFF][data] - Write записать в файл [file] данные [data] начиная от [старт]
     UD[user_id] - User Dead Игрок убит user_id
     UR - User Reserection Игрок ожил
     UK[user_id] - User Kill Игрок убил user_id
     UH[user_id][damage] - User Hit Игрок ударил user_id на damage урона

### Внешние (переданные по serial основному модулю)

     >[data] - передача [data] по внутреннему serial каналу
     ML - Module List выводит состояние модулей
     MR - Module Reset пере-инициализирует все модули (обнуляет состояние модулей и отправляет MCA)
     L - прочитать лог файл
     SM(magic_id) - Send magic отправить магию (magic_id) на всех
     SI(magic_id) - Send impact отправить магию (magic_id) на себя
     TS(user_id) - Target Set установить цель (user_id)
     TR - Target Remove сбросить цель
     R(file)(start)(size) - Read прочитать из файла (file) данные от (старт) длинной (size)