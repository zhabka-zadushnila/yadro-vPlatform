# Отчет по заданию: Команда vPlatform

## 1. Исходный код устройства на C


### hw/i2c/reg_dev_i2c.h
```c
#ifndef REGDEV_I2C_H
#define REGDEV_I2C_H

#include "hw/i2c/i2c.h"
#include "qom/object.h"

#define TYPE_REGDEV_I2C "regdev.i2c"

OBJECT_DECLARE_SIMPLE_TYPE(RegDevI2CState, REGDEV_I2C);

struct RegDevI2CState {
  I2CSlave parent_obj;
  uint8_t register_value;
};

#endif
```

### hw/i2c/reg_dev_i2c.c
```c
#include "qemu/osdep.h"

#include "hw/i2c/reg_dev_i2c.h"
#include "hw/qdev-properties.h"
#include "qapi/visitor.h"

static int reg_dev_i2c_write(I2CSlave *i2c, uint8_t data) {
  RegDevI2CState *s = REGDEV_I2C(i2c);
  s->register_value = data;
  return 0;
}

static uint8_t reg_dev_i2c_read(I2CSlave *i2c) {
  RegDevI2CState *s = REGDEV_I2C(i2c);
  return s->register_value;
}

static const Property reg_dev_properties[] = {
    DEFINE_PROP_UINT8("register_value", RegDevI2CState, register_value, 0x00)};

static void reg_dev_class_init(ObjectClass *klass, void *data) {
  DeviceClass *dc = DEVICE_CLASS(klass);
  I2CSlaveClass *k = I2C_SLAVE_CLASS(klass);
  k->recv = reg_dev_i2c_read;
  k->send = reg_dev_i2c_write;
  device_class_set_props_n(dc, reg_dev_properties, 1);
}

static const TypeInfo reg_dev_info = {
    .name = TYPE_REGDEV_I2C,
    .parent = TYPE_I2C_SLAVE,
    .instance_size = sizeof(RegDevI2CState),
    .class_init = reg_dev_class_init,
};

static void reg_dev_register_types(void) {
  type_register_static(&reg_dev_info);
}

type_init(reg_dev_register_types);
```

---

## 2. Исходный код программы на Python (QMP)

```python
import json
import socket
import time

QMP_HOST = "localhost"
QMP_PORT = 4444
DEVICE_QOM_PATH = "/machine/peripheral/reg_dev"


def qmp_execute(sock, cmd, args=None):
    payload = {"execute": cmd}
    if args:
        payload["arguments"] = args
    sock.sendall((json.dumps(payload) + "\n").encode())
    return json.loads(sock.recv(4096).decode())


with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((QMP_HOST, QMP_PORT))
    s.recv(4096)
    qmp_execute(s, "qmp_capabilities")

    print(f"Monitoring device: {DEVICE_QOM_PATH}")
    last_val = None

    while True:
        res = qmp_execute(
            s,
            "qom-get",
            {"path": DEVICE_QOM_PATH, "property": "register_value"},
        )
        if "return" in res:
            val = res["return"]
            if val != last_val:
                print(f"Register value now is: {hex(val)}")
                last_val = val
        time.sleep(1)

```

---

## 3. Запуск QEMU и конфигурация

### Команда запуска
```bash
./qemu-system-x86_64 \
  -machine q35 \
  -m 1024 \
  -drive file=ubuntu24.04-2-clone1.qcow2,format=qcow2 \
  -device regdev.i2c,address=0x60,id=reg_dev \
  -qmp tcp:localhost:4444,server,nowait
```

### Описание флагов:
- `-machine q35` --- современный чипсет x86-64 с I2C 
- `-m 1024`--- гигабайт оперативной памяти
- `-drive file=ubuntu24.04-2-clone1.qcow2,format=qcow2` --- диск с установленной ubuntu server
- `-device regdev.i2c,address=0x60,id=reg_dev` --- подключение устройства с именем драйвера `regdev.i2c` на адрес 0x60 с id `reg_dev`
- `-qmp tcp:localhost:4444,server,nowait` --- поднятие сервера на tcp порту 4444 localhost'а, nowait - чтобы виртуальная машина поднялась без подключения к QMP серверу.


---

## 4. Демонстрация работы

### Вывод в гостевой ОС Linux:
```bash
user@ubuntu:~$ sudo i2cdetect -y 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
...
50: 50 51 52 53 54 55 56 57 -- -- -- -- -- -- -- -- 
60: 60 -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 

user@ubuntu:~$ sudo i2cset -y 0 0x60 0xAA c

user@ubuntu:~$ sudo i2cget -y 0 0x60
0xaa
```

### Вывод Python-скрипта (Host):
```text
Monitoring device: /machine/peripheral/reg_dev
Register value now is: 0xaa
Register value now is: 0x12
Register value now is: 0x32
Register value now is: 0xff
Register value now is: 0x12

```

---

## 5. Ответы на теоретический тест

1. Создание директории и файла: 
   - `mkdir -p ~/dir_a/dir_b && touch ~/dir_a/dir_b/test.txt`
2. Список файлов (подробный, скрытые, кроме . и ..):
   - `ls -lA`
3. Удаление .log файлов старше 7 дней:
   - `find /var/log -name "*.log" -mtime +7 -exec rm {} \;`
4. IP в одной подсети:
   - `192.168.1.10/24 и 192.168.1.20/24`
   - `172.16.10.5/23 и 172.16.11.6/23`
   - `192.168.1.130/25 и 192.168.1.140/25`
5. Связность при Ping 0%:
	- `Нет, не значит. Возможно, на хосте-Б или где-то на маршруте закрыт icmp протокол`
6. Действия при жалобах на скорость:
	- `Проверить загрузку cpu командой top`
	- `Проверить нагрузку на дисковую подсистему командой iostat`
	- `Проверить утилизацию памяти командой free`
	- `Проверить системный журнал`
	- `Проверить наличие свободного места на дисках`
7. Аномалии производительности:
	- `Задержки (latency) на дисках составляют около 1 сек, это может быть ненормально`
   	- `swap раздел занят на 100%, это ненормально`
8. Ключ -fPIC:
	- `исполняемый файл должен не зависеть от позиции в памяти`
9. Результат false && echo 1 || echo 2 && echo 3:
	- `2 и 3`
10. Права chmod 3644:
	- `sgid и sticky`
11. ps -ef | grep vim:
    - `Все строки из вывода ps, в которых есть подстрока vim`
12. Размер файла в ls -l:
    - `Размер файла в байтах`
13. inode это:
    - `Структура, описывающая файл 	в файловой системе`
14. Утилита strip:
    - `Удаляет символы из объектных файлов`
15. git rebase master:
    - `Переносит коммиты текущей ветки поверх коммитов master`
16. grep -ve foo -e bar baz:
    - `Выводит из файла baz все строки, кроме тех, в которых есть foo или bar`
17. sed samara syktyvkar:
    - `Выводит ошибку`
18. Верный вариант:
    - `Верно`
