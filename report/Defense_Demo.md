# Campus Wallet · 10 минуттық қорғау

Erman Bauyrzhan · 23068008 · CWFB-STUD23068008-RUN01

PowerShell-ді жобаның .env файлы бар checkout ішінде аш. Екі терезеде де бір Compose project атауын қолдан. Алдын ала кластерді іске қосып, үш түйіннің қосылғанын тексер. Кластердің жүктелу уақыты демонстрацияны ұзарта алады. Нақты күтуді көрсету үшін B5, B6 және B8 журналдарын да ашып қой.

## 0:00–1:00 · Орта және нұсқа

```powershell
$env:COMPOSE_PROJECT_NAME = 'campus-wallet-backup'
$env:COMPOSE_PROFILES = 'cluster'
$api = 'http://localhost:8000'
$token = (Get-Content .env | Where-Object { $_ -match '^ADMIN_TOKEN=' } | Select-Object -First 1) -replace '^ADMIN_TOKEN=', ''
$headers = @{ 'X-Admin-Token' = $token.Trim().Trim('"').Trim("'") }
git rev-parse 'final^{commit}'
docker compose ps
Invoke-RestMethod "$api/health"
```

API, үш YugabyteDB, екі worker, MinIO және RUN_ID көрсет. Токенді экранға шығарма.

## 1:00–3:00 · Шоттар және атомарлы аударым

```powershell
function New-DemoAccount($name,$balance) {
    $body = @{owner_name="$name-$([guid]::NewGuid())"; initial_balance=$balance} | ConvertTo-Json
    (Invoke-RestMethod "$api/accounts" -Method Post -Headers $headers -ContentType application/json -Body $body).account_id
}
$sender = New-DemoAccount 'demo-sender' '25.00'
$receiver = New-DemoAccount 'demo-receiver' '0.00'
$key = [guid]::NewGuid().ToString()
$txHeaders = $headers.Clone()
$txHeaders['Idempotency-Key'] = $key
$body = @{from_account=$sender; to_account=$receiver; amount='10.00'} | ConvertTo-Json
function Send-Demo {
    Invoke-WebRequest "$api/transfers" -UseBasicParsing -Method Post -Headers $txHeaders -ContentType application/json -Body $body
}
$first = Send-Demo
$tx = $first.Content | ConvertFrom-Json
$first.StatusCode
$tx
Invoke-RestMethod "$api/ledger/$($tx.transfer_id)" | ConvertTo-Json
(Invoke-RestMethod "$api/accounts") | Where-Object account_id -in @($sender,$receiver)
```

Екі баланс 15.00 және 10.00 болды ма? Бір transfer үшін DEBIT 10.00 және CREDIT 10.00 жолдарын көрсет.

## 3:00–4:00 · Қайта жіберу

```powershell
$retry = Send-Demo
$retry.StatusCode
($retry.Content | ConvertFrom-Json).transfer_id -eq $tx.transfer_id
```

Күтілетін жауап 200 және True. Қатар екі бөлек кілтке арналған нәтижені evidence/final-race-reconciliation.json ішінен көрсет.

## 4:00–6:00 · Чек, backup және restore

```powershell
$file = "$api/files/$($tx.receipt.file_id)"
function Wait-Verified($url) {
    $deadline = (Get-Date).AddSeconds(60)
    do {
        $state = Invoke-RestMethod $url
        if ($state.backup_job.status -eq 'VERIFIED') { return $state }
        Start-Sleep 1
    } while ((Get-Date) -lt $deadline)
    throw 'Backup VERIFIED күйіне жетпеді'
}
$verified = Wait-Verified $file
$verified | ConvertTo-Json
$dir = Join-Path $env:TEMP "wallet-demo-$key"
New-Item -ItemType Directory $dir | Out-Null
foreach ($kind in 'original','backup') {
    Invoke-WebRequest "$file/download/$kind" -UseBasicParsing -OutFile "$dir/$kind.json"
}
Get-Content "$dir/original.json"
Get-FileHash "$dir/original.json","$dir/backup.json"
```

Тек осы демонстрацияда жасалған жаңа чектің түпнұсқасын өшір. VERIFIED шыққан соң іске қос.

```powershell
$object = "originals/$($tx.run_id)/receipts/$($tx.transfer_id).json"
docker compose exec -T api python scripts/simulate_loss.py $object
if ($LASTEXITCODE -ne 0) { throw 'Loss simulation failed' }
Invoke-RestMethod "$file/restore" -Method Post -Headers $headers
Invoke-WebRequest "$file/download/restored" -UseBasicParsing -OutFile "$dir/restored.json"
(Get-FileHash "$dir/restored.json").Hash -eq (Get-FileHash "$dir/original.json").Hash
```

## 6:00–7:00 · Worker тоқтауы

Жеке demo файлын қолдан. Екі worker-ге уақытша 8 секунд кідіріс бер. Жұмысты алған worker-ді ғана тоқтат. Келесі блокты бірден орында.

```powershell
$env:WORKER_DELAY_SECONDS = '8'
docker compose up -d --no-deps backup-worker-1 backup-worker-2
'B5 demo' | Set-Content "$dir/demo.txt"
$upload = curl.exe -fsS -H "X-Admin-Token: $token" -F "file=@$dir/demo.txt" "$api/files?owner_name=demo" | ConvertFrom-Json
$jobUrl = "$api/files/$($upload.file_id)"
try {
    $deadline = (Get-Date).AddSeconds(30)
    do {
        $job = (Invoke-RestMethod $jobUrl).backup_job
        if ($job.status -eq 'RUNNING') { break }
        Start-Sleep -Milliseconds 200
    } while ((Get-Date) -lt $deadline)
    if ($job.status -ne 'RUNNING' -or $job.worker_id -notin 'worker-1','worker-2') { throw 'RUNNING worker табылмады' }
    $job
    docker compose kill "backup-$($job.worker_id)"
    (Wait-Verified $jobUrl).backup_job
} finally {
    Remove-Item Env:WORKER_DELAY_SECONDS -ErrorAction SilentlyContinue
    docker compose up -d --no-deps backup-worker-1 backup-worker-2
}
```

Worker ID ауысуын және attempts өсуін көрсет. Worker атауы қайсысы бірінші алғанына байланысты.

## 7:00–8:30 · Бір DB түйінін өшіру және қайтару

```powershell
docker compose stop yb2
try {
    docker compose ps -a yb2
    $txHeaders['Idempotency-Key'] = [guid]::NewGuid().ToString()
    (Send-Demo).StatusCode
} finally {
    docker compose start yb2
}
Get-Content evidence/b6-events.txt
Select-String -Path evidence/b6-transfers.txt -Pattern 'HTTP='
```

Осы жаңа 10.00 аударым үшін жіберушіде 15.00 қалды. Нақты HTTP жауабын көрсет. Бұрынғы екі түйіндік тәжірибедегі 500, кейінгі timeout және сәтті жауапты уақыттарымен түсіндір. Үш түйін қалпына келгенін Yugabyte UI арқылы тексер.

## 8:30–9:30 · Redeploy

```powershell
docker compose down
docker volume ls --filter "label=com.docker.compose.project=campus-wallet-backup"
docker compose up -d --no-build
```

API мен кластер дайын болған соң осы терезеде жалғастыр.

```powershell
Invoke-RestMethod "$api/health"
(Invoke-RestMethod "$api/transfers/$($tx.transfer_id)").transfer_id -eq $tx.transfer_id
Invoke-RestMethod "$api/ledger/$($tx.transfer_id)" | ConvertTo-Json
Invoke-WebRequest "$file/download/backup" -UseBasicParsing -OutFile "$dir/after.json"
(Get-FileHash "$dir/after.json").Hash -eq (Get-FileHash "$dir/backup.json").Hash
Get-Content evidence/b8-redeploy-result.txt
```

## 9:30–10:00 · Нәтиже мен шектеу

10-слайдтағы графикті аш. 5 клиентте 7.86 сұрау/с, 10 клиентте p95 2280.98 мс. Үш DB түйіні бір ноутбукте тұрады. Қорғауда уақыт біткенде журналдағы өлшемді бұрынғы тәжірибе ретінде ата.

## Viva-ға дайындық

- Бірдей кілт не үшін керек? app/main.py ішінен бұрынғы transfer_id қайтарылатын жерді аш.
- Бір транзакцияда қандай алты өзгеріс бар? Екі баланс, transfer, екі ledger жолы және pending receipt.
- Екі worker бір job-ты аяқтамауы үшін қандай шарт қойылған? app/worker.py ішінен worker_id және RUNNING тексерісін көрсет.
- p95 неге чек дайын болған уақытты өлшемейді? scripts/load_transfers.py HTTP жауабын алған сәтті қарайды.
- Шағын өзгеріс мысалы: receipt JSON өрісі өзгерсе, байт пен SHA-256 да өзгереді. Жаңа чек пен сақталған ескі чекті бөлек тексеру қажет.

