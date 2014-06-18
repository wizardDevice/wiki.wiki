### Входящие

     100[4] - SL - Set Location новая GPS позиция
     101[3] - SC - Set Clock время GPS
     102[5] - SD - Set Date дата GPS
     103[1] - SS - Set Satelites количество видимых спутников GPS
     104[10] - SM[user_id][group_id][magic_id][value][time] - Send magic отправить магию на [user_id][group_id], заклинание [magic_id] с силой [value] (если 0 то сила по умолчанию) и время действия [time]
     105[4] - ST[group_id][id] - Target Set установить цель [group_id][id]
     150[0] - GO - Get Offset запрос часового пояса
     151[0] - GUP - Get User Params запрос параметров пользователя
     152[1] - GU[0-9] - Get User Parameter[0-9] запрос определенного параметра
     153[0] - GI - Get Identification запрос идентификации для отображения IR

     10[1] - MA(0-7) - Modul Active Активация модуля (0-7)
          0 - основной
          1 - GPS
          2 - отображение уровня жизни
          3 - звуковой
          4 - IR
          5 - илюминация
          6 - електростимулятор
          7 - SD карты
     11[1] - MD(0-7) - Modul Deactive Дезактивация модуля (0-7)
     50[5] - AI[side][user_id][magic_id] - Action Impact эффект заклинания [magic_id] пришедшего по IR каналу от [user_id]. [side] это номер датчика который подвергся атаке
     9[?] - >[data] - передать [data] как исходящие
     8[?] - D[data] - считанные данные из файла
     3[?] - ! - Ошибка модуля
     4[?] - * - Отладка
     5[?] - ^ - передать как входящие данные от exSerial

### Исходящие

     106[10] - SP - Set user param[0-9] отправляем значение параметра пользователя
     107[1] - SO[0-12] - Set Offset отправить временную поправку Ответ на GO
     108[1] - SV[0-100] - Set Volume level установить громкость [0-100]
     109[4] - SI[group_id][player_id] - Set Identification установить свою идентификацию [group_id] и [player_id] если [0][0] то выключена
     110[5] - SB[delay][group_id][magic_id] - Set Blink установить IR излучатель [delay] интервал излучения в с. [group_id] группа на которую направленно [magic_id] магическое воздействие
     111[4] - SF[group_id][magic_id] - Set Flash произвести IR вспышку. [group_id] группа на которую направленно [magic_id] магическое воздействие
     51[8] - AI[user_id][magic_id][value][distance] - Action Impact в нас попало заклинание
     52[8] - AE[magic_id][param][el][damage] - Action Effect мы ощущаем длительное заклинание
     53[1] - AM[0-255] - Action Magic [0-255] эфект от магического воздействия которое на нас наложили
     54[1] - AS[0-255] - Action Self [0-255] эфект при кастовании магического воздействия
     55[1] - AV[0-255] - Action Vibro задействовать вибрацию [0-255]*4 ms
     56[2] - AW[seconds] - Action Wait время для возможности снова кастовать
     154[0] - GP - Get Position получить коорднаты GPS (если GPS активен)
     155[0] - GS - Get Satelites получить количество спутников  GPS
     20[?] - P[data] - Play проигрывает звук по данным [data]:
          p_2 - проиграть файл p_2.wav
          p_2|p_3 - проиграть файл p_2.wav а затем p_3.wav
          *102 - сказать "сто два"
          *102|p_3 - сказать "сто два" а затем проиграть p_3.wav
     21[0] - P> - Play last проигрывает последнюю звуковую комбинацию из последнего P[data]
     12[0] - MCA - Module Check проверка модулей
     13[1] - MC(0-7) - Module Check проверка модуля (0-7)
     30[3] - IS[0-255][0-255][0-255] - Illumination show показать статическую иллюминацию по цветам[R][G][B]
     31[3] - IB[0-255][0-255][0-255] - Illumination blink  показать мигающую иллюминацию по цветам[R][G][B]
     32[3] - IF[0-255][0-255][0-255] - Illumination flash показать вспышку по цветам[R][G][B]
     33[0] - IO - Illumination off выключить иллюминацию
     1[?] - <[data] - записать в лог файл
     2[4] - M[mem][FPS] - свободная память и FPS
     7[7] - R[0-255][0-0xFFFFFFFF][0-0xFFFF] - Read прочитать из файла [file] данные от [старт] длинной [size]
     6[5+?] - W[0-255][0-0xFFFFFFFF][data] - Write записать в файл [file] данные [data] начиная от [старт]
     40[2] - UD[user_id] - User Dead Игрок убит user_id
     41[0] - UR - User Reserection Игрок ожил
     42[2] - UK[user_id] - User Kill Игрок убил user_id
     43[4] - UH[user_id][damage] - User Hit Игрок ударил user_id на damage урона

### Внешние (переданные по serial основному модулю)

     48[?]>[data] - передача [data] по внутреннему serial каналу
     14[0] - ML - Module List выводит состояние модулей
     15[0] - MR - Module Reset пере-инициализирует все модули (обнуляет состояние модулей и отправляет MCA)
     49[0] - L - прочитать лог файл
     112[2] - SM(magic_id) - Send magic отправить магию (magic_id) на всех
     113[2] - SI(magic_id) - Send impact отправить магию (magic_id) на себя
     114[2] - TS(user_id) - Target Set установить цель (user_id)
     115[0] - TR - Target Remove сбросить цель
     R(file)(start)(size) - Read прочитать из файла (file) данные от (старт) длинной (size)