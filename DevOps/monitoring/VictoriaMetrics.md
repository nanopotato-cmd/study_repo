# VictoriaMetrics — конспект

> Конспект для начинающих DevOps/SRE. Кратко: что это, компоненты, как поднять, базовые понятия и примеры.

## 1. Что такое VictoriaMetrics

VictoriaMetrics (VM) — open-source база данных временных рядов (TSDB) на Go, оптимизированная под высокую нагрузку запись/чтение и долгосрочное хранение метрик. Часто используется как замена или расширение Prometheus: долгосрочное хранение (long-term storage), горизонтальное масштабирование, мультитенантность.

- Написана на Go, без внешних зависимостей (нет нужды в Cassandra/ClickHouse и т.п.)
- Экономит диск в 7–10 раз по сравнению с Prometheus
- Совместима с API Prometheus — подходит как источник данных для Grafana
- Есть бесплатная Community-версия и платная Enterprise-версия

Актуальная community-версия на 2026 год — **v1.155.x**. LTS-линейки: **v1.148.x** и **v1.136.x** (поддерживаются ~12 месяцев, бэкпорты фиксов для Enterprise).

## 2. Варианты развёртывания

1. **vmsingle** — один бинарник: хранение + запись + чтение. Для небольших инсталляций (до ~миллиона активных серий) и для учебы.
2. **VictoriaMetrics Cluster** — горизонтально масштабируемый кластер из трёх компонентов (ниже).
3. **vmagent** — агент сбора метрик, может работать отдельно.

## 3. Архитектура кластера

| Компонент | Роль |
|---|---|
| **vminsert** | Принимает данные (remote write, Influx, OpenTelemetry, Graphite...) и распределяет по vmstorage |
| **vmstorage** | Хранит данные, отвечает на запросы от vmselect |
| **vmselect** | Выполняет запросы (PromQL/MetricsQL), объединяет данные со всех vmstorage |

Порты по умолчанию: **8428** (vmsingle/vminsert), **8401** (vmselect, HTTP), **8400** (vmstorage), **8481** (vmui в single), **8480** (vmagent).

Прочие компоненты: **vmagent** (сбор/проксирование), **vmalert** (алертинг), **vmauth** (прокси с аутентификацией/мультитенантностью), **vmbackup/vmrestore** (бэкапы), **vmsingle = vminsert + vmstorage + vmselect в одном**.

## 4. Запуск (Docker, vmsingle)

```bash
docker run -d --name victoria-metrics \
  -p 8428:8428 \
  -v vmdata:/victoria-metrics-data \
  victoriametrics/victoria-metrics:latest
```

Проверка: `curl localhost:8428/health` → "VictoriaMetrics is Healthy". Веб-интерфейс (vmui): `http://localhost:8428/vmui`.

Кластер (минимальный):

```bash
docker run -d -p 8400 victoriametrics/vmstorage:latest
docker run -d -p 8480:8480 victoriametrics/vminsert:latest -storageNode=<vmstorage:8401>
docker run -d -p 8481:8481 victoriametrics/vmselect:latest -storageNode=<vmstorage:8401>
```

## 5. Интеграция с Prometheus

Prometheus пишет в VM через **remote write**:

```yaml
# prometheus.yml
remote_write:
  - url: http://localhost:8428/api/v1/write
    queue_config:
      max_samples_per_send: 10000
      capacity: 20000
```

VM отвечает на `read` / `query` / `query_range` через совместимый Prometheus API — Grafana подключается к VM как к обычному Prometheus-источнику.

## 6. Протоколы записи

VM умеет принимать: Prometheus remote write, InfluxDB line protocol, Graphite, OpenTelemetry, CSV, JSON. Полезные эндпоинты:

- `POST /api/v2/write` — Influx-формат (`curl -d 'metric,tag=value field=1.5' 'http://localhost:8428/api/v2/write'`)
- `POST /api/v1/write` — remote write
- `GET /api/v1/export` — экспорт данных

## 7. MetricsQL

Собственный язык запросов, совместимый с PromQL + расширения. Примеры:

```metricsql
# Средняя загрузка CPU за 5 минут
avg(rate(node_cpu_seconds_total{mode!="idle"}[5m]))

# Память
avg(100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))

# Расширения MetricsQL: sort_by_label, histogram_quantile, rate_over_sum, троллинг и т.п.
sort_by_label(avg(rate(http_requests_total[5m])), "instance")
```

## 8. Хранение и retention

- Retention задаётся флагом `-retentionPeriod` (напр. `-retentionPeriod=12`, месяцы по умолчанию; `12w`, `1y` тоже работают)
- Можно указать несколько раз — отдельные периоды хранения
- Дедупликация: `-dedup.minScrapeInterval=30s` — выравнивание нескольких копий метрик

## 9. vmagent — агент сбора

Лёгкая замена/дополнение Prometheus для сбора метрик с remote write в VM (или сразу в несколько хранилищ):

```bash
docker run -d -p 8429:8429 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  victoriametrics/vmagent:latest \
  -promscrape.config=/etc/prometheus/prometheus.yml \
  -remoteWrite.url=http://localhost:8428/api/v1/write
```

Порт vmagent по умолчанию — **8429**. Умеет балансировку, ретраи, буферизацию (persistent queue), relabeling.

## 10. Алертинг: vmalert

- Запускает правила алертов из конфигов (формат как у Prometheus)
- Отправляет алерты в Alertmanager
- Может считать recording rules (предвычисления)

```bash
vmalert -datasource.url=http://localhost:8428 \
        -notifier.url=http://localhost:9093 \
        -rule=/etc/alerts/*.yml
```

## 11. Мультитенантность

В кластере данные разделяются по `accountID` (и `projectID`):

- Запись: `http://vminsert:8480/insert/<accountID>/prometheus/api/v1/write`
- Чтение: `http://vmselect:8481/select/<accountID>/prometheus/...`
- **vmauth** — прокси, который по логину/паролю маршрутизирует запросы в нужный тенант

## 12. Наблюдаемость самой VM

Ключевые метрики себя самой (`vm_*`):

- `vm_app_version` — версия
- `vm_rows` — количество строк данных
- `vm_cache_size_bytes{type="storage/tsid"}` — размер кэша
- `vm_free_disk_space_bytes` — свободное место

Эндпоинт: `http://localhost:8428/metrics` (формат Prometheus).

## 13. Лучшие практики

1. Для продакшена — кластер, не vmsingle; vmsingle — только для маленьких и учебных сетапов.
2. Выделяйте достаточно RAM для page cache — чтение почти всегда из памяти.
3. Мониторьте `vm_free_disk_space_bytes` и свободную RAM.
4. Бэкапы — `vmbackup` (инкрементальные в S3/GCS) + `vmrestore`.
5. Не ставьте retention «на глаз» — считайте по объёму: ~1 байт на сэмпл в среднем.
6. Избегайте высокой кардинальности (например, label с user_id).

## Ресурсы

- Документация: https://docs.victoriametrics.com/
- MetricsQL: https://docs.victoriametrics.com/metricsql/
- GitHub: https://github.com/VictoriaMetrics/VictoriaMetrics
