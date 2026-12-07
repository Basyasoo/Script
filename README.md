# Настройка директории для временных файлов
$TempDir = "$env:TEMP\DevSetup"
New-Item -ItemType Directory -Force -Path $TempDir | Out-Null

# 1. Ссылки на официальные установщики (64-bit)
# Последний бинарный релиз ветки 3.10 для Windows — 3.10.11
$PythonUrl = "https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe"
$VSCodeUrl = "https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user"

$PythonInstaller = "$TempDir\python-3.10.11-amd64.exe"
$VSCodeInstaller = "$TempDir\VSCodeUserSetup-x64.exe"

Write-Host "Скачивание Python 3.10.11..." -ForegroundColor Cyan
Invoke-WebRequest -Uri $PythonUrl -OutFile $PythonInstaller

Write-Host "Скачивание Visual Studio Code..." -ForegroundColor Cyan
Invoke-WebRequest -Uri $VSCodeUrl -OutFile $VSCodeInstaller

# 2. Тихая установка Python 3.10
# InstallAllUsers=1 — для всех пользователей (в Program Files)
# PrependPath=1 — автоматическое добавление Python и pip в переменную PATH
Write-Host "Установка Python 3.10..." -ForegroundColor Green
Start-Process -FilePath $PythonInstaller -ArgumentList "/quiet InstallAllUsers=1 PrependPath=1 Include_test=0" -Wait

# 3. Тихая установка VS Code
# /VERYSILENT — без окон и прогресс-баров
# /MERGETASKS — добавление в PATH и контекстное меню проводника
Write-Host "Установка VS Code..." -ForegroundColor Green
Start-Process -FilePath $VSCodeInstaller -ArgumentList "/VERYSILENT /NORESTART /MERGETASKS=!runcode,addcontextmenufiles,addcontextmenufolders,associatewithfiles,addtopath" -Wait

# 4. Установка расширения Python для VS Code (опционально)
Write-Host "Установка расширения Python для VS Code..." -ForegroundColor Cyan
$VSCodeBin = "$env:LOCALAPPDATA\Programs\Microsoft VS Code\bin\code.cmd"
if (Test-Path $VSCodeBin) {
    & $VSCodeBin --install-extension ms-python.python --force
}

# Очистка временных файлов
Remove-Item -Recurse -Force $TempDir
Write-Host "Установка завершена! Перезапустите терминал для применения переменных PATH." -ForegroundColor Yellow
