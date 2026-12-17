# ansible_terraform

Учебный проект по Terraform: виртуальные машины в Proxmox VE из cloud-образа
Debian 13. Ansible-часть вынесена в отдельный проект `deploy_ansible`:
Terraform создаёт ВМ, Ansible их настраивает.

> **Это личный проект, который я делаю только в рамках обучения.**
> Terraform работает с реальным Proxmox. Проект не претендует на
> production-ready: конфиги упрощены, а решения принимались по ходу изучения
> Terraform, Proxmox и Linux.

## Что внутри

| Ресурс | Что делает |
|---|---|
| `proxmox_download_file.debian_cloud_image` | скачивает cloud-образ Debian 13 (`debian-13-genericcloud-amd64.qcow2`) |
| `proxmox_virtual_environment_vm.debian_template` | создаёт шаблон ВМ (Q35, OVMF, EFI-диск, cloud-init) |
| `proxmox_virtual_environment_vm.debian_clone` | linked-клон шаблона для nginx (`vm_id_1`) |
| `proxmox_virtual_environment_vm.whings_server` | полный клон под Pterodactyl/Wings (`vm_id_2`) |
| `proxmox_virtual_environment_vm.dev_server` | полный клон для dev-ноды (`vm_id_3`) |
| `proxmox_virtual_environment_vm.ru_server` | полный клон для RU-ноды (`vm_id_4`) |
| `proxmox_virtual_environment_vm.ai_server` | полный клон под AI/LLM с пробросом GPU (`vm_id_5`) |
| `output` | IPv4-адреса ВМ: `vm_ipv4_address`, `whings_ipv4_address`, `dev__ipv4_address`, `ru__ipv4_address`, `ai__ipv4_address` |

Провайдер — [`bpg/proxmox`](https://registry.terraform.io/providers/bpg/proxmox/latest)
версии `0.118.0`; требуется Terraform `>= 1.7.0`. Все ВМ создаются из одного
шаблона, а параметры (ядра, RAM, диск, адрес, теги) задаются переменными.
Клоны получают cloud-init с пользователем, SSH-ключом, DNS и vendor-data
`local:snippets/install-qemu.yaml`.

## Структура

```
terraform/
  main.tf                 # провайдер, шаблон, пять клонов и output'ы
  variables.tf            # переменные
  terraform.tfvars        # рабочие значения (без секретов)
  terraform.tfvars.example
  .tflint.hcl             # правила TFLint
  .terraform.lock.hcl     # lock-файл провайдера
  tests/
    vm_plan.tftest.hcl    # проверки плана без реального Proxmox
    fixtures/             # тестовые ключи
.pre-commit-config.yaml
lint.ps1
tools/
  install-tools.ps1       # локальная установка Terraform и TFLint в .tools/
.github/workflows/terraform.yml
```

## Настройка

`terraform.tfvars.example` — шаблон для новой среды. Рабочие значения лежат в
`terraform.tfvars`, который уже добавлен в репозиторий: в нём только параметры
ВМ, без токенов и ключей. Параметры подключения и ключи нужно добавить самому —
через `TF_VAR_*` или локальный файл, который не коммитится.

Что нужно заполнить:

- `proxmox_endpoint`, `proxmox_api_token`, `proxmox_insecure` — доступ к API
  Proxmox;
- `proxmox_user`, `proxmox_agent`, `private_key` — SSH-доступ провайдера к
  ноде; `private_key` — путь к приватному ключу, Terraform читает его через
  `file(pathexpand(...))`;
- `node_name`, `node_address`, `node_port`, `datastore_id`, `iso_datastore_id`
  — где создавать ВМ и куда скачивать cloud-образ;
- `vm_dns_list`, `vm_user_account`, `vm_user_key` — параметры cloud-init;
  `vm_user_key` — путь к файлу публичного SSH-ключа (тоже читается через
  `file(pathexpand(...))`), а не его содержимое;
- `vm_id_template`, `default_cpu_cores`, `default_memory_mb`, `disk_size_gb`,
  `default_address`, `default_network_bridge`, `interface` — параметры
  шаблона;
- параметры `vm_id_1`…`vm_id_5` — ID, имена, CPU, RAM (`vm_id_*_memory` и
  `vm_id_*_floating` — ballooning), диски, адреса, шлюзы и теги (`tags_vm*`)
  каждого клона.

Локальный запуск требует, чтобы на ноде Proxmox существовал сниппет
`local:snippets/install-qemu.yaml`: он жёстко указан в `vendor_data_file_id`
у клонов. Для `ai_server` дополнительно нужен PCI-маппинг `gpu_p104`
(`hostpci`, `machine = "q35"`).

## Запуск

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

Состояние хранится в local backend по пути
`/home/skuf/terraform-state/terraform.tfstate`. Каталог должен существовать до
первого `terraform apply`; в репозиторий state не попадает.

## Секреты

Токен Proxmox, SSH-ключи и адрес API **не хранятся в репозитории**. В GitHub
Actions они передаются через `TF_VAR_*` из GitHub Secrets:

| Секрет | Переменная |
|---|---|
| `PROXMOX_ENDPOINT` | `proxmox_endpoint` |
| `PROXMOX_API_TOKEN` | `proxmox_api_token` |
| `PROXMOX_INSECURE` | `proxmox_insecure` |
| `PROXMOX_USER` | `proxmox_user` |
| `PRIVATE_KEY` | `private_key` |
| `VM_USER_KEY` | `vm_user_key` |
| `VM_DNS_LIST`, `VM_USER_ACCOUNT` | параметры cloud-init |
| `NODE_NAME`, `NODE_ADDRESS`, `NODE_PORT` | параметры ноды |
| `DATASTORE_ID`, `ISO_DATASTORE_ID` | хранилища |

Секреты читаются только на шагах `plan` и `apply`; проверки конфигов
(`fmt`, `validate`, `tflint`, `test`) работают без них. Для `plan` и `apply`
файлы ключей по путям из `private_key` и `vm_user_key` должны существовать на
раннере.

## Проверки

```powershell
.\lint.ps1
```

Скрипт запускает те же проверки, что и CI:

- `pre-commit` (если установлен) — `terraform fmt`, `terraform validate`,
  `terraform tflint`;
- `terraform fmt -check -recursive -diff`;
- `terraform init -backend=false -input=false -lockfile=readonly`;
- `terraform validate`;
- `tflint --init` и `tflint`;
- `terraform test`.

Если `terraform` и `tflint` не установлены, их можно положить локально:

```powershell
.\tools\install-tools.ps1
.\lint.ps1
```

Скрипт скачивает Terraform `1.17.1` и TFLint `0.66.0` в `.tools/` (каталог в
git не попадает) и создаёт локальный `.terraformrc` с зеркалом провайдеров
Yandex Cloud (`terraform-mirror.yandexcloud.net`) — это помогает, когда
`registry.terraform.io` недоступен. Если у тебя уже есть свой прокси или
зеркало, удали `.terraformrc` или задай `TF_CLI_CONFIG_FILE` вручную.
`lint.ps1` сам находит `.tools`, менять `PATH` не нужно.

`pre-commit` необязателен: без него проверки выполняются напрямую. Чтобы
включить хуки перед коммитом:

```bash
pre-commit install
```

## Тесты

Тесты лежат в `terraform/tests/` и запускаются обычным `terraform test` из
каталога `terraform/`:

```bash
cd terraform
terraform init -backend=false
terraform test
```

В тестах используется `mock_provider "proxmox"`: Terraform не подключается к
Proxmox и не создаёт реальные ВМ, но строит план и проверяет атрибуты ресурсов.
Поэтому тесты не требуют токенов и не могут ничего сломать.

Что проверяется:

- шаблон создаётся с `template = true`, `started = false`, нужными ядрами,
  RAM, диском и EFI-диском типа `4m`;
- `debian_clone` (nginx) остаётся linked-клоном (`full = false`), у него
  совпадают `vm_id`, RAM, адрес и теги;
- `whings_server` — полный клон (`full = true`) с нужными `vm_id`, RAM,
  ballooning и тегами;
- `dev_server` — полный клон (`full = true`) с нужными `vm_id` и адресом;
- output'ы `vm_ipv4_address`, `whings_ipv4_address`, `dev__ipv4_address`
  возвращают IPv4-адрес из `ipv4_addresses`.

`ru_server` и `ai_server` пока тестами не покрыты — для них достаточно
добавить блок `run` по аналогии с остальными.

Тест можно дополнить новым блоком `run` и `assert`:

```hcl
run "my_check" {
  command = plan

  assert {
    condition     = proxmox_virtual_environment_vm.dev_server.cpu[0].cores == 2
    error_message = "У dev-сервера должно быть 2 ядра."
  }
}
```

Тесты требуют Terraform 1.7+ (это зафиксировано в `required_version`).
`mock_provider` не отменяет `terraform init`: плагин провайдера всё равно
нужно скачать один раз.

## CI

Workflow [`.github/workflows/terraform.yml`](.github/workflows/terraform.yml)
запускается на push в `main` и на pull request на self-hosted раннере с
метками `self-hosted`, `terraform-runner` (рабочий каталог — `terraform/`):

1. `terraform fmt -check -recursive -diff`;
2. `terraform init` и `terraform validate`;
3. `tflint --init` и `tflint` (TFLint `0.66.0`);
4. `terraform test`;
5. `terraform plan -out=tfplan`;
6. `terraform apply -auto-approve tfplan` — только для push в `main`.

Шаги `plan` и `apply` получают секреты через `TF_VAR_*` (см. таблицу выше).
Проверки и тесты секретов не используют, поэтому их можно безопасно запускать
на pull request'ах.
