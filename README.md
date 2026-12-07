# Настройка директории для временных файлов
$TempDir = "$env:TEMP\VSOSH_Setup"
New-Item -ItemType Directory -Force -Path $TempDir | Out-Null
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

Write-Host "=== 1. Скачивание дистрибутивов ===" -ForegroundColor Cyan

# Ссылки на официальные установщики (x64)
$PythonUrl = "https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe"
$VSCodeUrl = "https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user"
# Актуальный стабильный релиз LibreOffice (при необходимости можно обновить версию в ссылке)
$LibreOfficeUrl = "https://download.documentfoundation.org/libreoffice/stable/24.8.4/win/x86_64/LibreOffice_24.8.4_Win_x86-64.msi"

$PythonExe = "$TempDir\python-3.10.11-amd64.exe"
$VSCodeExe = "$TempDir\VSCodeUserSetup-x64.exe"
$LibreOfficeMsi = "$TempDir\LibreOffice.msi"

Write-Host "Скачивание Python 3.10.11..."
Invoke-WebRequest -Uri $PythonUrl -OutFile $PythonExe

Write-Host "Скачивание Visual Studio Code (User Installer)..."
Invoke-WebRequest -Uri $VSCodeUrl -OutFile $VSCodeExe

Write-Host "Скачивание LibreOffice..."
Invoke-WebRequest -Uri $LibreOfficeUrl -OutFile $LibreOfficeMsi

Write-Host "`n=== 2. Установка программ ===" -ForegroundColor Cyan

Write-Host "Установка Python 3.10..."
Start-Process -FilePath $PythonExe -ArgumentList "/quiet InstallAllUsers=1 PrependPath=1 Include_test=0" -Wait

Write-Host "Установка VS Code..."
Start-Process -FilePath $VSCodeExe -ArgumentList "/VERYSILENT /NORESTART /MERGETASKS=!runcode,addcontextmenufiles,addcontextmenufolders,associatewithfiles,addtopath" -Wait

Write-Host "Установка LibreOffice..."
Start-Process -FilePath "msiexec.exe" -ArgumentList "/i `"$LibreOfficeMsi`" /qn /norestart" -Wait

# Обновляем переменную PATH в текущей сессии PowerShell, чтобы сразу видеть python и code
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")

Write-Host "`n=== 3. Установка библиотек Python ===" -ForegroundColor Cyan
$PipPackages = @(
    "numpy",
    "pandas",
    "scikit-learn",
    "matplotlib",
    "seaborn",
    "tqdm",
    "catboost",
    "xgboost",
    "lightgbm",
    "ipykernel"
)

python -m pip install --upgrade pip
python -m pip install $PipPackages

Write-Host "`n=== 4. Установка расширений VS Code ===" -ForegroundColor Cyan
$VSCodeBin = "$env:LOCALAPPDATA\Programs\Microsoft VS Code\bin\code.cmd"
$Extensions = @(
    "ms-python.python",
    "ms-python.vscode-pylance",
    "KevinRose.vsc-python-indent",
    "ms-toolsai.jupyter",
    "ms-toolsai.jupyter-keymap",
    "ms-toolsai.jupyter-renderers",
    "ms-toolsai.vscode-jupyter-slideshow",
    "ms-toolsai.vscode-jupyter-cell-tags",
    "MS-CEINTL.vscode-language-pack-ru",
    "ms-vscode.hexeditor"
)

if (Test-Path $VSCodeBin) {
    foreach ($ext in $Extensions) {
        Write-Host "Установка расширения: $ext"
        & $VSCodeBin --install-extension $ext --force
    }
} else {
    Write-Host "Ошибка: не найден исполняемый файл VS Code ($VSCodeBin)" -ForegroundColor Red
}

Write-Host "`n=== 5. Проверка установки (по регламенту) ===" -ForegroundColor Yellow
python --version
python -c "import numpy, pandas, sklearn, matplotlib, seaborn, tqdm; print('Блок 1 библиотек: OK')"
python -c "import catboost, xgboost, lightgbm, ipykernel; print('Блок 2 библиотек: OK')"

# Очистка временных файлов
Remove-Item -Recurse -Force $TempDir
Write-Host "`nГотово! Все компоненты установлены." -ForegroundColor Green
