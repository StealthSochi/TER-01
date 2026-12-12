# Домашнее задание: введение в Terraform

## Подготовка окружения

### Terraform

Установлена версия Terraform:

Terraform v1.17.3


![Вывод команды terraform --version](terraform-version.png)



## Задание 1


### 2. Секретная информация в `.gitignore`

personal.auto.tfvars - в нем хранится линая, секретная информация


### 3. Содержимое ресурса `random_password`

В state-файле у ресурса `random_password.random_string` найдено секретное значение:

- ключ `bcrypt_hash`: `$2a$10$gtk9i.2BWAPnJeGtcT8.Pen7hO5lGKUEFIeB3VzEyskn4EfQ22qNq` #ХЕШ
- ключ `result`: `2I7FnzCHOArJG05f` #Сам пароль

![Содержимое terraform.tfstate с random_password](1.3_random-password-state.png)

### 4. Ошибки и проверка `terraform validate`

В блоке были намеренно допущены две ошибки:

1. В объявлении ресурса не было подходящего имени в блоке Docker-контейнера:
   ```hcl
   resource "docker_image" {
   ```
2. В ссылке на пароль использована неправильная заглавная буква:
   ```hcl
   random_password.random_string_FAKE.resulT
   ```

Ошибки допущенные чтобы показать что terraform требует соблюдения синтаксиса и он регистрозависим 

Исправленный фрагмент кода:

```hcl
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "example_${random_password.random_string.result}"

  ports {
    internal = 80
    external = 9090
  }
}
```

После исправления выполнена проверка:

```bash
terraform validate
```

Проверка завершилась успешно.

### 5. Создание контейнера



```text
CONTAINER ID   IMAGE          COMMAND                  CREATED           STATUS           PORTS                  NAMES
b7e6...        de70...        "/docker-entrypoint…"   About a minute    Up About a minute   0.0.0.0:9090->80/tcp   example_2I7FnzCH0ArJ805f
```

![docker ps после исправления кода](1.5_docker-ps-example.png)

### 6. Изменение имени контейнера

Имя Docker-контейнера было изменено на `hello_world`:

```hcl
resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "hello_world"

  ports {
    internal = 80
    external = 9090
  }
}
```

-auto-approve удобен для автоматизации, например в CI/CD-пайплайнах. Он опасен в том, что terraform применяет изменения без ручного подтверждения. DevOps-инженер не успевает проверить план изменений, что может привести к случайному удалению ресурсов, нарушению работы инфраструктуры или простою сервисов.

```text
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS        PORTS                  NAMES
b250...        de70...        "/docker-entrypoint…"   7 minutes ago   Up 7 minutes  0.0.0.0:9090->80/tcp   Hello_World
```

![docker ps после применения hello_world](1.6_docker-ps-hello-world.png)

### 7. Уничтожение ресурсов

Созданные ресурсы удалены командой:

```bash
terraform destroy
```

После уничтожения содержимое `terraform.tfstate` было следующим:

```json
{
  "version": 4,
  "terraform_version": "1.17.3",
  "serial": 11,
  "lineage": "4e815301-8291-5a9a-c071-2f07663282bc",
  "outputs": {},
  "resources": [],
  "check_results": null
}
```

![terraform.tfstate после terraform destroy](1.7_terraform-state-after-destroy.png)

### 8. Почему не удалён образ `nginx:latest`

В файле `main.tf` для ресурса образа указано:

```hcl
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}
```
в файле main.tf для образа контейнера указано  keep_locally = true это означает что после destroy образ не удалять

## Задание 2

1. Зайдите на вашу ВМ, подключитесь к контейнеру и проверьте наличие секретных env-переменных с помощью команды `env`.

Финальный код Terraform сохранён в файле [Yandex/main.tf](Yandex/main.tf).

Скриншот проверки переменных окружения:

![Секретные env-переменные в контейнере](Yandex/var%20env.png)


## Задание 3

Terminal output выполнения команд `tofu init` и `tofu apply`:

[terminal output tofu.txt](terminal%20output%20%20tofu.txt)

