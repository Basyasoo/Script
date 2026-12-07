@echo off
chcp 65001 > nul
title Установка ПО для ВсОШ (ИИ)

echo === [1/4] Подготовка папки и скачивание дистрибутивов ===
mkdir "%TEMP%\VSOSH" 2>nul
cd /d "%TEMP%\VSOSH"

echo Скачивание Python 3.10.11...
curl -L -o python310.exe "https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe"

echo Скачивание Visual Studio Code...
curl -L -o vscode.exe "https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user"

echo Скачивание LibreOffice...
curl -L -o libreoffice.msi "https://download.documentfoundation.org/libreoffice/stable/24.8.4/win/x86_64/LibreOffice_24.8.4_Win_x86-64.msi"

echo.
echo === [2/4] Тихая установка программ (подождите, окна скрыты) ===
echo Установка Python 3.10...
start /wait "" python310.exe /quiet InstallAllUsers=1 PrependPath=1 Include_test=0

echo Установка VS Code...
start /wait "" vscode.exe /VERYSILENT /NORESTART /MERGETASKS=!runcode,addcontextmenufiles,addcontextmenufolders,associatewithfiles,addtopath

echo Установка LibreOffice...
start /wait "" msiexec.exe /i libreoffice.msi /qn /norestart

echo.
echo === [3/4] Установка библиотек Python ===
"C:\Program Files\Python310\python.exe" -m pip install --upgrade pip
"C:\Program Files\Python310\python.exe" -m pip install numpy pandas scikit-learn matplotlib seaborn tqdm catboost xgboost lightgbm ipykernel

echo.
echo === [4/4] Установка расширений VS Code ===
set "CODE_BIN=%LOCALAPPDATA%\Programs\Microsoft VS Code\bin\code.cmd"
call "%CODE_BIN%" --install-extension ms-python.python --force
call "%CODE_BIN%" --install-extension ms-python.vscode-pylance --force
call "%CODE_BIN%" --install-extension KevinRose.vsc-python-indent --force
call "%CODE_BIN%" --install-extension ms-toolsai.jupyter --force
call "%CODE_BIN%" --install-extension ms-toolsai.jupyter-keymap --force
call "%CODE_BIN%" --install-extension ms-toolsai.jupyter-renderers --force
call "%CODE_BIN%" --install-extension ms-toolsai.vscode-jupyter-slideshow --force
call "%CODE_BIN%" --install-extension ms-toolsai.vscode-jupyter-cell-tags --force
call "%CODE_BIN%" --install-extension MS-CEINTL.vscode-language-pack-ru --force
call "%CODE_BIN%" --install-extension ms-vscode.hexeditor --force

echo.
echo === ПРОВЕРКА УСТАНОВКИ ===
"C:\Program Files\Python310\python.exe" --version
"C:\Program Files\Python310\python.exe" -c "import numpy, pandas, sklearn, matplotlib, seaborn, tqdm; print('Блок 1 библиотек: OK')"
"C:\Program Files\Python310\python.exe" -c "import catboost, xgboost, lightgbm, ipykernel; print('Блок 2 библиотек: OK')"

echo.
echo Установка завершена! Нажмите любую клавишу для выхода.
pause > nul
