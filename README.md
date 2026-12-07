@echo off
title Установка ПО для ВсОШ (ИИ)

echo [1/4] Подготовка папки и скачивание дистрибутивов...
mkdir "%TEMP%\VSOSH" 2>nul
cd /d "%TEMP%\VSOSH"

curl -L -o python310.exe "https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe"
curl -L -o vscode.exe "https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user"
curl -L -o libreoffice.msi "https://download.documentfoundation.org/libreoffice/stable/24.8.4/win/x86_64/LibreOffice_24.8.4_Win_x86-64.msi"

echo [2/4] Установка Python 3.10, VS Code и LibreOffice...
start /wait "" python310.exe /quiet InstallAllUsers=1 PrependPath=1 Include_test=0
start /wait "" vscode.exe /VERYSILENT /NORESTART /MERGETASKS=!runcode,addcontextmenufiles,addcontextmenufolders,associatewithfiles,addtopath
start /wait "" msiexec.exe /i libreoffice.msi /qn /norestart

echo [3/4] Установка библиотек Python...
"C:\Program Files\Python310\python.exe" -m pip install --upgrade pip
"C:\Program Files\Python310\python.exe" -m pip install numpy pandas scikit-learn matplotlib seaborn tqdm catboost xgboost lightgbm ipykernel

echo [4/4] Установка расширений VS Code...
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
echo === ПРОВЕРКА ===
"C:\Program Files\Python310\python.exe" --version
"C:\Program Files\Python310\python.exe" -c "import numpy, pandas, sklearn, matplotlib, seaborn, tqdm, catboost, xgboost, lightgbm, ipykernel; print('VSE BIBLIOTEKI: OK')"

echo.
echo Установка завершена! Нажмите любую клавишу для выхода.
pause > nul
